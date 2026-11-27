# Kit C · A rede federal de ensino no território

Atividade prática da Aula 3 (narrativa com dados) · Tópicos Especiais (IFPI) · Prof. Alexandre Cajazeira · 2026.

Onde estão os institutos e as universidades federais, quantas matrículas têm e que parte da população vive numa região com unidade federal, de 2002 a 2024, com detalhe para o Piauí.

Arquivos em CSV (UTF-8, separados por vírgula, ponto como separador decimal, célula vazia = sem dado na fonte).

## `rede_federal_territorios_anual.csv` (759 linhas)

Brasil, regiões e estados, ano a ano (2002–2024).

| Coluna | Descrição |
|---|---|
| `territorio` | Brasil, região ou estado. |
| `nivel` | brasil, regiao ou uf. |
| `sigla` | Sigla da UF (vazio para Brasil e regiões). |
| `ano` | Ano de referência dos Censos do INEP. |
| `governo` | Presidente em exercício na data de referência do Censo Escolar (rótulo descritivo; não indica quem criou a unidade). |
| `unidades_rede_profissional` | Unidades da rede profissional (institutos federais, CEFETs, colégios técnicos federais). |
| `municipios_rede_profissional` | Municípios com unidade da rede profissional. |
| `municipios_universidade` | Municípios com curso presencial de graduação de universidade federal. |
| `matriculas_rede_profissional` | Matrículas da rede profissional. Vazio antes de 2007 (a fonte não traz). |
| `matriculas_universidade` | Matrículas presenciais de graduação das universidades federais. |
| `matriculas_total` | Soma das duas redes. Só desde 2009, quando as duas são comparáveis por município. |
| `matriculas_fora_capitais` | Matrículas fora das regiões imediatas das capitais (desde 2009). |
| `pct_matriculas_fora_capitais` | % das matrículas totais que estão fora das regiões das capitais. |
| `regioes_imediatas_com_unidade` | Regiões Geográficas Imediatas (IBGE) com alguma unidade federal. |
| `regioes_imediatas_total` | Total de regiões imediatas do território. |
| `populacao_alcancada` | População (Censo 2022) das regiões imediatas com unidade federal. |
| `populacao_total` | População do território no Censo 2022 (a mesma em todos os anos). |
| `pct_populacao_alcancada` | populacao_alcancada ÷ populacao_total × 100 (uma casa). |
| `observacao` | Marca os anos anteriores às quebras de série. |

## `rede_federal_municipios_2024.csv` (865 linhas)

Retrato de 2024: municípios com unidade federal, por rede.

| Coluna | Descrição |
|---|---|
| `cod_ibge` | Código do município no IBGE (7 dígitos). |
| `municipio` | Nome do município. |
| `uf` | Sigla do estado. |
| `regiao` | Grande região. |
| `longitude` | Longitude da sede municipal. |
| `latitude` | Latitude da sede municipal. |
| `rede` | 'profissional' (institutos federais e afins) ou 'universidade'. |
| `desde` | Primeiro ano em que a fonte registra a rede no município (2000 a 2002 = já existia no início da série). |
| `matriculas_2024` | Matrículas em 2024. |
| `unidades_2024` | Unidades em 2024 (só rede profissional). |
| `cursos_2024` | Cursos presenciais de graduação em 2024 (só universidades). |
| `instituicoes` | Nomes das instituições ou campi, separados por ' | ' (até 12). |

## `rede_federal_piaui_municipios_anual.csv` (403 linhas)

Piauí: matrículas por município, rede e ano (formato longo).

| Coluna | Descrição |
|---|---|
| `cod_ibge` | Código do município no IBGE. |
| `municipio` | Nome do município. |
| `rede` | 'profissional' ou 'universidade'. |
| `ano` | Ano em que a fonte registra a unidade (anos sem registro não aparecem). |
| `matriculas` | Matrículas no ano. Vazio = em funcionamento, sem matrícula na fonte. |
| `instituicoes` | Instituições ou campi do município nessa rede. |
| `observacao` | Explica as células vazias. |

