# Fazendo um Sync com o repositorio remoto

Como sincronizar o seu repositório com flschiavoni.

No diretório local do seu repositório realize os seguintes comandos.

Adicione o Repositório remoto flschiavoni:

    git remote add flavio https://github.com/flschiavoni/harpia.git

Agora verifique se você está no ramo master:

    git checkout master

Agora realize o fetch do repositório remoto:

    git fetch flavio master

Agora faça o merge:

    git merge flavio/master

Verifique se ocorreu conflitos e realize o push para o seu repositório.