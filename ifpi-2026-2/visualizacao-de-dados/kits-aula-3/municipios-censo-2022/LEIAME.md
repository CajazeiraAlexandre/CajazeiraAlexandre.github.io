# Kit E · Renda, alfabetização e território nos municípios

Atividade prática da Aula 3 (narrativa com dados) · Tópicos Especiais (IFPI) · Prof. Alexandre Cajazeira · 2026.

Como vivem os moradores dos 5.570 municípios brasileiros com dados no Censo 2022: população, renda domiciliar, alfabetização e urbanização, por região, no Semiárido e nos Territórios de Desenvolvimento do Piauí.

Arquivos em CSV (UTF-8, separados por vírgula, ponto como separador decimal, célula vazia = sem dado na fonte).

## `municipios_brasil.csv` (5.571 linhas)

Uma linha por município do país: população, renda, alfabetização, urbanização, PIB e Bolsa Família.

| Coluna | Descrição |
|---|---|
| `cod_ibge` | Código do município no IBGE (7 dígitos). |
| `municipio` | Nome do município. |
| `uf` | Sigla do estado. |
| `regiao` | Grande região. |
| `semiarido` | 'sim' se o município está na delimitação do Semiárido (situação de 2022). |
| `territorio_pi` | Território de Desenvolvimento, só para os municípios do Piauí. |
| `populacao` | População residente no Censo 2022. |
| `renda_domiciliar_per_capita` | Rendimento domiciliar per capita médio do município no Censo 2022, em reais por mês. |
| `alfabetizacao_15mais` | % das pessoas de 15 anos ou mais que sabem ler e escrever (Censo 2022). |
| `pct_urbana` | % da população em situação urbana (Censo 2022). |
| `pib_per_capita` | PIB do município em 2022 ÷ população do Censo 2022, em reais por habitante no ano. |
| `pct_pessoas_bolsa_familia` | Pessoas beneficiárias do Bolsa Família em setembro de 2026 ÷ população do Censo 2022, em %. |
| `observacao` | Explica as células vazias. |

## `municipios_piaui.csv` (224 linhas)

Os 224 municípios do Piauí, com o Território de Desenvolvimento.

| Coluna | Descrição |
|---|---|
| `cod_ibge` | Código do município no IBGE. |
| `municipio` | Nome do município. |
| `territorio` | Território de Desenvolvimento do Piauí (12). |
| `semiarido` | 'sim' se o município está no Semiárido. |
| `populacao` | População residente no Censo 2022. |
| `renda_domiciliar_per_capita` | Rendimento domiciliar per capita médio do município no Censo 2022, em reais por mês. |
| `alfabetizacao_15mais` | % das pessoas de 15 anos ou mais que sabem ler e escrever (Censo 2022). |
| `pct_urbana` | % da população em situação urbana (Censo 2022). |
| `pib_per_capita` | PIB do município em 2022 ÷ população do Censo 2022, em reais por habitante no ano. |
| `pct_pessoas_bolsa_familia` | Pessoas beneficiárias do Bolsa Família em setembro de 2026 ÷ população do Censo 2022, em %. |

## `municipios_grupos_resumo.csv` (50 linhas)

Resumo por grupo: Brasil, regiões, Semiárido, estados e territórios do Piauí.

| Coluna | Descrição |
|---|---|
| `recorte` | Brasil ou Piauí (de onde são os municípios do grupo). |
| `tipo_grupo` | pais, regiao, semiarido, uf, estado ou territorio. |
| `grupo` | Nome do grupo (ex.: Nordeste, PI, Serra da Capivara). |
| `municipios` | Municípios do grupo. |
| `municipios_com_dado` | Municípios do grupo com dados do Censo 2022. |
| `populacao` | Soma da população dos municípios do grupo (Censo 2022). |
| `renda_mediana` | Mediana da renda domiciliar per capita dos municípios do grupo, em reais. |
| `alfabetizacao_mediana` | Mediana da alfabetização (15 anos ou mais) dos municípios do grupo, em %. |
| `pct_urbana_mediana` | Mediana do % de população urbana dos municípios do grupo. |
| `pib_per_capita_mediana` | Mediana do PIB per capita dos municípios do grupo, em reais. |
| `pct_pessoas_bolsa_familia_mediana` | Mediana do % de pessoas no Bolsa Família dos municípios do grupo. |

## `municipios_faixas_de_populacao.csv` (6 linhas)

Municípios e população por faixa de tamanho.

| Coluna | Descrição |
|---|---|
| `faixa` | Faixa de população do município. |
| `populacao_minima` | Limite inferior da faixa. |
| `populacao_maxima` | Limite superior da faixa (vazio na última). |
| `municipios` | Municípios na faixa. |
| `pct_municipios` | % dos municípios com dado. |
| `populacao` | Soma da população da faixa. |
| `pct_populacao` | % da população do país. |
| `renda_mediana` | Mediana da renda domiciliar per capita dos municípios do grupo, em reais. |
| `alfabetizacao_mediana` | Mediana da alfabetização (15 anos ou mais) dos municípios do grupo, em %. |

## Nota metodológica

