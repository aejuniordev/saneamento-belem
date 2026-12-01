# Metodologia

Desempenho do saneamento de Belém entre os municípios da Região Norte, avaliado com DEMATEL, BWM e MULTIMOORA. Os cálculos estão em [`notebook/analise_saneamento_belem.ipynb`](notebook/analise_saneamento_belem.ipynb).

## 1. Desenho da pesquisa

O estudo segue a sequência da Fig. 1. Um formulário online coletou os julgamentos dos especialistas para o DEMATEL e o BWM. O DEMATEL gera a proeminência de cada critério e o BWM gera os pesos. O produto dos dois dá os pesos integrados, que o MULTIMOORA usa junto com a matriz de desempenho. O resultado foi comparado com o Ranking do Saneamento do Instituto Trata Brasil e submetido a testes de robustez.

![Desenho da pesquisa](artigo/figuras/fig1_framework.png)

**Fig. 1.** Desenho da pesquisa. C6 e C7 entram só na análise causal; o ranking usa C1–C5.

## 2. Alternativas, critérios e dados

A unidade de análise é o município. A amostra tem os dez municípios da Região Norte presentes no Ranking do Saneamento 2026:

- as sete capitais da região: Belém, Boa Vista, Macapá, Manaus, Palmas, Porto Velho e Rio Branco;
- três outros municípios do Pará entre os 100 mais populosos do Brasil: Ananindeua, Parauapebas e Santarém.

O MULTIMOORA faz uma avaliação relativa. Por isso, comparar Belém com municípios amazônicos de contexto parecido informa mais do que compará-la com capitais de outras regiões, o que só confirmaria a distância.

A Tabela 1 lista os critérios. C1 a C5 são indicadores de serviço do SINISA 2024, obtidos pela tabela-resumo do ranking [3], e cada um tem meta ou referência oficial. C6 e C7 descrevem o contexto econômico e demográfico [24, 25] e entram apenas no DEMATEL, por três motivos:

1. descrevem as condições em que o serviço é prestado, não o desempenho do serviço;
2. o ranking do Trata Brasil não os pontua;
3. o sentido deles é discutível: uma população maior pode significar um desafio maior para universalizar o serviço ou ganhos de escala.

O ranking com os sete critérios aparece como teste de sensibilidade.

**Tabela 1.** Critérios de avaliação

| Código | Indicador | Tipo | Papel | Fonte | Meta ou referência |
|:---|:---|:---|:---|:---|:---|
| C1 | Atendimento total de água, IAG0001 (%) | Benefício | Ranking | SINISA 2024 [3] | 99% até 2033 [1] |
| C2 | Atendimento total de coleta de esgoto, IES0001 (%) | Benefício | Ranking | SINISA 2024 [3] | 90% até 2033 [1] |
| C3 | Esgoto tratado em relação à água consumida, IES2003 (%) | Benefício | Ranking | SINISA 2024 [3] | 90% até 2033 [1] |
| C4 | Perdas de água na distribuição, IAG2013 (%) | Custo | Ranking | SINISA 2024 [3] | ≤ 25% a partir de 2033 [4] |
| C5 | Investimento médio por habitante, 2020–2024 (R$/hab./ano) | Benefício | Ranking | SINISA 2024 [3] | R$ 225 por habitante [2] |
| C6 | PIB per capita, 2023 (R$ mil/hab.) | — | Contexto | IBGE [24, 25] | — |
| C7 | População residente, Censo 2022 (mil hab.) | — | Contexto | IBGE [25] | — |

A Tabela 2 mostra a matriz de desempenho. Como o indicador de tratamento é calculado em relação à água consumida, o valor publicado para Boa Vista passa de 100% (107,90%); para o ranking, ele foi limitado a 100%. C6 é o PIB municipal de 2023 dividido pela população do Censo 2022. A posição no ranking do Trata Brasil não entra no cálculo e serve só para a validação externa.

**Tabela 2.** Matriz de desempenho dos dez municípios (C1–C5: 2024; C6: 2023; C7: 2022)

