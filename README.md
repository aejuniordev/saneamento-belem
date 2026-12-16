# Saneamento em Belém: DEMATEL, BWM e MULTIMOORA

Notebook do artigo **"Sanitation Performance of Belém in the Brazilian North Region: A DEMATEL–BWM–MULTIMOORA Assessment with a Pilot Expert Panel"** (submetido ao JIDMIS), desenvolvido na disciplina *Modelos de Decisão Multicritério* (PPGEE/UFPA).

Autores: Acknowledgements removed for blind review, Acknowledgements removed for blind review, Acknowledgements removed for blind review e Acknowledgements removed for blind review.

## Objetivo

Comparar o saneamento de Belém com os outros nove municípios da Região Norte do Ranking do Saneamento 2026 (Trata Brasil), usando dados do SINISA 2024 e do IBGE e um painel piloto de especialistas.

## [Metodologia](METODOLOGIA.md)

O DEMATEL mapeia causa e efeito entre os critérios, o BWM gera os pesos e o MULTIMOORA ordena os municípios. O ranking é validado contra o do Trata Brasil e passa por testes de robustez.

## Principais resultados

- Belém ficou em 4º lugar, atrás de Palmas, Boa Vista e Manaus, praticamente empatada com Macapá.
- O ranking concorda com o do Trata Brasil (Spearman ρ = 0,95; Kendall τ = 0,87).
- Para chegar ao 3º lugar, Belém precisaria de 50% de coleta de esgoto e 40% de perdas ao mesmo tempo.
- Com apenas 5 respondentes, os resultados são exploratórios.

## Como executar

```bash
pip install numpy scipy pandas matplotlib jupyter
jupyter lab notebook/analise_saneamento_belem.ipynb
```

O notebook lê `../dados` e grava em `../resultados` e `../artigo/figuras`.
