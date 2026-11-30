# Ciência e pós-graduação no Brasil, governo a governo

**Tipo:** story · **Projeto:** ciencia-e-tecnologia · **Status:** publicado · **Versão:** 1.1 (2026-10-28, modo apresentação, Q-103/L0015,
aprovado em 2026-10-29 — regerada localmente, **ainda não publicada**); a 1.0 (2026-10-16) segue em https://cajazeiraalexandre.github.io/pilotos/ciencia-e-pos-graduacao/

## Pergunta
O investimento público federal em pesquisa, ciência e tecnologia cresceu ao longo do tempo — em quais governos? Além
do orçamento, bolsas, programas de pós-graduação, matriculados e titulados cresceram ou não? (pergunta reformulada pelo
pesquisador em 2026-10-15)

## Roteiro
Proposta 6 (a partir da pergunta reformulada; as cinco primeiras foram recusadas), pelos governos — `src/propostas-roteiro.md`.
Roteiro detalhado v2 **validado** em 2026-10-15 (`src/roteiro.yaml`, prancha `roteiro.html`).

## Dados
| Dataset | Uso |
|---|---|
| `mcti.indicadores_cti` | investimento federal em C&T (2000–2023), execução do MCTI por unidade (2000–2024), bolsas CNPq e CAPES, pós-graduação, titulados por UF, PIB |
| `transparencia.despesa_por_orgao` | CAPES, despesa paga (2014–2025) |
| `transparencia.despesa_funcional_educacao` | CAPES por ação: bolsas de ensino superior (0487) e da educação básica (00O0) |
| `capes.bolsas_ies`, `capes.programas_pos` | bolsas e programas por estado (mapa) |
| `capes.dotacao_execucao` | conferência do orçamento da CAPES por ação (2021–2024) |
| `ibge.ipca_mensal`, `ibge.censo2022_municipios` | correção pelo IPCA (L0019); população do Censo 2022 (mapa) |

## Como reproduzir
```bash
PYTHONPATH=nucleo:. python fontes/mcti/baixar.py
PYTHONPATH=nucleo:. python projetos/ciencia-e-tecnologia/analise/series_ct.py
PYTHONPATH=nucleo:. python projetos/ciencia-e-tecnologia/produtos/2026-10_ciencia-e-pos-graduacao/src/prancha.py
PYTHONPATH=nucleo:. python projetos/ciencia-e-tecnologia/produtos/2026-10_ciencia-e-pos-graduacao/src/preparar_story.py
PYTHONPATH=nucleo:. python -m labdados.viz og projetos/ciencia-e-tecnologia/produtos/2026-10_ciencia-e-pos-graduacao
.venv/bin/python -m pytest tests/test_ciencia_ct.py
```

## Decisões locais
- Crédito reembolsável do FNDCT fora do total (D2); total oficial do MCTI com a estimativa da pós (pesquisador, 2026-10-15).
- Titulados do Amazonas e do Amapá trocados na base do MCTI e corrigidos, com aviso na legenda e na nota (2026-10-15).
- Mapa: classes em relação à média do Brasil no mesmo ano, escala marrom ↔ verde-azulado (vermelho e azul são cores de governo).

## Uso de IA
O desenho do produto é do pesquisador — pergunta, briefing, recortes, decisões de método e validações —, assim como os modelos e as especificações do laboratório em que o assistente trabalha (CLAUDE.md, modelos e ADRs), amadurecidos por ele com apoio dos agentes. A tabela registra o que a IA executou dentro desse quadro (Portaria CNPq nº 2.664/2026; a responsabilidade pelo conteúdo é do pesquisador e a IA não é autora).

| Etapa | Ferramenta | Finalidade | Revisão humana |
|---|---|---|---|
| Fontes | Claude (Claude Code, Anthropic) | levantamento (proposta-fontes.md) e relatório de cobertura | decisões F1–F5, D1–D5 do pesquisador, 2026-10-15 |
| Roteiro | Claude (Claude Code) | propostas 1–6, roteiro e prancha | proposta 6 e roteiro v2 validados pelo pesquisador, 2026-10-15 |
| Dados e página | Claude (Claude Code) | analise/series_ct.py (com testes), preparo do story, textos | conferência dos números pendente |
| Revisão visual (2026-10-16) | Claude (Claude Code) | nomes nas pontas das séries, série tracejada, faixas com variação, sinais nas barras, quadro com cor no sinal (lab-viz.js, componentes.yaml) | avaliação do pesquisador no celular pendente |
| Ajustes de 2026-10-16 | Claude (Claude Code) | séries em cor (sem cinza), total na área empilhada, c1-4 só CNPq (FNDCT opcional), legenda do mapa recolhida, nota do c1-4 removida | pedidos do pesquisador; avaliação no celular pendente |
| Publicação 1.0 (2026-10-16) | Claude (Claude Code) | Como ler de cada cartão, correção da folha Notas e fontes, conferência externa dos montantes (src/conferencia-externa.md), retirada do selo de teste | publicação aprovada pelo pesquisador |
| Modo apresentação (2026-10-28) | Claude (Claude Code) | hospedeiro apresentação no renderizador comum (lab-viz.js/css, Q-103, em teste): quadro 16:9, texto à esquerda (centrado na altura) e gráfico à direita, palco ampliado, setas laterais, rodapé de uma linha, teclado e tela cheia; página regerada (1.1) e proposta com capturas; revisão 2 a pedido do pesquisador no mesmo dia | pedido do pesquisador; aprovado como padrão dos stories em 2026-10-29; conferência no projetor e publicação pendentes |

## Pendências
- Modo apresentação (1.1, Q-103, aprovado 2026-10-29): conferir no navegador real (dica e detalhe no palco ampliado, roda do mouse no mapa, transições) e no projetor; publicar a 1.1 nos pilotos quando o pesquisador autorizar.
- Mapa: o roteiro promete bolsas da CAPES por instituição e cidade e programas por cidade; esta versão tem só regiões e estados.
- Revisão visual e textual do pesquisador; validação da escala do mapa.

## Licença
Código: MIT · Dados derivados: CC BY 4.0
