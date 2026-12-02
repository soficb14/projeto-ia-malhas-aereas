# Proposta do projeto: Agente de Rotas Aéreas

**Disciplina:** Inteligência Artificial (MDC050), IESB, turma ENGCNM2B, 2026/2
**Professor:** Rodrigo Gonçalves
**Grupo:**

| Integrante | Matrícula | Fase |
|---|---|---|
| Sofia de Carvalho Brito | 2512130063 | Fase 1: formulação e busca |
| Victor Sousa Pereira | 2512130015 | Fase 2: dados e aprendizado |
| Pedro de Faria Mello | 2512130037 | Fase 3: agente com LLM, IA responsável e integração |

## 1. Problema

Dadas uma origem e um destino numa malha aérea dos Estados Unidos, encontrar a **melhor rota** de voos diretos. O que significa "melhor" muda ao longo do projeto:

1. **Menor distância:** o caminho com menos quilômetros.
2. **Menor tempo previsto:** a rota mais curta nem sempre é a mais rápida, porque clima, vento, congestionamento e horário mudam o tempo de cada voo.
3. **Pedido em linguagem natural:** o usuário não fala em códigos e argumentos. Ele escreve algo como "vou de Charlotte para Los Angeles, mas há tempestade em Dallas, evite passar por lá".

## 2. Por que este domínio

- A malha aérea é naturalmente um **grafo direcionado**: aeroportos são nós e voos diretos são arestas.
- As coordenadas reais dos aeroportos permitem uma **heurística natural e admissível** (distância em linha reta, fórmula de Haversine).
- Existem vários critérios de custo (distância, tempo, preço), o que torna a escolha da métrica parte do problema.
- É um cenário em que um assistente em linguagem natural tem utilidade clara.

O domínio foi aprovado pelo professor.

## 3. Dados: o que é real e o que é simulado

| Elemento | Origem |
|---|---|
| Aeroportos, códigos IATA e coordenadas (`data/maps/airports.json`) | Reais |
| Distâncias dos voos (`data/maps/mapa_*.json`) | Conferidas contra a distância em linha reta pelas coordenadas reais (`scripts/fix_map_distances.py`) |
| Tempo estimado e preço de cada voo | Fórmulas do grupo sobre a distância (`src/environment/loader.py`) |
| Dataset de treino da Fase 2 | **Sintético**, gerado por regras do grupo (`src/environment/dataset.py`) |

Os custos podem ser simulados, desde que o mapa de aeroportos seja real. O projeto declara essa limitação na seção de IA responsável.

## 4. Objetivos

**Objetivo geral:** construir um único agente que evolui em três fases, do algoritmo de busca clássico ao agente com LLM.

**Objetivos específicos**

- **Fase 1:** formular o problema em espaço de estados, implementar BFS e A\* com heurística admissível e compará-los em três mapas (10, 25 e 40 aeroportos).
- **Fase 2:** gerar um dataset, tratar valores ausentes, treinar e comparar modelos de regressão com validação cruzada e integrar o tempo previsto como custo do A\*.
- **Fase 3:** construir um agente em que um LLM interpreta o pedido, chama a ferramenta de busca e explica o resultado, sem calcular a rota por conta própria.
- **Integração:** as três fases funcionam como uma peça só, e nenhuma é descartada.

## 5. Escopo

**Dentro do escopo**

- Rotas entre os aeroportos dos três mapas, com restrições: aeroportos a evitar, eventos em um trecho (tempestade, fechamento, atraso), clima, vento, congestionamento e horário (pico ou fora do pico).
- Comparação entre o menor caminho em km e o mais rápido em minutos previstos.
- Dois LLMs comparados nos mesmos 16 pedidos de teste: Qwen2.5-1.5B-Instruct local e um modelo remoto via OpenRouter.
- Interface de conversa dentro do notebook.

**Fora do escopo**

- Preços reais de passagem, reservas, hotéis e disponibilidade de voos.
- Dados operacionais reais de companhias aéreas.
- Tipo de aeronave informado pelo usuário: a ferramenta assume **Narrow-body**, premissa documentada.

## 6. Abordagem técnica

| Fase | Técnica | Onde está |
|---|---|---|
| 1 | Grafo direcionado, BFS, A\* com heurística de Haversine, verificação de admissibilidade (`check_heuristic`) | `src/environment/`, `src/search/` |
| 2 | Pipeline do scikit-learn (imputação, padronização, One-Hot), Baseline, Regressão Linear e Random Forest, `KFold` e `GroupKFold` por rota, mapa de custos por trecho | `src/environment/dataset.py`, `src/environment/model.py` |
| 3 | LLM com chamada de ferramentas (`buscar_rota`, `listar_aeroportos`), prompts versionados (v1 a v4), validação dos argumentos pela ferramenta | `src/agent/` |

## 7. Critérios de sucesso

- **Fase 1:** o A\* devolve sempre a rota de menor distância (0 violações da heurística), e o experimento mostra em que casos a BFS não acha a mais curta.
- **Fase 2:** o melhor modelo supera o baseline por margem clara na validação cruzada agrupada por rota, e a mudança de custo altera a decisão da busca.
- **Fase 3:** o agente aciona a ferramenta corretamente e devolve uma rota válida em pelo menos 15 pedidos de teste, com análise dos casos em que falha.
- **Reprodutibilidade:** o notebook roda do início ao fim em uma sessão nova do Colab, sem chave de API no código.

## 8. Riscos e como tratá-los

| Risco | Tratamento |
|---|---|
| O LLM inventa rota, tempo ou distância | A rota só vem da ferramenta; o prompt proíbe calcular; a avaliação confere se a resposta cita a rota real |
| O modelo de tempo reproduz só a simulação | Declarado como limitação; validação agrupada por rota mede a generalização |
| Limite diário de requisições da API gratuita | O Qwen local não depende de API; a avaliação aborta sem salvar resultados falsos após 3 falhas seguidas |
| Pedido fora do escopo ou com instruções maliciosas | Regras do prompt e pedidos de teste dedicados (fora do escopo e injeção de instruções) |
| Dados pessoais | O projeto não usa dados pessoais |

## 9. Cronograma

| Data | Entrega |
|---|---|
| 16/09/2026 | Marco 1: Fase 1 (agente de busca e relatório) |
| 11/11/2026 | Artefato final: Fases 2 e 3, notebook no Colab, relatório em PDF e arquivo AUTORES |
| 02/12/2026 | Apresentação e arguição (data combinada com o professor) |

## 10. Entregáveis

- Repositório com código, testes automatizados (`tests/`) e resultados (`results/`).
- Notebook `notebooks/Projeto_IA_Entrega_Final.ipynb`, executável no Google Colab.
- Relatório em PDF de 4 a 8 páginas, com seção de IA responsável e declaração de uso de ferramentas de IA.
- Arquivo AUTORES com a fase de cada integrante.
