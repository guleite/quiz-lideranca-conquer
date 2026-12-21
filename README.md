# Diagnóstico de Liderança · Conquer Brasília Sudoeste

Quiz do Programa de Aceleração de Carreira da Conquer Brasília Sudoeste: 11 perguntas intercaladas com cases (Flávio Augusto, Lídia Abdalla e todos os mentores), resultado na hora e conversa com o Alberto pelo WhatsApp.

Links:
- Versão principal (quem está virando líder): https://guleite.github.io/quiz-lideranca-conquer/
- Versão /lideres/ (empresários, diretores e gerentes, baseada em https://cursodeliderançadf.com.br/lideres/): https://guleite.github.io/quiz-lideranca-conquer/lideres/
  - Mesmo design e mesma lógica; muda a argumentação, as perguntas e as posições e desafios (os mesmos valores da LP /lideres/).
  - O lead vai para a mesma planilha, com a coluna Quiz = "Líderes".

- Uma coluna centralizada em qualquer aparelho: no computador, a visualização é igual à do celular.
  - Fonte mínima de 18 px em todo o quiz.
- O funil é perguntas e cases, depois nome e WhatsApp, o resultado e por fim o WhatsApp do Alberto.
  - O WhatsApp abre com a mensagem pronta e o diagnóstico.
- Vídeos: o case do Flávio usa um Reel do @conquer.sudoeste (embed do Instagram, a pessoa toca no play) e o da Lídia usa o YouTube, sem som.
  - Para trocar, edite o bloco `VIDEOS` nos dois `index.html`. Se o Reel for apagado do Instagram, o vídeo sai do quiz.
- Os leads dos dois quizzes vão para a planilha **Conquer | Quizes** (conta Operação Concept), na aba Leads, uma linha por pessoa (`webhookUrl` no bloco `CONFIG`; detalhes em `../integracao-sheets/README.md`).
  - O status passa de "1 · Deixou o contato" para "2 · Abriu o WhatsApp" quando a pessoa clica no WhatsApp.
  - A regra de lead qualificado é a mesma da LP.
- Para testar sem gravar na planilha e sem disparar eventos, abra com `?teste=1`. Para gravar na planilha sem disparar eventos, `?teste=planilha`. Para ver um resultado de exemplo, abra com `#exemplo`.

Arquivos:
- `index.html`: a página inteira (textos, perguntas e configuração no bloco `CONFIG` do script).
- `lideres/index.html`: a versão para líderes. Usa as fotos de `img/`. Uma mudança de design feita no `index.html` principal precisa ser repetida nela.
- `img/`: fotos dos mentores e logo, tiradas da LP.
- `og.jpg`: imagem que aparece quando o link é compartilhado.
