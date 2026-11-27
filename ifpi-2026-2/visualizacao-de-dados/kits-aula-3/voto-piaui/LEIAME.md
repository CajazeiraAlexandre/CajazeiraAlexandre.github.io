# Kit B · O voto no Piauí em 2026, por município

Atividade prática da Aula 3 (narrativa com dados) · Tópicos Especiais (IFPI) · Prof. Alexandre Cajazeira · 2026.

Qual grupo político foi o mais votado para deputado estadual em cada município do Piauí em 2026, com que margem, o que mudou desde 2022 e quem é o prefeito eleito em 2024.

Arquivos em CSV (UTF-8, separados por vírgula, ponto como separador decimal, célula vazia = sem dado na fonte).

## `voto_pi_municipios.csv` (224 linhas)

Uma linha por município: grupo mais votado, margem e prefeito.

| Coluna | Descrição |
|---|---|
| `cod_tse` | Código do município no TSE (não é o código do IBGE). |
| `municipio` | Nome do município. |
| `territorio` | Território de Desenvolvimento do Piauí. |
| `votos_validos_2026` | Votos válidos para deputado estadual no 1º turno de 2026. |
| `grupo_mais_votado_2026` | Grupo com mais votos válidos para deputado estadual em 2026. |
| `pct_mais_votado_2026` | % dos válidos do município que o grupo mais votado teve. |
| `votos_mais_votado_2026` | Votos do grupo mais votado (o absoluto do percentual). |
| `margem_pp_2026` | Distância para o segundo grupo, em pontos percentuais. |
| `grupo_mais_votado_2022` | Grupo mais votado para deputado estadual em 2022. |
| `mudou_2022_2026` | 'sim' se o grupo mais votado mudou entre 2022 e 2026. |
| `prefeito_2024_grupo` | Grupo do prefeito eleito em 2024 (pelo partido do eleito). |
| `prefeito_2024_partido` | Partido do prefeito eleito em 2024. |
| `prefeito_mesmo_grupo` | 'sim' se o grupo do prefeito (2024) é o mais votado de 2026. |

## `voto_pi_municipios_grupos.csv` (2.240 linhas)

Formato longo: município × eleição × grupo.

| Coluna | Descrição |
|---|---|
| `cod_tse` | Código do município no TSE. |
| `municipio` | Nome do município. |
| `territorio` | Território de Desenvolvimento. |
| `ano` | Eleição: 2022 ou 2026 (deputado estadual, 1º turno). |
| `grupo` | PT/PV/PCdoB, PSD, MDB, União Progressista ou Outros. |
| `pct_validos` | % dos votos válidos do município. Vazio = grupo sem candidatos (não é zero). |
| `votos` | Votos do grupo. Só em 2026 (a base não traz o total de válidos de 2022). |
| `observacao` | Explica as células vazias. |

## `voto_pi_territorios.csv` (12 linhas)

Uma linha por Território de Desenvolvimento (12).

| Coluna | Descrição |
|---|---|
| `territorio` | Território de Desenvolvimento. |
| `municipios` | Número de municípios do território. |
| `votos_validos_2026` | Votos válidos para deputado estadual em 2026. |
| `grupo_mais_votado_2026` | Grupo com mais votos válidos no território em 2026. |
| `pct_mais_votado_2026` | % dos válidos do território que esse grupo teve. |
| `margem_pp_2026` | Distância para o segundo, em pontos percentuais. |
| `grupo_mais_votado_2022` | Grupo mais votado no território em 2022. |
| `municipios_em_que_o_grupo_lidera` | Em quantos municípios do território o grupo mais votado do território também lidera. |
| `pct_pt_pv_pcdob` | % dos válidos de PT/PV/PCdoB em 2026. |
| `pct_psd` | % dos válidos do PSD em 2026. |
| `pct_mdb` | % dos válidos do MDB em 2026. |
| `pct_uniao_progressista` | % dos válidos da União Progressista em 2026. |
| `pct_outros` | % dos válidos dos demais partidos em 2026. |

## `voto_pi_fluxo_2022_2026.csv` (13 linhas)

De quem para quem: municípios por grupo mais votado em 2022 e em 2026.

| Coluna | Descrição |
|---|---|
| `grupo_2022` | Grupo mais votado no município em 2022. |
| `grupo_2026` | Grupo mais votado no município em 2026. |
| `municipios` | Número de municípios com esse par. |
| `situacao` | 'manteve' ou 'trocou'. |

