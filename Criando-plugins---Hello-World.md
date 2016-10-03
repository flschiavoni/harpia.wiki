Um plugin do Harpia segue algumas convenções para que o sistema reconheça-o como um plugin válido. Este documento descreve estas convenções.

# Nome do plugin

Um plugin do Harpia normalmente é uma classe Python que extende harpia.model.Plugin. O módulo Python ou nome do arquivo onde a classe está implementada deverá ser o nome do plugin com letras minúsculas, sem espaço. Os plugins são identificados por este nome de classe e, portanto, o mesmo deve ser único. O pacote do plugin deverá ser um diretório que representa sua linguagem de programação e framework. Tal valor será utilizado para agrupar plugins de uma mesma linguagem e framework tanto na GUI quanto em um diagrama.

Exemplos:

    harpia/plugins/javascript/webaudio/meuplugin.py
    harpia/plugins/c/openCV/meupluginnovo.py

# Ajuda sobre o plugin

O plugin deverá ter um atributo help que na classe Plugin é retornado por um método get_help(self).

# Aparência do plugin

Nesta classe, reimplementamos o método get_description que retorna as informações sobre o plugin. A descrição é um dicionário que deverá ter os seguintes campos:

* Label = Nome do plugin 
* Icon = Imagem / ícone do plugin
* Color = Cor do plugin em RGBA
* TreeGroup = Grupo / Categoria do plugin

Exemplo:

    def get_description(self):
        return {
            "Label": "Gain",
            "Icon": "images/show.png",
            "Color": "50:150:250:150",
            "TreeGroup": "Sound"
            }

# Gerando código

A geração de código é dividida em 5 seções de código: header, vars, function_call, dealloc e out_dealloc. Cada gerador utiliza estes campos de uma maneira. O plugin poderá então implementar 5 métodos para a geração de seu código. 

    # ----------------------------------------------------------------------
    def generate_header(self):
        return ""

    # ----------------------------------------------------------------------
    def generate_vars(self):
        return ""

    # ----------------------------------------------------------------------
    def generate_function_call(self):
        return ""

    # ----------------------------------------------------------------------
    def generate_dealloc(self):
        return ""

    # ----------------------------------------------------------------------
    def generate_out_dealloc(self):
        return ""

O conteúdo destes métodos variam de acordo com a linguagem de programação pois, obviamente o código a ser gerado é diferente em cada linguagem.

# Instalando plugins

Uma vez finalizado, o plugin deve ser copiado para a pasta 

    /usr/local/lib/python2.7/dist-packages/harpia-1.0-py2.7.egg/harpia/plugins/

Note que é necessário permissão de root para fazer isto.

# Adicionando um exemplo para o plugin

Os exemplos do plugin deverão ser instalados no diretório e são arquivos salvos no próprio Harpia.

    /usr/share/harpia/examples/

# Exemplo Hello World


    #!/usr/bin/env python
    # -*- coding: utf-8 -*-

    from harpia.model.plugin import Plugin

    class HelloWorld(Plugin):

        def __init__(self):
            Plugin.__init__(self)     

        def get_help(self):
            return "Hello World Plugin!"

        def generate_vars(self):
            return "Hello World - Vars\n"

        def generate_function_call(self):
            return "Hello World - function call\n"

        def get_description(self):
            return {"Label": "Hello World",
                    "Icon": "images/and.png",
                    "Color": "0:180:210:150",
                    "TreeGroup": "Experimental"
                    }

Salve esta classe em um módulo chamado helloworld.py e copie este módulo para o diretório:

    /usr/local/lib/python2.7/dist-packages/harpia-1.0-py2.7.egg/harpia/plugins/C/openCV

Inicie o Harpia