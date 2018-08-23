# Protocolo - Modificando os códigos
Nesta seção você encontra um passo a passo de comandos do *git* para alterar os arquivos do projeto. Se esta é sua primeira contribuição, leia [isto](https://github.com/rafatili/projetoic/wiki/Primeira-contribui%C3%A7%C3%A3o).

Abra um terminal de comandos *git*, e navegue até o diretório local do projeto.

## Preparação para realizar as alterações no código
1. Certifique-se que o _git_ está no branch **master**.   

    `git checkout master`

1. Atualize seu diretório local com a última versão do projeto no _GitHub_.

    `git pull`

1. Crie uma nova ramificação (_branch_) do projeto, de nome _novaramif_. Procure nomear a ramificação de acordo com as modificações que pretende realizar no código. Isso ajuda na organização das mudanças. 

    `git branch novaramif`

1. Vá à ramificação criada

    `git checkout novaramif`

### Atenção! Certifique-se que o git está na ramificação criada, *novaramif*, antes de modificar os arquivos. Isso evitará possíveis erros no git.

Faça as modificações no projeto normalmente.

## Publicando as alterações realizadas
1. Adicione todas as mudanças

    `git add -A`

    `git commit -m "mensagem descrevendo as mudanças realizadas"`

1. Atualize a versão do tronco *master*

    `git checkout master`

    `git pull`

1. Incorpore a última versão do *master* na sua ramificação.

`git checkout novaramif`

`git merge master`

1. Se houver conflitos, a incorporação irá falhar e o *git* irá indicar as linhas conflituosas. Neste caso, resolver os conflitos e repetir os passos 1, 2 e 3. Se não, continuar para próximo passo. 

1. Envie as modificações para o repositório remoto. A nova ramificação com as modificações será criada na página do projeto no GitHub e estará disponível para download e testes pelos outros membros da equipe.

`git push origin novaramif`

O master ainda não estará modificado. Isso acontecerá após as modificações serem aprovadas pelo grupo através de um *pull request*.

## Criando um pull request
 
1. Na página do projeto no site do GitHub, selecione a ramificação *novaramif* e clique em criar um *pull request* (ícone verde verde com flechas brancas).

1. Preencher o *pull request* descrevendo as mudanças feitas.

1. Uma vez que há certeza de incorporar as mudanças ao *master*, basta clicar em *merge pull request*.

## Outros links
* [Basic *git* commands](https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html)

* [Vídeo 1](https://youtu.be/0fKg7e37bQE)

* [Vídeo 2](https://youtu.be/oFYyTZwMyAg)