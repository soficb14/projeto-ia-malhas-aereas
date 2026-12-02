# Arquitetura do projeto

Este documento descreve como o código está organizado, como as três fases se conectam e por que cada decisão foi tomada. Os caminhos são relativos à raiz do repositório.

## 1. Visão geral

O sistema é **um único agente em camadas**. Cada fase adiciona uma camada sem descartar a anterior:

```mermaid
flowchart TD
    U["Pedido em português"] --> L["LLM (Fase 3)<br/>Qwen local ou OpenRouter"]
    L -->|"tool_call: buscar_rota(...)"| T["FlightTools<br/>valida argumentos"]
    T --> B["ProjetoBackend<br/>adaptador"]
    B --> M["Modelo de tempo (Fase 2)<br/>build_cost_map"]
    B --> A["A* (Fase 1)<br/>custo = tempo previsto"]
    M --> A
    A --> G["Grafo da malha aérea<br/>AirNetwork"]
    A --> T
    T -->|"resultado em JSON"| L
    L --> R["Explicação em português"]
```

Em uma frase: o LLM **traduz** o pedido para uma chamada de ferramenta, a ferramenta **calcula** a rota com o A\* usando tempos aprendidos, e o LLM **explica** o resultado. O LLM nunca calcula a rota.

## 2. Camadas e módulos

### 2.1 Dados e ambiente: `src/environment/`

| Arquivo | Responsabilidade |
|---|---|
| `airport.py` | `Airport`: nó do grafo (código IATA, nome, latitude, longitude). Imutável. |
| `flight.py` | `Flight`: aresta direcionada (origem, destino, distância, tempo estimado, preço). Valida valores inválidos. |
| `graph.py` | `AirNetwork`: grafo como lista de adjacência (`airports` e `flights`, ambos dicionários). Oferece o custo de um voo por métrica: `distance`, `estimated_time`, `price` e `predicted_time`. |
| `loader.py` | `load_network`: monta a rede a partir do catálogo de aeroportos e de um mapa JSON. Calcula `estimated_time = distância/800×60 + 30` e `price = distância×0,12 + 50`. |
| `dataset.py` | `generate_synthetic_flight_dataset`: gera o dataset sintético da Fase 2 (DataFrame). |
| `model.py` | Pré-processamento, treino e avaliação (`train_and_evaluate`), previsão (`predict_time`) e mapa de custos por trecho (`build_cost_map`). |

### 2.2 Busca: `src/search/`

| Arquivo | Responsabilidade |
|---|---|
| `bfs.py` | Busca em largura. Minimiza o número de voos. |
| `astar.py` | A\* com fila de prioridade (`heapq`), conjunto de nós fechados e reconstrução do caminho. A métrica de custo é um parâmetro. |
| `heuristics.py` | Haversine, `time_lower_bound` (tempo mínimo a 900 km/h), `heuristic_for_metric` e `check_heuristic`. |
| `result.py` | `SearchResult`: caminho, custo e nós expandidos. |

### 2.3 Agente: `src/agent/`

| Arquivo | Responsabilidade |
|---|---|
| `tools.py` | `TOOL_SPECS` (o que o LLM enxerga), o contrato `Backend` e `FlightTools`, que valida cada argumento e formata a saída. |
| `backend_projeto.py` | `ProjetoBackend`: liga as ferramentas às Fases 1 e 2. Monta o contexto, aplica eventos, remove aeroportos evitados e roda o A\*. |
| `prompts.py` | Prompts de sistema versionados (v1 a v4). A versão ativa é a v1. |
| `agent_qwen.py` | `QwenAgent`: Qwen2.5-1.5B-Instruct local, via `transformers`. |
| `agent.py` | `FlightAgent`: modelo remoto por API compatível com OpenAI (OpenRouter). |
| `fabrica.py` | `criar_agente(tools, backend="qwen"\|"openrouter")`: escolhe o LLM. |
| `avaliar.py` | Avalia o agente nos pedidos de `data/pedidos_teste.json` e grava os resultados em `results/`. |
| `pedidos_teste.py` | Carrega os 16 pedidos de teste. |

### 2.4 Experimentos: `src/experiments/`

`run_experiments.py`, `experiments.py`, `export_results.py` e `plot_results.py` executam e exportam o experimento comparativo BFS × A\* da Fase 1. Os scripts da raiz (`main.py`, `main_agente.py`) executam as fases pela linha de comando.

## 3. Fluxo de uma consulta

