# Kit A · Desmatamento por bioma

Atividade prática da Aula 3 (narrativa com dados) · Tópicos Especiais (IFPI) · Prof. Alexandre Cajazeira · 2026.

Quanto se desmatou por ano na Amazônia e no Cerrado desde 2000, segundo duas medições (PRODES, do INPE, e MapBiomas), com totais por bioma, região e estado.

Arquivos em CSV (UTF-8, separados por vírgula, ponto como separador decimal, célula vazia = sem dado na fonte).

## `prodes_amazonia_legal_anual.csv` (27 linhas)

PRODES: taxa anual de desmatamento na Amazônia Legal, 2000–2026.

| Coluna | Descrição |
|---|---|
| `ano` | Ano PRODES (de agosto do ano anterior a julho do ano indicado). |
| `km2` | Taxa anual de desmatamento, em km². |
| `governo` | Presidente da maior parte do período (rótulo descritivo; não indica causa). |
| `observacao` | Vazio = dado consolidado; 'estimativa do INPE' = valor ainda não consolidado (2026). |

## `prodes_cerrado_periodos.csv` (20 linhas)

PRODES Cerrado: desmatamento por período, 2001–2026.

| Coluna | Descrição |
|---|---|
| `periodo` | Período medido: biênio até 2012 (ex.: 2001–2002) e ano a ano desde 2013. |
| `ano_inicio` | Primeiro ano PRODES do período. |
| `ano_fim` | Último ano PRODES do período. |
| `anos_no_periodo` | Quantos anos o valor cobre (2 nos biênios, 1 depois). |
| `km2` | Desmatamento no período, em km². Nos biênios é o total dos dois anos, sem dividir. |
| `governo` | Presidente da maior parte do período (rótulo descritivo). |
| `observacao` | Marca os biênios e a estimativa de 2026. |

## `cerrado_prodes_mapbiomas_anual.csv` (26 linhas)

Cerrado em duas medições: PRODES e MapBiomas, 2013–2025.

| Coluna | Descrição |
|---|---|
| `ano` | Ano (PRODES: agosto a julho; MapBiomas: ano civil). |
| `fonte` | PRODES ou MapBiomas. |
| `km2` | Área desmatada no ano, em km². |
| `observacao` | O que cada medição conta e em que calendário. |

## `desmatamento_por_periodo_de_governo.csv` (378 linhas)

Total e média anual por período de governo: Brasil, biomas, regiões e estados.

| Coluna | Descrição |
|---|---|
| `medicao` | MapBiomas, PRODES Amazônia Legal ou PRODES Cerrado (nunca somar medições diferentes). |
| `tipo_recorte` | pais, bioma, regiao, uf ou amazonia_legal. |
| `recorte` | Nome do território (ex.: Cerrado, Nordeste, Piauí). |
| `governo` | Período de governo, como na fonte (ex.: 'Bolsonaro 2019–22'). O primeiro é só o ponto de partida. |
| `ano_inicio` | Primeiro ano somado. |
| `ano_fim` | Último ano somado. |
| `anos` | Número de anos somados. |
| `total_km2` | Soma do período, em km². |
| `media_km2_ano` | Total dividido pelo número de anos, em km² por ano (arredondado ao inteiro na origem). |
| `observacao` | Marca período com 2026 estimado e mandato em curso (menos de 4 anos na base). |

## Nota metodológica

- **Fonte:** Do autor (Alexandre Cajazeira), a partir de INPE, PRODES (TerraBrasilis (https://terrabrasilis.dpi.inpe.br/)) e MapBiomas, Coleção 11 (brasil.mapbiomas.org (https://brasil.mapbiomas.org/)).
- **Data dos dados:** PRODES: edição de 16/10/2026. MapBiomas: Coleção 11, com dados até 2025. Base preparada em 19/10/2026.
- **Recorte:** Brasil, 2000 a 2026 no PRODES (Amazônia Legal e Cerrado) e 2000 a 2025 no MapBiomas (seis biomas, regiões e estados).
- **Unidade:** km² desmatados por ano (ou por biênio, no Cerrado até 2012).
- **Como foi calculado:** As séries anuais são as publicadas pelas fontes. Na tabela por período, cada ano conta para o presidente que governou a maior parte dele; total = soma dos anos; média = total dividido pelo número de anos. No MapBiomas, desmatamento = perda de vegetação primária e secundária.
- **O que o dado não permite concluir:** Não diz por que o desmatamento subiu ou caiu: preços agrícolas, câmbio, clima e fiscalização mudam junto com os governos. PRODES e MapBiomas não são comparáveis em nível (definições e calendários diferentes). 2026 é estimativa e o mandato atual está incompleto na base.

## Limites deste kit

- Não há série anual por bioma no MapBiomas neste kit, só o Cerrado (2013–2025); os demais recortes vêm agregados por período.
- No Cerrado, os biênios (até 2012) não podem ser comparados diretamente com os anos seguintes.
- A média por período vem arredondada ao inteiro na origem.

## Achados iniciais

Ponto de partida, não roteiro: confira, escolha, combine e procure outros.

1. Na Amazônia Legal, a maior taxa anual do PRODES desde 2000 foi a de 2004: 27.772 km².
2. De 2004 a 2012, a taxa da Amazônia caiu de 27.772 para 4.571 km² (−83,5%); 2012 tem o menor valor já medido da série.
3. Depois de 2012, a taxa da Amazônia voltou a subir e chegou a 13.038 km² em 2021 (2,9 vezes o valor de 2012).
4. Em 2025, o PRODES mediu 5.731 km² na Amazônia (−56,0% ante 2021); para 2026, a estimativa do INPE é de 3.335 km², ainda não consolidada.
5. No Cerrado, a série anual do PRODES (desde 2013) tem o maior valor em 2013 (13.482 km²) e o menor já medido em 2019 (6.319 km²); a estimativa para 2026 é de 5.517 km².
6. Desde 2013, o PRODES registra mais desmatamento no Cerrado do que na Amazônia Legal em 8 de 14 anos (2026 é estimativa nas duas séries); em 2025, foram 7.235 km² no Cerrado e 5.731 km² na Amazônia.
7. Contraponto: no Cerrado em 2025, o PRODES mede 7.235 km² e o MapBiomas, 18.063 km² (2,5 vezes); de 2024 para 2025, uma medição cai (−11,5%) e a outra sobe (+55,9%).
8. No MapBiomas, de 2023 a 2025, o bioma Cerrado soma 47.569 km² de perda de vegetação nativa (41,5% dos 114.711 km² do país); em seguida vem o bioma Amazônia, com 31.607 km².
9. No MapBiomas, de 2023 a 2025, o estado com o maior total é Maranhão (13.362 km²); o Piauí é o 6º, com 8.335 km² (média de 2.778 km² por ano).
10. Limite: 2026 é estimativa no PRODES, o MapBiomas vai só até 2025 e, no Cerrado, o PRODES mediu a cada dois anos até 2012; as duas medições têm definições e calendários diferentes e não devem ser somadas nem emendadas numa só série.

---
Material preparado com apoio de IA generativa (Claude Code), sob definição e revisão do professor (Portaria CNPq nº 2.664/2026). Gerado por `gerar_kits_aula3.py`; nenhum valor foi estimado ou completado.
