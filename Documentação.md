    sudo apt-get install python-sphinx
    sudo apt-get install pydoc

Para ver documentação:

    pydoc caminho/nome_do_arquivo.py



http://thomas-cokelaer.info/tutorials/sphinx/introduction.html


Exemplo:

https://github.com/kytos/kyco

Como configurar o sphinx

http://gisellezeno.com/tutorials/sphinx-for-python-documentation.html

Configurando Sphinx.

mkdir (diretório da doc).
mkdir rst e html, dentro do diretório criado anteriormente.

Rodar comando "sphinx-quickstart" e seguir os passos.

Configurar arquivo "conf.py".
 - Adicionar abaixo dos "imports" a linha "sys.path.append('caminho dos códigos')".

Rodar "make html".

Criar arquivos .rst com o comando "sphinx-apidoc -o 'pasta rst criada' 'caminho dos códigos'".

Copiar 'index.rst', modules.rst e criar um diretorio chamado '_static', dentro da pasta rst.

Construir o html com o comando "sphinx-build -b html 'pasta rst' 'pasta html criada'".