## Nota metodológica

- **Fonte:** Do autor (Alexandre Cajazeira), a partir do INEP (Censo Escolar e Censo da Educação Superior, microdados (https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados) e Sinopses) e do IBGE (Censo 2022 e Regiões Geográficas Imediatas (https://www.ibge.gov.br/)).
- **Data dos dados:** Censos do INEP de 2002 a 2024; base preparada em 15/10/2026.
- **Recorte:** Brasil, regiões, estados e municípios com unidade federal de ensino; 2002 a 2024. Duas redes: profissional (institutos federais e afins) e universidades federais (cursos presenciais de graduação).
- **Unidade:** Território × ano; município × rede. A oferta é medida por matrículas, não por vagas.
- **Como foi calculado:** Contagens e somas dos Censos, como publicados. Uma região imediata conta como alcançada a partir do primeiro ano com alguma unidade federal; a população é a do Censo 2022 em todos os anos, para o número crescer só com a expansão. 'Fora das capitais' = fora das regiões imediatas das capitais.
- **O que o dado não permite concluir:** Matrícula não mede vagas, ingresso, conclusão nem qualidade. O ano em que a unidade aparece é quando passou a funcionar na fonte, não quando (nem por quem) foi criada. Valores antes e depois das quebras de série (2006/2007 e 2008/2009) não são diretamente comparáveis.

## Limites deste kit

- Matrículas da rede profissional só desde 2007; total das duas redes só desde 2009.
- Uma unidade aparece só nos anos em que a fonte a registra; anos sem registro não foram preenchidos.
- Valores atípicos da fonte foram mantidos (ex.: salto de um ano num campus): investigue antes de usar.
- Série municipal ano a ano só para o Piauí; para o país, o retrato municipal é o de 2024.

## Achados iniciais

Ponto de partida, não roteiro: confira, escolha, combine e procure outros.

1. A rede profissional (institutos federais e escolas técnicas federais) passou de 139 unidades em 118 municípios em 2002 para 661 unidades em 576 municípios em 2024.
2. A expansão veio em ondas: os anos com mais municípios novos na rede profissional foram 2011 (98) e 2015 (89); em 2024, foi 1.
3. As matrículas da rede profissional foram de 114.581 em 2007 a 335.557 em 2024 (+192,9%).
4. Virada: o pico de matrículas da rede profissional foi em 2018 (365.261); em 2024 há 7 unidades a mais e 29.704 matrículas a menos (−8,1%).
5. Nas universidades federais, as matrículas presenciais foram de 698.114 em 2009 a 1.010.914 em 2024 (+44,8%); o maior valor é o de 2021 (1.072.325) e, em 2020, houve queda de 79.930 matrículas ante 2019.
6. Fora das regiões das capitais estavam 35,3% das matrículas federais em 2009 (302.429) e 47,1% em 2024 (634.453).
7. Em 2024, 419 das 510 regiões imediatas do país têm unidade federal; nelas vivem 190,4 milhões de pessoas (93,7% da população). Em 2002, eram 208 regiões e 134,7 milhões (66,3%).
8. Contraponto: 91 regiões imediatas seguem sem unidade federal, com 12,7 milhões de moradores.
9. No Piauí, a rede profissional foi de 4 unidades em 2 municípios (2002) para 23 em 19 (2024), e as matrículas, de 4.020 (2007) para 13.319; somando as universidades, são 35.243 matrículas federais em 2024, das quais 17.878 em Teresina. O estado é o 15º em matrículas federais entre as 27 UFs.
10. Limite: matrícula não é vaga, nem ingressante, nem concluinte, e também cresce com a duração dos cursos e a permanência; a série tem duas quebras (2006/2007 na rede profissional e 2008/2009 nas universidades) e a população alcançada usa sempre o Censo 2022.

---
Material preparado com apoio de IA generativa (Claude Code), sob definição e revisão do professor (Portaria CNPq nº 2.664/2026). Gerado por `gerar_kits_aula3.py`; nenhum valor foi estimado ou completado.
