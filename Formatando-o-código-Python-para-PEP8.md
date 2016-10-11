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