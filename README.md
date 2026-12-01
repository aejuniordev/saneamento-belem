# Saneamento em Belém: DEMATEL, BWM e MULTIMOORA

Trabalho da disciplina *Tópicos Especiais em Computação Aplicada – Modelos de Decisão Multicritério* (PPGEE/UFPA), que deu origem ao artigo
**"Sanitation Performance of Belém in the Brazilian North Region: A DEMATEL–BWM–MULTIMOORA Assessment with a Pilot Expert Panel"** (submetido ao *Journal of Intelligent Decision Making and Information Science*, JIDMIS).

Autores: Augusto Junior, Falcão Neto, José Flávio Andrade e Marcos Seruffo.

## Objetivo

Avaliar o desempenho do saneamento de Belém em relação aos dez municípios da Região Norte presentes no Ranking do Saneamento 2026 do Instituto Trata Brasil, combinando três métodos de decisão multicritério com dados oficiais (SINISA 2024 e IBGE) e um painel piloto de especialistas.

O trabalho tem quatro objetivos específicos:

1. estruturar, com o DEMATEL, as relações de causa e efeito entre cinco indicadores de serviço e duas variáveis de contexto (PIB per capita e população);
2. ponderar os indicadores de serviço com o BWM, ajustado pela proeminência do DEMATEL;
3. ordenar os dez municípios com o MULTIMOORA e comparar o resultado com o ranking do Trata Brasil;
4. testar o quanto o resultado depende dos pesos, dos membros do painel e do tratamento dado às variáveis de contexto.

### Por que Belém?

Em 2024, só 25,27% da população de Belém tinha coleta de esgoto e 58,96% da água distribuída era perdida, longe das metas do Marco Legal do Saneamento para 2033 (99% de água e 90% de coleta e tratamento de esgoto). A cidade ficou em 94º lugar entre os 100 maiores municípios do país. Rankings compostos mostram onde o município está, mas não explicam por que ele está ali nem quais indicadores condicionam os outros, e são essas as perguntas que o trabalho tenta responder.

## Principais resultados

- Belém ficou em 4º lugar entre os dez municípios, atrás de Palmas, Boa Vista e Manaus.
- O ranking concordou bastante com o do Trata Brasil (Spearman ρ = 0,95; Kendall τ = 0,87).
- O painel deu pesos quase iguais aos cinco critérios de serviço (de 0,14 a 0,23).
- O 4º lugar de Belém é praticamente um empate com Macapá. Ele se manteve em 58% das reamostragens do painel e em 8 de 10 perturbações de ±20% nos pesos.
- As três primeiras e as três últimas posições são robustas. O meio do ranking e a estrutura causal dependem de julgamentos que precisam ser confirmados por um painel maior.
- Para subir para o 3º lugar, Belém precisaria aumentar a coleta de esgoto para 50% e, ao mesmo tempo, reduzir as perdas para 40%; uma mudança sem a outra não basta.

## Metodologia

```
Painel de especialistas ──► DEMATEL (7 critérios) ──► proeminência D+R ─┐
                        └─► BWM (7 critérios) ─────► pesos ─────────────┴─► pesos integrados
                                                                               │
Matriz de desempenho (C1–C5, SINISA 2024) ─────────────────────────► MULTIMOORA ──► ranking
                                                                               │
                                        validação (Trata Brasil) + testes de robustez
```

A descrição completa, com critérios, equações e testes de robustez, está em [`notebook/METODOLOGIA.md`](notebook/METODOLOGIA.md).

| Código | Critério | Tipo | Papel |
|:---|:---|:---|:---|
| C1 | Atendimento total de água (%) | Benefício | Ranking |
| C2 | Atendimento total de coleta de esgoto (%) | Benefício | Ranking |
| C3 | Esgoto tratado em relação à água consumida (%) | Benefício | Ranking |
| C4 | Perdas de água na distribuição (%) | Custo | Ranking |
| C5 | Investimento médio por habitante, 2020–2024 (R$/hab./ano) | Benefício | Ranking |
| C6 | PIB per capita, 2023 | — | Só contexto (DEMATEL) |
| C7 | População, Censo 2022 | — | Só contexto (DEMATEL) |

## Estrutura do repositório

```
├── README.md
├── notebook/
│   ├── analise_saneamento_belem.ipynb   # reproduz todos os números, tabelas e figuras
│   └── METODOLOGIA.md                   # metodologia detalhada
├── dados/                               # entradas (SINISA 2024, IBGE, respostas anonimizadas do painel)
├── resultados/                          # saídas do notebook (CSV e resultados.json)
├── planilhas/
│   └── calculos_saneamento_belem.xlsx   # mesmos cálculos com fórmulas
└── artigo/
    ├── saneamento_belem_modificado.docx
    └── figuras/                         # figuras geradas pelo notebook
```

## Como executar

1. Instale as dependências (Python 3.10 ou superior):

   ```bash
   pip install numpy scipy pandas matplotlib jupyter
   ```

2. Abra o notebook **a partir da pasta `notebook/`**, porque os caminhos são relativos (`../dados`, `../resultados`):

   ```bash
   cd notebook
   jupyter lab analise_saneamento_belem.ipynb
   ```

3. Execute todas as células. A seção **0. Fonte Carlito** baixa e registra automaticamente a fonte usada nas figuras, sem precisar de `sudo`.

As tabelas vão para `resultados/` e as figuras para `artigo/figuras/`.

## Limitações

Os resultados vêm de uma coleta piloto, com 5 respondentes, e devem ser lidos como exploratórios. 72% das notas do DEMATEL foram 3 ou 4, então o mapa causal quase não distinguiu os critérios. Além disso, nenhuma das cinco respostas do BWM atingiu os limiares de consistência da literatura.

## Fontes dos dados

- SINISA 2024, via *Ranking do Saneamento 2026*, de GO Associados e Instituto Trata Brasil.
- IBGE: PIB dos Municípios 2023 (SIDRA, Tabela 5938) e Censo Demográfico 2022 (SIDRA, Tabela 4709).
