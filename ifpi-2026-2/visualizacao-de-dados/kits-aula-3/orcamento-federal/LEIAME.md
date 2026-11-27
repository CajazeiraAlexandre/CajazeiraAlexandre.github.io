# Kit D · O orçamento federal de 2000 a 2026

Atividade prática da Aula 3 (narrativa com dados) · Tópicos Especiais (IFPI) · Prof. Alexandre Cajazeira · 2026.

De cada 100 reais empenhados pela União, quanto foi para a dívida, a previdência, a saúde, a educação e a assistência, ano a ano e por governo, e quanto o Congresso decide por emendas parlamentares, com a distribuição por estado.

Arquivos em CSV (UTF-8, separados por vírgula, ponto como separador decimal, célula vazia = sem dado na fonte).

## `orcamento_anual.csv` (27 linhas)

Uma linha por ano: dívida, despesa primária, obrigatórias e emendas, 2000–2026.

| Coluna | Descrição |
|---|---|
| `ano` | Exercício (ano do orçamento). |
| `governo` | Bloco de governo do ano (rótulo descritivo; não indica causa). 2016 fica fora de qualquer governo. |
| `pct_divida` | % do total empenhado no ano que foi para a dívida (rolagem, amortização e juros). |
| `pct_primaria` | % do total empenhado que foi para despesas primárias (as políticas públicas). Soma 100 com pct_divida. |
| `despesa_primaria_reais_correntes` | Despesa primária empenhada no ano, em reais correntes (sem correção pela inflação). |
| `pct_obrigatorias` | % da despesa primária que é obrigatória por lei (RP 1). |
| `pct_discricionarias_e_emendas` | % da despesa primária que Executivo e Congresso escolhem (RP 2, 3 e 6 a 9). Soma 100 com pct_obrigatorias. |
| `emendas_reais_set2026` | Emendas parlamentares empenhadas, em reais de setembro de 2026 (IPCA). Vazio antes de 2014: o dado não as separa. |
| `pct_emendas_na_escolha` | Emendas ÷ (discricionárias + emendas), em %. Vazio antes de 2014. |
| `observacao` | Marca 2001 (classificação), 2016 (sem governo) e 2026 (ano parcial). |

## `orcamento_funcoes_anual.csv` (189 linhas)

Fatias da despesa primária: seis maiores funções e as demais, 2000–2026 (formato longo).

| Coluna | Descrição |
|---|---|
| `ano` | Exercício. |
| `governo` | Bloco de governo do ano (rótulo descritivo; não indica causa). 2016 fica fora de qualquer governo. |
| `funcao` | Previdência Social, Encargos especiais, Assistência Social, Saúde, Educação, Trabalho ou Demais funções. |
| `pct_primaria` | % da despesa primária empenhada no ano (as sete linhas de um ano somam 100). |
| `valor_reais_correntes` | Valor empenhado na função, em reais correntes. |
| `observacao` | Marca 2001, 2016 e 2026. |

## `orcamento_28_funcoes_anual.csv` (756 linhas)

Todas as 28 funções: fatia da primária e reais por habitante, 2000–2026 (formato longo).

| Coluna | Descrição |
|---|---|
| `ano` | Exercício. |
| `governo` | Bloco de governo do ano (rótulo descritivo; não indica causa). 2016 fica fora de qualquer governo. |
| `cod_funcao` | Código da função na classificação funcional (Portaria MOG nº 42/1999). |
| `funcao` | Nome da função. |
| `pct_primaria` | % da despesa primária empenhada no ano (uma casa decimal na origem). |
| `reais_por_habitante_set2026` | Empenhado na função ÷ população, em reais de setembro de 2026 (IPCA). Vazio em 2000, 2007 e 2023 (sem população na base). |
| `observacao` | Marca 2001, 2026 e os anos sem população. |

## `orcamento_medias_por_governo.csv` (8 linhas)

Média anual por governo: dívida e quatro funções.