- **Fonte:** Do autor (Alexandre Cajazeira), a partir do IBGE, Censo Demográfico 2022 (SIDRA, tabelas 10211, 9543 e 10295 (https://sidra.ibge.gov.br/pesquisa/censo-demografico/demografico-2022/inicial)), PIB dos Municípios 2022 (SIDRA, tabela 5938 (https://sidra.ibge.gov.br/tabela/5938)) e delimitação do Semiárido (IBGE/Sudene, situação de 2022), e do MDS, Bolsa Família (VIS DATA (https://aplicacoes.mds.gov.br/sagi/vis/data3/)).
- **Data dos dados:** Censo e PIB de 2022 (consulta em 07/10/2026); Bolsa Família de setembro de 2026 (consulta em 13/10/2026). Bases preparadas em 27/10/2026 e 23/11/2026.
- **Recorte:** Os 5.571 municípios do Brasil (5.570 com dados do Censo 2022), com detalhe para os 224 do Piauí.
- **Unidade:** Município. Nos resumos, grupo de municípios (região, Semiárido, estado, Território de Desenvolvimento, faixa de população).
- **Como foi calculado:** Indicadores municipais como publicados pelo IBGE; % urbana = população urbana ÷ população; PIB per capita = PIB de 2022 ÷ população do Censo 2022; % no Bolsa Família = pessoas beneficiárias em setembro de 2026 ÷ população do Censo 2022. Nos resumos, mediana dos municípios do grupo (cada município conta uma vez; células vazias ficam fora) e soma da população. Correlação de Pearson entre os municípios com os dois valores.
- **O que o dado não permite concluir:** Mediana de municípios não é a média da população: um município de 3 mil habitantes pesa o mesmo que uma capital. O que vale para o conjunto dos municípios não vale para cada pessoa (um município de renda alta tem moradores pobres). Correlação não é causa. São retratos de datas diferentes (2022 e 2026), sem evolução no tempo.

## Limites deste kit

- Boa Esperança do Norte (MT), instalado depois do Censo 2022, está na lista sem nenhum dado: a linha foi mantida vazia.
- Itaubal (AP) fica sem o percentual do Bolsa Família: os beneficiários de 2026 superam a população de 2022 (denominador desatualizado).
- O percentual do Bolsa Família divide pessoas de 2026 pela população de 2022; onde a população cresceu, ele fica superestimado.
- PIB per capita muito alto em municípios pequenos com petróleo, mineração ou indústria é dado real, não erro: investigue antes de usar.
- Territórios de Desenvolvimento vêm de fonte secundária (composição compilada a partir da legislação estadual).
- Não há renda por pessoa nem por domicílio: só a média de cada município.

## Achados iniciais

Ponto de partida, não roteiro: confira, escolha, combine e procure outros.

1. O país é feito de municípios pequenos, mas as pessoas estão nos grandes: 3.860 dos 5.570 municípios com dado no Censo 2022 (69,3%) têm menos de 20 mil habitantes e somam 32,0 milhões de pessoas (15,8% da população); os 41 com mais de 500 mil somam 58,9 milhões (29,0%).
2. A renda domiciliar per capita vai de R$ 288,65 em Uiramutã (RR) a R$ 4.299,91 em Nova Lima (MG), 14,9 vezes; no município mediano do país, é de R$ 1.182,54.
3. Por região, a mediana da renda dos municípios vai de R$ 728,64 no Nordeste e R$ 849,50 no Norte a R$ 1.663,89 no Sul (2,3 vezes a do Nordeste).
4. Na alfabetização de quem tem 15 anos ou mais, o município mediano tem 90,6%; 1.080 municípios ficam abaixo de 80%, dos quais 1.011 (93,6%) no Nordeste. O menor valor é o de Alto Alegre (RR): 63,2%.
5. O Semiárido reúne 1.477 municípios e 31,0 milhões de pessoas; neles, a mediana da renda é de R$ 743,48 e a da alfabetização, 79,4%; fora do Semiárido, R$ 1.365,46 e 92,9%.
6. Entre os municípios, renda e alfabetização andam juntas (correlação de Pearson r = 0,79, n = 5.570); renda e percentual de pessoas no Bolsa Família andam em sentidos opostos (r = −0,85, n = 5.569).
7. Contraponto: PIB per capita não é renda das famílias. O maior PIB per capita do país é o de Saquarema (RJ), R$ 842.005 por habitante, e a renda domiciliar per capita ali é de R$ 1.491,00, a 1.515ª do país; a correlação entre as duas medidas é de r = 0,40, bem menor que a da renda com a alfabetização.
8. No Piauí, 216 dos 224 municípios estão no Semiárido e o município mediano tem renda de R$ 705,83 e alfabetização de 76,7% (a 2ª menor mediana entre as 27 UFs). Só 3 municípios do estado superam a mediana nacional da renda; a maior é a de Teresina (R$ 1.559,89) e a menor, a de Assunção do Piauí (R$ 499,26).
9. Entre os 12 Territórios de Desenvolvimento do Piauí, a mediana da renda vai de R$ 594,08 (Planície Litorânea) a R$ 822,32 (Tabuleiros do Alto Parnaíba); a da alfabetização, de 73,2% (Chapada do Vale do Rio Itaim) a 83,1% (Tabuleiros do Alto Parnaíba). O território Entre Rios tem 1.243.402 habitantes, 38,0% do estado.
10. Limite: cada município conta uma vez, do menor ao maior; a mediana dos municípios não é a renda nem a alfabetização da população da região. Correlação entre municípios não descreve pessoas nem indica causa. O Censo é de 2022, o PIB é de 2022 e o Bolsa Família é de setembro de 2026: são retratos, não séries.

---
Material preparado com apoio de IA generativa (Claude Code), sob definição e revisão do professor (Portaria CNPq nº 2.664/2026). Gerado por `gerar_kits_aula3.py`; nenhum valor foi estimado ou completado.