| Município | C1 (%) | C2 (%) | C3 (%) | C4 (%) | C5 (R$) | C6 (R$ mil) | C7 (mil hab.) | Posição Trata Brasil |
|:---|---:|---:|---:|---:|---:|---:|---:|:---|
| Palmas | 98,03 | 77,42 | 69,98 | 29,42 | 147,27 | 46,8 | 303 | 1 (40) |
| Boa Vista | 96,97 | 92,01 | 100,00ᵃ | 57,75 | 43,40 | 44,1 | 413 | 2 (41) |
| Manaus | 97,13 | 32,35 | 22,78 | 45,25 | 123,15 | 61,9 | 2.064 | 3 (82) |
| Ananindeua | 39,39 | 37,27 | 27,28 | 26,40 | 22,28 | 24,0 | 479 | 4 (91) |
| Macapá | 76,05 | 14,94 | 23,82 | 37,84 | 106,07 | 41,7 | 443 | 5 (93) |
| **Belém** | **88,18** | **25,27** | **24,95** | **58,96** | **78,95** | **31,1** | **1.303** | **6 (94)** |
| Parauapebas | 90,26 | 20,71 | 41,54 | 70,68 | 45,12 | 98,6 | 268 | 7 (96) |
| Rio Branco | 46,74 | 25,07 | 44,53 | 53,35 | 8,99 | 35,5 | 365 | 8 (98) |
| Porto Velho | 30,74 | 8,69 | 19,72 | 41,69 | 61,19 | 55,2 | 460 | 9 (99) |
| Santarém | 44,93 | 3,28 | 9,26 | 57,00 | 35,24 | 26,2 | 332 | 10 (100) |

ᵃ Valor publicado 107,90%, limitado a 100%. Posição Trata Brasil: entre os dez municípios (posição nacional entre parênteses). Fontes: SINISA 2024 via [3]; IBGE [24, 25].

Arquivos: [`dados/matriz_desempenho_sinisa2024.csv`](dados/matriz_desempenho_sinisa2024.csv) e [`dados/contexto_ibge.csv`](dados/contexto_ibge.csv).

## 3. Painel de especialistas

Um formulário online, aberto em novembro de 2026, apresentou os critérios e coletou os julgamentos depois de um termo de consentimento. Cada respondente:

- preencheu uma matriz de influência direta 7 × 7 para o DEMATEL (42 julgamentos numa escala de 0 a 4);
- para o BWM, escolheu o melhor e o pior critério e comparou o melhor com cada critério e cada critério com o pior, numa escala de 1 a 9.

O formulário pedia os vetores completos *melhor-sobre-outros* e *outros-sobre-pior*, então a comparação melhor-sobre-pior foi respondida duas vezes.

Responderam cinco pessoas: três de universidades ou pesquisa e duas de movimentos sociais ou da sociedade civil. Quatro declararam menos de dois anos de experiência com saneamento e uma declarou de seis a dez anos. Nomes e e-mails foram retirados antes da análise, e os respondentes são identificados como E1 a E5, na ordem de envio ([`dados/respostas_painel_anonimizado.csv`](dados/respostas_painel_anonimizado.csv)).

As matrizes individuais do DEMATEL foram agregadas pela média aritmética antes do cálculo da matriz de influência total. Os pesos individuais do BWM também foram agregados pela média aritmética, e a média geométrica foi testada como alternativa.

A qualidade das respostas foi avaliada por quatro indicadores:

- a distribuição das notas do DEMATEL;
- o número de linhas com um único valor repetido;
- a concordância entre as duas respostas à comparação melhor-sobre-pior;
- a razão de consistência do BWM baseada nas entradas (*input-based*).

## 4. DEMATEL

Seja $A = [a_{ij}]$ a matriz de influência direta, em que $a_{ij} \in \lbrace 0, 1, 2, 3, 4 \rbrace$ indica o quanto o critério $i$ influencia o critério $j$ (0: nenhuma; 4: muito alta), com $a_{ii} = 0$. A matriz é normalizada pela maior soma de linha ou coluna (Eq. 1). A matriz de influência total $T$ soma todos os caminhos diretos e indiretos (Eq. 2) [7].

```math
s = \max\left(\max_i \sum_j a_{ij},\ \max_j \sum_i a_{ij}\right), \qquad X = \frac{A}{s} \tag{1}
```

```math
T = X(I - X)^{-1} \tag{2}
```

Para cada critério, a influência exercida $D_i$ é a soma da linha de $T$ e a influência recebida $R_i$ é a soma da coluna (Eq. 3):

- a **proeminência** $D_i + R_i$ mede o quanto o critério participa do sistema;
- a **relação** $D_i - R_i$ indica o papel do critério: causa quando é positiva, efeito quando é negativa.

O mapa causal mantém as relações com $t_{ij}$ acima do limiar $\alpha$, que é a média de $T$ (Eq. 4).

```math
D_i = \sum_j t_{ij}, \qquad R_i = \sum_j t_{ji} \tag{3}
```

```math
\alpha = \frac{1}{n^2} \sum_{i=1}^{n} \sum_{j=1}^{n} t_{ij} \tag{4}
```

## 5. BWM (Best-Worst Method)

Dados o melhor critério $B$, o pior critério $W$, as comparações melhor-sobre-outros $a_{Bj}$ e as comparações outros-sobre-pior $a_{jW}$, o modelo linear de Rezaei [10] encontra os pesos que minimizam o maior desvio $\xi^L$ (Eq. 5).