| Coluna | Descrição |
|---|---|
| `governo` | Bloco de governo (um por mandato presidencial). |
| `ano_inicio` | Primeiro ano que entra na média. |
| `ano_fim` | Último ano que entra na média. |
| `anos` | Número de anos na média (menos de 4 = governo incompleto na base). |
| `pct_divida` | Média anual da dívida, em % do total empenhado. |
| `pct_saude` | Média anual da Saúde, em % da despesa primária. |
| `pct_educacao` | Média anual da Educação, em % da despesa primária. |
| `pct_assistencia_social` | Média anual da Assistência Social, em % da despesa primária. |
| `pct_previdencia_social` | Média anual da Previdência Social, em % da despesa primária. |
| `observacao` | Diz o limite dos governos com menos anos na base. |

## `emendas_por_tipo_anual.csv` (65 linhas)

Emendas parlamentares por tipo, 2014–2026 (formato longo).

| Coluna | Descrição |
|---|---|
| `ano` | Exercício. |
| `governo` | Bloco de governo do ano (rótulo descritivo; não indica causa). 2016 fica fora de qualquer governo. |
| `tipo` | Individual, Individual (transferência especial), Bancada, Comissão ou Relator. |
| `valor_reais_set2026` | Empenhado, em reais de setembro de 2026 (IPCA). Zero = tipo sem registro no ano. |
| `observacao` | Marca 2016 e 2026 (ano parcial). |

## `emendas_por_uf_por_habitante.csv` (28 linhas)

Emendas por habitante em cada estado, soma de 2014 a 2025, por tipo.

| Coluna | Descrição |
|---|---|
| `sigla` | Sigla da UF (BR = Brasil, na última linha). |
| `uf` | Nome do estado. |
| `individual` | Emendas individuais, em reais de setembro de 2026 por habitante. |
| `individual_transferencia_especial` | Individuais por transferência especial, em reais por habitante. |
| `bancada` | Emendas de bancada, em reais por habitante. |
| `comissao` | Emendas de comissão, em reais por habitante. |
| `relator` | Emendas de relator, em reais por habitante. |
| `total` | Soma das cinco colunas (cada uma arredondada ao real na origem; pode diferir em 1 ou 2 reais do total publicado). |

## Nota metodológica

