Nova funcionalidade? Correção de código? Refatoração? Novo branch.

Como estamos trabalhando em uma equipe de quatro pessoas, é importante evitar os conflitos de mudanças no repositório. Sempre que você for mudar algo, crie um branch localmente, faça o que tem que fazer e então envie para a origin (repositório do Github).

Faço um novo branch a partir do main? Na maioria das vezes sempre vai ser a partir do main, já que esse é branch mais estável do repo.

Depois de ter feito o meu branch e enviado, como faço para esse ser incluso no branch main? Crie uma pull request (PR).

## As pull requests

PR nada mais é do que uma solitação de mesclagem de código entre dois branches. Se você quer colocar no branch main uma nova funcionalidade, você cria uma PR de um branch que será mesclado com o main.

## Revisando a PR

Quando você cria uma PR, você pode delegar a responsabilidade de revisão do código para algum outro colaborador (reviewer). Isso é altamente recomendado para evitar que um código com erros seja mesclado no branch main.

## Descrevendo a PR

Descreva bem o que você fez, ou deixou de fazer, como chegou no resultado etc. Todas as informações podem analisadas pelo reviewer da PR, além de possibilitar um histórico para o futuro.