```math
\min\ \xi^L \quad \text{s.a.} \quad |w_B - a_{Bj} w_j| \le \xi^L,\quad |w_j - a_{jW} w_W| \le \xi^L,\quad \sum_j w_j = 1,\quad w_j \ge 0,\quad \forall j \tag{5}
```

A consistência foi medida pela razão baseada nas entradas (Eq. 6) e comparada com os limiares de Liang *et al.* [12]. Para sete critérios, esses limiares vão de 0,1294 ($a_{BW} = 3$) a 0,3403 ($a_{BW} = 9$).

```math
CR^I = \max_j \frac{|a_{Bj}\, a_{jW} - a_{BW}|}{a_{BW}^2 - a_{BW}} \tag{6}
```

Regras adotadas:

- quando o respondente deu valores diferentes para a comparação melhor-sobre-pior nos dois vetores, os dois valores foram mantidos como restrições; a razão foi calculada para cada um e o menor valor foi reportado;
- o melhor e o pior critério comparados consigo mesmos receberam valor 1;
- como o ranking usa C1 a C5, os pesos do grupo para esses cinco critérios foram renormalizados para somar 1.

## 6. Pesos integrados

O BWM expressa a importância de cada indicador na avaliação, enquanto o DEMATEL mede o quanto o indicador participa do sistema. Seguindo a versão anterior deste estudo, o peso BWM de cada critério do ranking foi multiplicado pela sua proeminência no DEMATEL 7 × 7 e renormalizado (Eq. 7). Assim, os critérios de contexto influenciam os pesos por meio da proeminência dos critérios de serviço, sem entrar no ranking.

```math
w_j' = \frac{w_j\,(D_j + R_j)}{\sum_{k=1}^{5} w_k\,(D_k + R_k)} \tag{7}
```

## 7. MULTIMOORA

Seja $x_{ij}$ o desempenho do município $i$ no critério $j$, e sejam $\mathcal{B}$ e $\mathcal{C}$ os conjuntos de critérios de benefício e de custo. A normalização vetorial (Eq. 8) torna comparáveis critérios com unidades diferentes. Os municípios são então avaliados por três perspectivas [14, 15]:

- **Sistema de razão (RS):** Eq. 9; quanto maior, melhor.
- **Ponto de referência (RP):** Eq. 10, em que $r_j$ é o melhor valor ponderado observado no critério $j$; quanto menor, melhor.
- **Forma multiplicativa completa (FMF):** Eq. 11; quanto maior, melhor.

```math
x_{ij}^* = \frac{x_{ij}}{\sqrt{\sum_{i} x_{ij}^2}} \tag{8}
```

```math
y_i = \sum_{j \in \mathcal{B}} w_j x_{ij}^* - \sum_{j \in \mathcal{C}} w_j x_{ij}^* \tag{9}
```

```math
d_i = \max_j \left| r_j - w_j x_{ij}^* \right| \tag{10}
```

```math
U_i = \frac{\prod_{j \in \mathcal{B}} x_{ij}^{\,w_j}}{\prod_{j \in \mathcal{C}} x_{ij}^{\,w_j}} \tag{11}
```

Cada perspectiva tem um viés próprio:

- o RS é aditivo e totalmente compensatório;
- o RP considera só o critério em que o município está mais longe da referência;
- a FMF penaliza valores muito baixos.

As três ordens foram consolidadas por dominância par a par: o município $i$ domina $k$ quando fica melhor colocado em pelo menos duas das três perspectivas. A ordem final segue o número de municípios dominados, com a menor soma das três posições como desempate. Com três ordens completas, isso equivale à regra de Copeland e simplifica a teoria da dominância usada no método original [15].

## 8. Validação e robustez

A ordem final foi comparada com a ordem dos mesmos dez municípios no ranking de 2026 pelo coeficiente de Spearman (Eq. 12), em que $\delta_i$ é a diferença entre as duas posições do município $i$, e pelo $\tau$ de Kendall.

```math
\rho = 1 - \frac{6 \sum_i \delta_i^2}{n(n^2 - 1)} \tag{12}
```

Não se espera concordância perfeita, porque a nota do Trata Brasil é construída com nove indicadores, metas fixas e pesos próprios [3]. Para separar o efeito do método do efeito dos indicadores, as regras oficiais de pontuação foram aplicadas aos seis indicadores disponíveis para os dez municípios: atendimento total de água e de esgoto, tratamento, investimento total e os dois indicadores de perdas, que somam 70% do peso oficial.

Os testes de robustez cobriram os pesos, o painel e os critérios:

