Com o objetivo de manter o fluxo de deploy sempre disponível, foi anotado o Trunked-based mobile para o ambiente. Neste modelo o desenvolvedor é responsável em manter a branch master sempre disponível para iniciar o fluxo de deploy por qualquer membro da equipe.

Regras e compromisso assumido com o time

Branch master é a única referência de código para o desenvolvimento
Construção de novas features utilizando flags para evitar bloqueio no deploy por causa de features em desenvolvimento
Abstração de branch/feature durante o desenvolvimento/refatoração em código que não pode ser controlada apenas via flags
Vida curta do branch, exigindo a quebra das atividades na menor atividade possível (preferêncialmente com limite de 2 dias de trabalho)
Pull-request com o menor volume de código possível, se tiver muito código considere quebrar em mais de um pull-request