## `voto_pi_estado.csv` (15 linhas)

Total do Piauí por eleição, cargo e grupo.

| Coluna | Descrição |
|---|---|
| `ano` | Eleição. |
| `cargo` | Deputado estadual ou federal. |
| `grupo` | Grupo político. |
| `pct_validos` | % dos votos válidos do estado. Vazio = sem candidatos. |
| `eleitos` | Cadeiras conquistadas (só 2026). |
| `observacao` | Explica as células vazias. |

## Nota metodológica

- **Fonte:** Do autor (Alexandre Cajazeira), a partir do TSE (Portal de Dados Abertos (https://dadosabertos.tse.jus.br) e resultados oficiais de 2026).
- **Data dos dados:** Totalização do 1º turno de 2026 publicada pelo TSE em 05/10/2026; base preparada em 06/10/2026.
- **Recorte:** Os 224 municípios do Piauí; votos válidos do 1º turno para deputado estadual (2022 e 2026), deputado federal (2026, só no total do estado) e prefeitos eleitos em 2024.
- **Unidade:** Município (e Território de Desenvolvimento). Grupos: PT/PV/PCdoB (federação), PSD, MDB, União Progressista (PP + União Brasil) e Outros.
- **Como foi calculado:** Grupo mais votado = o que tem mais votos válidos no município; margem = distância para o segundo, em pontos percentuais. Cada candidatura entra no grupo do seu partido; prefeito, pelo partido do eleito. Os votos de cada grupo em 2026 foram reconstituídos de percentual × válidos (resultado inteiro, conferido).
- **O que o dado não permite concluir:** Não acompanha eleitores: a troca de grupo mais votado não diz quem mudou de voto. Prefeito (2024) e deputado (2026) são eleições diferentes; coincidência não é transferência. Os números de 2026 podem mudar por decisão judicial.

## Limites deste kit

- Sem votos absolutos de 2022 por grupo: só percentuais.
- O código é o do TSE; para mapas no Flourish, use o nome do município.
- Territórios de Desenvolvimento vêm de fonte secundária (ver a metodologia do trabalho de origem).
- Percentuais gravados com duas casas decimais.

## Achados iniciais

Ponto de partida, não roteiro: confira, escolha, combine e procure outros.

1. Para deputado estadual em 2026, PT/PV/PCdoB é o grupo mais votado em 126 dos 224 municípios do Piauí (56,3%); MDB em 56, PSD em 35, União Progressista em 7.
2. No estado, PT/PV/PCdoB teve 44,5% dos votos válidos para deputado estadual (937.487 de 2.104.590 votos) e 14 das 30 cadeiras da Assembleia.
3. Área não é voto: só Teresina tem 459.666 votos válidos, 21,8% do total do estado. Os 126 municípios em que PT/PV/PCdoB é o mais votado somam 1.478.530 votos válidos, 70,3% do estado.
4. De 2022 para 2026, 97 dos 224 municípios trocaram de grupo mais votado para deputado estadual; a maior troca foi de MDB para PSD, em 29 municípios.
5. O PSD não teve candidatos a deputado estadual no Piauí em 2022; em 2026 é o mais votado em 35 municípios e tem 15,9% dos válidos do estado.
6. Nas prefeituras eleitas em 2024, a ordem é outra: PSD 65, MDB 57, PT/PV/PCdoB 50, União Progressista 35, Outros 17.
7. Em 102 dos 224 municípios (45,5%), o prefeito eleito em 2024 é do mesmo grupo mais votado para deputado estadual em 2026; nos outros 122, são grupos diferentes.
8. Contraponto: mais votado não é maioria. Em 76 dos 224 municípios o grupo mais votado teve menos de 50% dos válidos, e em 16 a margem para o segundo foi menor que 5 pontos percentuais (mediana das margens: 26,5 p.p.; a menor, em Gilbués: 0,18 p.p.).
9. Por Território de Desenvolvimento, PT/PV/PCdoB é o mais votado em 10 e MDB é o mais votado em 2 dos 12 territórios.
10. Limite: a comparação entre 2022 e 2026 mostra quem liderava cada município, não para onde foram os eleitores; e prefeito de 2024 ao lado do voto de 2026 é coincidência de grupos, não transferência de votos.

---
Material preparado com apoio de IA generativa (Claude Code), sob definição e revisão do professor (Portaria CNPq nº 2.664/2026). Gerado por `gerar_kits_aula3.py`; nenhum valor foi estimado ou completado.
