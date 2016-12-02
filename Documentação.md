###Dependências 
 
    sudo apt-get install python-sphinx
    sudo apt-get install pydoc

###Configurando fontes de documentação

O diretório raiz da coleção Sphinx com documentos fontes reStructuredText é chamado de source directory. Esse diretório também contém o arquivo de configuração Sphinx conf.py, onde podem ser configurados todos os aspectos de como o Sphinx lê seus fontes e constrói a documentação.

Montar e configurar diretório fonte:

    mkdir docs
    cd docs
    sphinx-quickstart

Exemplo de configuração (_sphinx-quickstart_):

    > Root path for the documentation [.]: <ENTER>
    > Separate source and build directories (y/N) [n]: y
    > Name prefix for templates and static dir [_]: _<ENTER>
    > Project name: harpia
    > Author name(s): Verde
    > Project version: 0.0.1
    > Project release [0.0.1]: <ENTER>
    > Project language [en]: <ENTER>
    > Source file suffix [.rst]: <ENTER>
    > Name of your master document (without suffix) [index]: <ENTER>
    > Do you want to use the epub builder (y/n) [y]: y
    > autodoc: automatically insert docstrings from modules (y/N) [n]: y
    > doctest: automatically test code snippets in doctest blocks (y/N) [n]: y
    > intersphinx: link between Sphinx documentation of different projects (y/N) [n]: y
    > todo: write “todo” entries that can be shown or hidden on build (y/N) [n]: y
    > coverage: checks for documentation coverage (y/N) [n]: y
    > pngmath: include math, rendered as PNG images (y/N) [n]: y
    > mathjax: include math, rendered in the browser by MathJax (y/n) [n]: y
    > ifconfig: conditional inclusion of content based on config values (y/N) [n]: y
    > viewcode: include links to the source code of documented Python objects (y/n) [n]: y
    > Create Makefile? (Y/n) [y]: y
    > Create Windows command file? (Y/n) [y]: y

Configurar arquivo "conf.py". Adicione no arquivo _../docs/source/config.py_:

    import sys
    import os
    sys.path.insert(0, os.path.abspath('../..'))

Gerar arquivos: '.rst':

    sphinx-apidoc -f -o source/ ../

Executando a montagem:

    make html

A página é construída no diretório:

    ../harpia/docs/build/html/

###Como comentar o código para gerar a documentação

Observação: É importante seguir o mesmo padrão de indentação e espaçamento.

**Classes:** Descrição da classe entre aspas (3 aspas)

Exemplo:

    class Plugin(object):
        """
        This class contains the base attributes of each plug-in,
        their position on the screen, id and others applicable properties for each one.
        """

**Métodos:** Além da descrição do método, definimos como descrever os seus parâmetros e retornos. 

Depois da descrição do método, define-se os parâmetros do mesmo: 
    
    Parameters:
        * **nome** (:class:`tipo<tipo>`): Descrição.

Por fim, documentamos os retornos, informados os tipos e a descrição.  

Exemplo:

     Returns:
            * **Types**: :class:`tipo<tipo>`, class:`tipo<tipo>` and class:`tipo<tipo>`
            Descrição.
        """

**Exemplo completo:**

    def get_output_port_name(self, number):
        """
        Returns output port name

        Parameters:
            * **number** (:class:`int<int>`): The output port number
        Returns:
            * **Types**: :class:`str<str>`
            The return value.
        """
        return "block_" + str(self.id) + "o" + str(number)

###Referências
* [https://pythonhosted.org/an_example_pypi_project/sphinx.html#full-code-example](https://pythonhosted.org/an_example_pypi_project/sphinx.html#full-code-example)
* [http://www.sphinx-doc.org/pt_BR/stable/tutorial.html](http://www.sphinx-doc.org/pt_BR/stable/tutorial.html)
* [http://gisellezeno.com/tutorials/sphinx-for-python-documentation.html](http://gisellezeno.com/tutorials/sphinx-for-python-documentation.html)


