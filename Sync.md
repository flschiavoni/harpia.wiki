# Fazendo um Sync com o repositorio remoto

Como sincronizar o seu repositório com flschiavoni.

No diretório local do seu repositório realize os seguintes comandos.

Adicione o Repositório remoto flschiavoni:

    git remote add flavio https://github.com/flschiavoni/harpia.git

Agora verifique se você está no ramo newgui:

    git checkout newgui

Agora realize o fetch do repositório remoto:

    git fetch flavio newgui

Agora faça o merge:

    git merge flavio/newgui

Verifique se ocorreu conflitos e realize o push para o seu repositório.