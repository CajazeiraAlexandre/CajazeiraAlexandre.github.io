# Aula 4: o site básico, passo a passo

**Tipo:** didatico · **Projeto:** programacao-web-didatico · **Status:** rascunho (0.1) ·
**Endereço previsto:** <https://cajazeiraalexandre.github.io/ifpi-2026-2/projeto-final-aula-4/>

## Pergunta
Como uma equipe que não conseguiu fazer o projeto final sai da aula de sábado, 28/11, com uma versão básica do site
para entregar e apresentar, baixando o código do kit e adaptando ao seu tema, um passo de cada vez.

## Como é a página
17 passos em quatro partes, cada um com tempo, o que fazer, o que trocar e um "Fiz este passo":
1. **Preparar:** nome do site, nome da página de lista, item da página de detalhe e cores (quatro combinações prontas ou
   escolha livre); criar a pasta (o nome sugerido sai do nome do site) e abrir no VS Code.
2. **As quatro páginas:** baixar (ou copiar) `index.html`, `produtos.html`, `produto.html`, `contato.html`; para cada
   uma, a lista do que trocar; testar o menu; colocar 4 imagens (`foto1.jpg` a `foto4.jpg`); conferir o HTML.
3. **O CSS:** baixar o `estilo.css` (identidade e box model) e colar cinco blocos prontos (Flexbox, Grid, position,
   página de detalhe, celular), cada um com "o que muda" e "para explicar na apresentação" (item e pontos da lista).
4. **Entregar e apresentar:** zip final, Drive, formulário da equipe; tabela "se o professor perguntar… mostre no código".

Os arquivos são gerados no navegador a partir de modelos dentro da página (`<script type="text/plain" id="m-…">`):
o nome do site, o menu e as cores escolhidos no passo 1 já entram no código baixado.

## Decisões locais
- **Código do kit da Aula 3, com os moldes completos** (pedido do professor: "ter o código praticamente todo pronto"):
  as lacunas `____` do kit viram blocos prontos. Para a nota individual, cada bloco traz a fala que explica o conceito.
- **Galeria em duas colunas** (`1fr 1fr`), não três como na resposta do molde 3 do kit: com três colunas, a página de
  lista passa da largura da tela no celular (375 px) e o item "cabe no celular" (1,0) cairia. Conferido com as quatro
  páginas geradas, em 375 px e em 1100 px.
- **Imagens com nomes fixos** (`foto1.jpg` a `foto4.jpg`) no lugar de `buriti.jpg` etc., para o aluno só salvar as
  imagens com esses nomes; aviso para `.png`/`.webp`.
- **Menu e títulos preenchidos pelo passo 1**, para o menu sair igual nas quatro páginas; os nomes dos arquivos não
  mudam (`produtos.html` continua `produtos.html`).
- Sem modo apresentação (o professor pediu uma página, não slides). Baixa visão com a mesma preferência das outras
  páginas do projeto final. A página guarda no navegador só o nome do site, as cores e os passos marcados.
- `LINK_FORMULARIO` no script, vazio: enquanto estiver vazio, a página diz que o link é passado em sala.

## Uso de IA
O projeto final, o kit, o calendário, a entrega na aula de sábado e os pesos são do professor Alexandre Cajazeira Ramos,
que pediu este passo a passo para os alunos perdidos e o valida antes da aula. Dentro desse quadro, o assistente
executou (Portaria CNPq nº 2.664/2026; a responsabilidade pelo conteúdo é do professor e a IA não é autora):

| Etapa | Ferramenta | Finalidade | Revisão humana |
|---|---|---|---|
| Passos, textos e página a partir do kit da Aula 3 | Claude (Claude Code) | detalhar a Aula 4 para quem não fez o site | professor (pendente, 0.1); conferência técnica: site gerado pelos modelos aberto em 375 e 1100 px (quatro páginas, sem rolagem lateral), página do passo a passo no computador e no celular |

## Licença
Código: MIT · Textos: CC BY 4.0
