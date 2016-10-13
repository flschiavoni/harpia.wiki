Instalando pacotes necessários:

    sudo apt-get install pip
    sudo pip install pep8 autopep8

Para verificar se um arquivo está no formato PEP8:

    pep8 nome_do_arquivo

Para realizar a mesma verificação em vários arquivos em um diretório:

    pep8 nome_do_diretorio

Para ajustá-lo automaticamente:
  
    autopep8 nome_do_arquivo --in-place

Para ajustar vários arquivos automaticamente:

    autopep8 nome_do_diretorio -r --in-place

Além desses métodos, é possível utilizar pacotes para os editores de texto sublime e atom com a capacidade de encontrar conformidades no código:

-Atom:
Para instalar os pacotes, basta clicar no menu EDIT, PREFERENCES, INSTALL, inserir o nome dos pacotes na barra de busca e apertar ENTER. Os pacotes são:

    python-autopep8
    linter-flake8

-Sublime:
Primeiramente, vamos abrir o menu de pacotes através do atalho CTRL + SHIFT + P. Após, instalar o CONTROLE DE PACOTES. Para isso, clique em PACKAGE CONTROL: INSTALL PACKAGE no menu que aparecer. Instale também o PACKAGE CONTROL: INSTALL LOCAL DEPENDENCY para evitar problemas. Após a instalação, use novamente o atalho CTRL + SHIFT + P para abrir o menu de controle de pacotes. Selecione PACKAGE CONTROL: INSTALL PACKAGE, e desta vez, abrirá outra barra de busca com mais opções. Selecione e instale os seguintes pacotes:

    SublimeLinter-pep8
    AutoPEP8