- **Fonte:** Do autor (Alexandre Cajazeira), a partir do SIOP, Ministério do Planejamento e Orçamento (dados abertos do orçamento federal (https://www.siop.planejamento.gov.br/)), do Portal da Transparência, CGU (emendas parlamentares (https://portaldatransparencia.gov.br/emendas)) e do IBGE (IPCA (https://sidra.ibge.gov.br/tabela/1737) e população residente).
- **Data dos dados:** SIOP e Portal da Transparência na posição de 23/10/2026; 2026 só com a execução até essa data. Base preparada em 23/10/2026.
- **Recorte:** União (orçamento federal), 2000 a 2026. Fase da despesa: empenhado (o compromisso de gasto). Emendas parlamentares só de 2014 em diante.
- **Unidade:** Ano (exercício); função orçamentária; bloco de governo (um por mandato); estado, nas emendas por habitante.
- **Como foi calculado:** A dívida aparece como parte do total empenhado; todas as outras fatias são da despesa primária (sem a dívida). Função pela classificação oficial (Portaria MOG nº 42/1999); obrigatória ou discricionária pelo identificador de resultado primário (RP) do SIOP. Média por governo = média das fatias anuais do mandato. Valores em reais de setembro de 2026 corrigidos pelo IPCA (média anual). Emendas pelo Portal da Transparência, com o tipo definido pelo autor da emenda; por estado, soma de 2014 a 2025 ÷ população média da UF.
- **O que o dado não permite concluir:** Fatia mostra quanto do orçamento foi para cada área, não o resultado da política nem o efeito de um governo: crises (2008, 2015–2016, 2020), regras constitucionais e o Congresso também movem as fatias. A maior parte da dívida é rolagem (títulos vencidos trocados por novos), não gasto novo. Empenhado não é pago. Antes de 2014 as emendas existiam, mas o dado público não as distingue.

## Limites deste kit

- 2001: no SIOP, cerca de R$ 104 bilhões estão marcados como despesa financeira sem ser juros nem amortização; a primária daquele ano fica menor e as fatias saltam. O dado foi mantido como publicado: não compare 2001 sem dizer isso.
- Nunca some fatias da primária com a fatia da dívida: as bases são diferentes (primária × total).
- A tabela anual traz a despesa primária em reais correntes; em reais corrigidos há só as emendas e os valores por habitante.
- Reais por habitante: sem 2000, 2007 e 2023 (sem população na base); emendas sem UF ('nacionais') ficam fora da conta por estado.
- As médias por governo vêm com uma casa decimal na origem; a base não traz o total da dívida em reais nem os juros separados.

## Achados iniciais

Ponto de partida, não roteiro: confira, escolha, combine e procure outros.

1. De cada 100 reais empenhados pela União em 2025, 45,0 foram para a dívida (rolagem, amortização e juros) e 55,0 para as despesas primárias; em 2000, eram 64,0 e 36,0. Na média por governo, a dívida ocupou 63,7% com FHC II (só 2000–2002 na base) e ficou entre 41,5% e 44,2% de Dilma I em diante.
2. Sem a dívida, sobra a despesa primária: R$ 2,96 trilhões empenhados em 2025, em valores correntes. A Previdência Social é a maior fatia em 27 dos 27 anos: de 34,1 (2020) a 44,8 (2003) de cada 100 reais primários; em 2025, 37,3.
3. A Assistência Social foi de 2,0 de cada 100 reais primários em 2000 para 9,8 em 2025; o maior valor da série é o de 2020 (18,9), ano do auxílio emergencial da pandemia. Na média por governo: 10,4% com Bolsonaro e 10,2% com Lula III (3 de 4 anos na base).
4. De 2000 a 2025, a fatia da Saúde na despesa primária foi de 9,1 para 8,1 de cada 100 reais; a da Educação, de 4,3 para 5,8.
5. Virada: fatia não é valor. Por habitante, em reais de setembro de 2026, a Saúde foi de R$ 591 em 2002 para R$ 1.181 em 2025; a Educação, de R$ 293 para R$ 855; a Assistência Social, de R$ 151 para R$ 1.436.
6. O que a lei manda pagar (despesas obrigatórias) foi de 85,8 de cada 100 reais primários em 2000 para 92,4 em 2025; o que Executivo e Congresso escolhem (discricionárias e emendas) foi de 14,2 para 7,6.
7. As emendas parlamentares só aparecem separadas no dado a partir de 2014: foram de R$ 11,9 bilhões naquele ano para R$ 49,6 bilhões em 2025, em reais de setembro de 2026; o maior valor é o de 2020 (R$ 53,7 bilhões). Dentro do que Executivo e Congresso escolhem, as emendas eram 3,9% em 2014 e 21,0% em 2025.
8. A composição das emendas mudou: as de relator chegaram a R$ 30,4 bilhões em 2020 (56,6% das emendas do ano) e não aparecem depois de 2022; as de comissão foram de R$ 0,4 bilhões em 2022 a R$ 13,0 bilhões em 2024.
9. Contraponto: por habitante, a distribuição entre os estados é desigual. Somando 2014 a 2025, Roraima recebeu R$ 10.124 por habitante em emendas e São Paulo, R$ 513; no Brasil, R$ 1.138. 18 das 27 UFs ficam acima do valor nacional; o Piauí é o 7º, com R$ 2.080.
10. Limite: 2026 só tem a execução até 23/10/2026 e o governo em curso tem 3 de 4 anos completos na base; FHC II só tem 3 anos e 2016 não entra em nenhum governo. Em 2001, a classificação do SIOP distorce as fatias. A série mostra quando as fatias mudaram, não por quê: crises, regras constitucionais e o Congresso também as movem.

---
Material preparado com apoio de IA generativa (Claude Code), sob definição e revisão do professor (Portaria CNPq nº 2.664/2026). Gerado por `gerar_kits_aula3.py`; nenhum valor foi estimado ou completado.
