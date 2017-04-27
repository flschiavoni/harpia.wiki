# Adicionando repositorio remoto

    git remote -v
    origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
    origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)

Adicionando Remoto

    git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git

Resultado

    git remote -v
    origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
    origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
    upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
    upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)

Fonte: https://help.github.com/articles/configuring-a-remote-for-a-fork/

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

Fonte: https://help.github.com/articles/syncing-a-fork/

# Guia rápido Sync - Uma alternativa ao fetch

Uma vez que você já possui o repositório remoto do flavio adicionado, execute:

    git pull flavio master

Agora envie para o seu repositório através de 

    git push origin master

Caso não tenha o repositório remoto do flavio adicionado, execute:

    git remote add flavio https://github.com/flschiavoni/harpia.git