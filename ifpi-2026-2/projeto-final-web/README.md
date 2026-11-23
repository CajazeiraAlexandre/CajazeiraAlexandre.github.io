# Projeto final: um site com várias páginas

**Tipo:** didatico · **Projeto:** programacao-web-didatico · **Status:** rascunho (piloto 1.0) ·
**Endereço:** <https://cajazeiraalexandre.github.io/ifpi-2026-2/projeto-final-web/>

## Pergunta
O que é o projeto final do 4º bimestre de Desenvolvimento Web Front-End (1º ano integrado, IFPI/SRN), como as aulas
restantes se dividem em etapas, como salvar o trabalho, como a nota é composta e como enviar.

## Conteúdo
Página única para apresentar em sala (botão **Modo apresentação**, tecla P ou `#apresentacao` no endereço: slides 16:9
clonados da própria página) e para consulta dos alunos: o que é, calendário do bimestre (09/11 a 18/12), plano da
primeira aula com modelo da ficha do tema, rotina de salvar no Google Drive (zip numerado a cada aula, pasta
compartilhada com o professor), avaliação (site 7,0 em três blocos; apresentação 3,0 por critérios), o que não pode,
entrega e roteiro da apresentação, prévia do formulário de envio e dúvidas. Sem dados (ADR PW0001).

## Decisões
Registradas na seção 6 de `docs/2026-11-05_projeto-final-proposta.md` do projeto: calendário do professor; recuperação
por prova; lista em quatro blocos sem "Base/Completo"; apresentação com 30% da nota e critérios subjetivos; página sem
nada para preencher; formulário de envio na ordem do roteiro; salvamento no Google Drive; pasta compartilhada com o
professor desde a primeira aula; modo apresentação.

**Decisões locais (professor, 2026-11-08):**
- Em tela larga (mais de 900 px e mais larga que alta), sem trecho no endereço, a página **abre como slides**; celular,
  baixa visão ou endereço com trecho (`#pagina`, `#calendario`, `#acesso=…`) abrem a página. "Ver como página" (ou Esc)
  sai dos slides e grava `#pagina`, para a próxima abertura ser a página. O botão "Modo apresentação" fica numa barra
  própria no alto, fora do menu de conteúdos.
- **Baixa visão**, com o mesmo desenho do caderno de HTML e CSS: texto de 125% a 200%, contraste alto, fundo escuro
  opcional, uma coluna, foco visível, links sublinhados; guardada no navegador e no endereço
  (`#acesso=baixa-visao&escala=150&tema=escuro`), que o professor pode enviar pronto. Nos slides, a baixa visão mantém o texto ampliado e o contraste alto; o slide
  rola em vez de encolher (aviso "role para ver mais"; Espaço e PageDown descem até o fim antes de passar).

**Decisões do professor em 2026-11-13 (versão 0.8):**
- **Sem `diario.txt`:** os alunos não mantêm um registro de avanços (só dois ou três conseguiriam). Saiu da pasta do
  site, da rotina de salvar e da árvore da entrega; as respostas do formulário são escritas na hora de enviar, com o
  site aberto.
- **Semana do MUV (16 a 20/11) sem aula a distância:** o professor só publica orientações, principalmente no horário da
  aula de segunda, e reforça o estudo dos materiais. As apresentações passam a ser as Aulas 3 (23/11) e 4 (30/11).
- **Sorteio da ordem das apresentações em 14/11**, com toda a turma, inclusive quem faltar.
- **Entrega de todos até 23/11 (versão 0.9):** zip final no Drive e formulário de envio, também para quem apresenta
  em 30/11; antes, cada um entregava até o dia da própria apresentação.
- **Equipes de até 3, com nota individual (professor, 2026-11-14; projeto final 1.0, Aula 2 0.5):** "os alunos estão
  com muita dificuldade". As equipes se formam no início da Aula 2 (14/11), escolhem um dos temas de 09/11 e seguem com
  o site de quem tem esse tema. O mínimo continua de quatro páginas, com divisão livre do trabalho. A aula de 23/11 passa
  a ser de finalização com o apoio do professor, com o sorteio da ordem das equipes no fim; todas as equipes apresentam
  em 30/11. Entrega até domingo, 29/11: zip final da equipe e formulário de envio de cada integrante (com os nomes dos
  colegas). A avaliação é individual: o professor faz perguntas específicas a cada integrante. Substitui o sorteio de
  14/11 (metade da turma em cada data) e a entrega de todos até 23/11. Propostos pelo assistente, a confirmar: até 5 min
  por equipe, com cada integrante falando ao menos uma parte do roteiro; Marco 3 enviado por cada integrante; na Aula 2,
  a equipe trabalha num computador só, trocando quem digita; quem faltar em 30/11 responde às perguntas na 2ª chamada.
- A Aula 2 tem página própria (`2026-11_aula-2-estrutura-html`), ligada no calendário.
- **QR code no fim da página** e no último slide, com o endereço público, para os alunos abrirem no celular. É gerado com
  `segno` (SVG embutido, preto no branco em qualquer tema). A leitura foi conferida com zxing-cpp.

**Decisão local:** a página é escrita à mão, sem montagem por script nem YAML (diferente do caderno), porque é um
documento de uma aula e de um bimestre. O link do formulário de envio entra na variável `LINK_FORMULARIO` do script.
- **Sábado letivo e entrega na aula (professor, 2026-11-22, versão 1.1):** sábado, 28/11, vira a Aula 4 (2 h) de
  últimos ajustes, ensaio e entrega no fim da aula: zip final no Drive e formulário de cada integrante preenchido ali
  mesmo. Quem faltar no sábado entrega até domingo, 29/11. Motivo: a entrega em casa dependia de os alunos se
  organizarem sozinhos. As apresentações de 30/11 passam a ser a Aula 5. A Aula 3 (23/11) usa o kit da equipe
  (`2026-11_aula-3-kit-da-equipe`), e "O que não pode (e o que pode)" diz que o kit é ponto de partida permitido.

## Uso de IA
A proposta do trabalho final, o calendário, os critérios, os pesos, as regras e todas as decisões são do professor
Alexandre Cajazeira Ramos, que pediu e revisou cada versão; o formato segue os modelos e as regras do laboratório e do
projeto (ADR PW0001). Dentro desse quadro, o assistente executou (Portaria CNPq nº 2.664/2026; a responsabilidade pelo
conteúdo é do professor e a IA não é autora):

| Etapa | Ferramenta | Finalidade | Revisão humana |
|---|---|---|---|
| Redação a partir da proposta de 2026-11-05 e do calendário | Claude (Claude Code) | organizar o texto para os alunos e distribuir as etapas pelas aulas | professor, versões 0.1 a 0.7 (2026-11-08) |
| Página HTML e modo apresentação | Claude (Claude Code) | montar a página autocontida e os slides | professor; conferência técnica automática (marcação, script, largura no celular, slides) |

## Licença
Código: MIT · Textos: CC BY 4.0
