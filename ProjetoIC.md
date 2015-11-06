#Bemvindo ao wiki do projeto

Este projeto visa criar um simulador de implante coclear para *Matlab*.

Para participar do projeto, siga os passos abaixo. É preciso ter instalado o programa [git](https://git-scm.com/downloads).

##Primeira contribuição
A primeira coisa a fazer para começar a contribuir neste projeto é *clonar* o repositório do projeto. Para fazer isso, num terminal de comandos, navegue até a pasta onde quer que o projeto seja alocado. Em seguida digite o comando:

    git clone https://github.com/rafatili/projetoic.git

Uma nova pasta será criada com o nome do projeto, contendo a última versão estável do código (master branch).

##Protocolo - Modificando os códigos
Nesta seção você encontra um passo a passo de comandos do *git* para alterar os arquivos do projeto. Abra um terminal de comandos *git*, e navegue até o diretório local do projeto.

###Preparação para realizar as alterações no código
1. Certifique-se que o _git_ está no branch **master**.   

    `git checkout master`

1. Atualize seu diretório local com a última versão do projeto no _GitHub_.

    `git pull`

1. Crie uma nova ramificação (_branch_) do projeto, de nome _novaramif_. Procure nomear a ramificação de acordo com as modificações que pretende realizar no código. Isso ajuda na organização das mudanças. 

    `git branch novaramif`

1. Vá à ramificação criada

    `git checkout novaramif`

Faça as modificações no projeto normalmente.

###Publicando as alterações realizadas
1. Adicione todas as mudanças

    `git add -A`
    `git commit -m "mensagem descrevendo as mudanças realizadas"`

2. Atualize a versão do tronco *master*
    `git checkout master`
    `git pull`

3. Incorpore a última versão do *master* na sua ramificação
`git checkout novaramif`
`git merge master`

Se houver conflitos, a incorporação irá falhar e o *git* irá indicar as linhas conflituosas. Neste caso, resolver os conflitos e repetir os passos 1, 2 e 3. 

4.
`git push origin novaramif`

5. No site do github criar um *pull request*.