1. O usuário escreve o pedido.
2. `QwenAgent.run` monta as mensagens (`system` com o prompt, `user` com o pedido) e as envia ao modelo junto com a lista de ferramentas.
3. O LLM responde com um bloco `<tool_call>` em JSON, com o nome da ferramenta e os argumentos.
4. O agente extrai a chamada (`extrair_chamadas`), corrige deslizes de tipo (`normalizar_args`) e executa a ferramenta (`_execute`).
5. `FlightTools.buscar_rota` valida os argumentos e monta o contexto (horário, clima, vento, congestionamento, eventos).
6. `ProjetoBackend` calcula os tempos previstos de cada trecho (`build_cost_map`) e roda dois A\*: um com custo = tempo previsto e outro com custo = distância.
7. A ferramenta devolve a rota mais rápida, a mais curta em km e a economia de tempo.
8. O agente devolve o resultado ao LLM com o papel `tool`, e o LLM escreve a resposta final em português.

O ciclo tem no máximo 4 chamadas ao modelo por pedido (`MAX_TURNS`).

## 4. Como o custo aprendido entra na busca

O A\* é o mesmo nas Fases 1 e 2. Só a função de custo muda:

- **Fase 1:** custo = distância em km. Heurística = distância em linha reta (Haversine).
- **Fase 2:** custo = tempo previsto pelo modelo (`predicted_time`). Heurística = tempo mínimo em linha reta a 900 km/h.

`build_cost_map` aplica o modelo a cada voo e impõe um **piso** de `distância/900×60` minutos. A constante `MAX_SPEED_KMH = 900` é única e usada na heurística e no piso. Assim nenhum custo fica abaixo da estimativa e a heurística continua admissível.

Eventos pontuais usam `overrides` por trecho: `Storm` troca o clima daquele trecho, `Delay` eleva o congestionamento e `Closure` remove a aresta. Aeroportos a evitar saem do grafo (`_subrede`).

## 5. Decisões de projeto

| Decisão | Motivo |
|---|---|
| O LLM não calcula a rota | Modelos de linguagem não são confiáveis para cálculo exato de caminhos. A busca é determinística e verificável. |
| A ferramenta valida todos os argumentos | O LLM pode errar tipos, códigos ou faixas. A validação devolve `ok=false` com o motivo, em vez de quebrar. |
| Contrato `Backend` (Protocol) entre ferramentas e fases | Separa o agente do código das Fases 1 e 2, o que permite testar as ferramentas com um backend falso (`tests/test_tools.py`). |
| Interface única para os dois LLMs | `QwenAgent.run` e `FlightAgent.run` devolvem o mesmo dicionário, então a avaliação, o notebook e a interface de conversa funcionam com qualquer um. |
| Qwen local como padrão | É o modelo dos laboratórios do curso, roda no Colab sem API e sem limite de requisições. O OpenRouter fica como segundo modelo para comparação. |
| Geração determinística (`do_sample=False`) | Torna a avaliação repetível. |
| Tipo de aeronave fixo em Narrow-body | O modelo da Fase 2 exige essa característica e o usuário não a informa. É o perfil neutro do dataset. Premissa documentada. |
| Validação agrupada por rota (`GroupKFold`) | Mede se o modelo generaliza para rotas que nunca viu, que é o uso real do agente. |
| Cache de custos por contexto | O mesmo contexto não recalcula as previsões. |
| Chaves por Secrets do Colab | Nenhuma chave aparece no código. |

## 6. Dados

- `data/maps/airports.json`: catálogo de aeroportos reais com coordenadas.
- `data/maps/mapa_pequeno.json`, `mapa_medio.json` e `mapa_grande.json`: aeroportos e voos de cada cenário (10 aeroportos e 21 voos; 25 e 48; 40 e 77).
- `data/pedidos_teste.json`: 16 pedidos com o resultado esperado (usar ou não a ferramenta e com quais argumentos).
- `results/`: saídas dos experimentos (`fase1_resultados.csv`, `fase2_*.csv`, `fase3_avaliacao_*.csv` e gráficos).

## 7. Testes e reprodutibilidade

- Testes automatizados em `tests/`: grafo, mapas, BFS, A\*, heurísticas, Fase 2, ferramentas e agente Qwen. Para rodar: `python3 -m pytest tests -v`.
- O notebook `notebooks/Projeto_IA_Entrega_Final.ipynb` clona o repositório, instala as dependências, roda os testes e executa as três fases em uma sessão nova do Colab.
- Configuração por Secrets do Colab: `LLM_API_KEY`, `LLM_BASE_URL` e `LLM_MODEL` (OpenRouter) e `HF_TOKEN` (opcional, para o Hugging Face).
- O Qwen pede GPU T4 e baixa cerca de 3 GB na primeira execução.

## 8. Limitações conhecidas

- O dataset é sintético: o modelo aprende as regras que o próprio grupo definiu, não a operação aérea real.
- O tipo de aeronave é fixo na ferramenta.
- A cobertura é de malhas pequenas (até 40 aeroportos).
- O Qwen2.5-1.5B é um modelo pequeno e pode errar argumentos ou deixar de chamar a ferramenta. A validação e a avaliação em 16 pedidos medem isso.
- Na API gratuita há limite diário de requisições.