- (a) pesos BWM sem o ajuste do DEMATEL, pesos iguais, pesos só dos três pesquisadores e média geométrica dos pesos individuais;
- (b) cada peso integrado aumentado e reduzido em 20%, com renormalização;
- (c) peso da coleta de esgoto variando de 0,05 a 0,80, com os outros pesos mantidos em proporção;
- (d) retirada de um respondente por vez;
- (e) 5.000 reamostragens *bootstrap* dos cinco respondentes;
- (f) 20.000 vetores de pesos aleatórios sorteados uniformemente no simplex, com cinco e com sete critérios;
- (g) ranking com C6 e C7 como critérios, nas quatro combinações de sentido benefício/custo.

Por fim, os cenários de melhoria para Belém alteraram apenas os valores de Belém e recalcularam o modelo inteiro. Isso é necessário porque uma mudança em um município altera a normalização e o ponto de referência de todos os outros.

Os resultados de cada etapa estão em [`resultados/`](resultados/).

## 9. Implementação

Todos os cálculos foram implementados em Python com NumPy [26], SciPy [27], pandas [28] e Matplotlib [29]. O modelo linear do BWM foi resolvido com o solver HiGHS [30] via SciPy. O notebook [`notebook/analise_saneamento_belem.ipynb`](notebook/analise_saneamento_belem.ipynb) e a planilha com fórmulas [`planilhas/calculos_saneamento_belem.xlsx`](planilhas/calculos_saneamento_belem.xlsx) reproduzem todas as tabelas e figuras.

## Referências

Numeração igual à do artigo.

[1] Brasil. (2020). *Lei nº 14.026, de 15 de julho de 2020. Atualiza o marco legal do saneamento básico.* Diário Oficial da União. https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2020/lei/l14026.htm

[2] Instituto Trata Brasil. (2026). *Ranking do Saneamento 2026: Release.* https://tratabrasil.org.br/wp-content/uploads/2026/03/Release-Ranking-2026_vf.pdf

[3] GO Associados, & Instituto Trata Brasil. (2026). *Ranking do Saneamento 2026 (SINISA 2024).* https://tratabrasil.org.br/wp-content/uploads/2026/03/Estudo-da-GO-Associados-Ranking-do-Saneamento-de-2026.pdf

[4] Brasil. Ministério das Cidades. (2024). *Portaria MCID nº 788, de 1º de agosto de 2024.* Diário Oficial da União.

[7] Si, S.-L., You, X.-Y., Liu, H.-C., & Zhang, P. (2018). DEMATEL technique: A systematic review of the state-of-the-art literature on methodologies and applications. *Mathematical Problems in Engineering, 2018*, 3696457. https://doi.org/10.1155/2018/3696457

[9] Rezaei, J. (2015). Best-worst multi-criteria decision-making method. *Omega, 53*, 49–57. https://doi.org/10.1016/j.omega.2014.11.009

[10] Rezaei, J. (2016). Best-worst multi-criteria decision-making method: Some properties and a linear model. *Omega, 64*, 126–130. https://doi.org/10.1016/j.omega.2015.12.001

[12] Liang, F., Brunelli, M., & Rezaei, J. (2020). Consistency issues in the best worst method: Measurements and thresholds. *Omega, 96*, 102175. https://doi.org/10.1016/j.omega.2019.102175

[14] Brauers, W. K. M., & Zavadskas, E. K. (2010). Project management by MULTIMOORA as an instrument for transition economies. *Technological and Economic Development of Economy, 16*(1), 5–24. https://doi.org/10.3846/tede.2010.01

[15] Hafezalkotob, A., Hafezalkotob, A., Liao, H., & Herrera, F. (2019). An overview of MULTIMOORA for multi-criteria decision-making: Theory, developments, applications, and challenges. *Information Fusion, 51*, 145–177. https://doi.org/10.1016/j.inffus.2018.12.002

[24] IBGE. (2025). *Produto Interno Bruto dos Municípios 2023* (SIDRA, Tabela 5938). https://sidra.ibge.gov.br/tabela/5938

[25] IBGE. (2023). *Censo Demográfico 2022: População residente* (SIDRA, Tabela 4709). https://sidra.ibge.gov.br/tabela/4709

[26] Harris, C. R., Millman, K. J., van der Walt, S. J., *et al.* (2020). Array programming with NumPy. *Nature, 585*, 357–362. https://doi.org/10.1038/s41586-020-2649-2

[27] Virtanen, P., Gommers, R., Oliphant, T. E., *et al.* (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*, 261–272. https://doi.org/10.1038/s41592-019-0686-2

[28] McKinney, W. (2010). Data structures for statistical computing in Python. In *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

[29] Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

[30] Huangfu, Q., & Hall, J. A. J. (2018). Parallelizing the dual revised simplex method. *Mathematical Programming Computation, 10*(1), 119–142. https://doi.org/10.1007/s12532-017-0130-5
