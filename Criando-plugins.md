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


# Configuração Estática

Caso o plugin tenha propriedades a serem configuradas pelo usuário, esta propriedade deverá ser adicionada na classe e descrita no método get_properties. Neste caso, este método também terá que ser reimplementado.

Exemplo:

Adicionando a propriedade à classe e seu valor padrão:

    def __init__(self):
        Plugin.__init__(self)
        self.gain = 1


Descrevendo a entrada no get_properties:

    # ----------------------------------------------------------------------
    def get_properties(self):
        return {"gain":{"name": "Gain",
                    "type": HARPIA_FLOAT,
                    "value": self.gain,
                    "lower":0,
                    "upper":32000
                    }
              }

Estas propriedades deverão utilizar os tipos HARPIA_TYPE contidos no pacote harpia.GUI.components. Cada tipo de campo possui um conjunto de atributos que devem ser especificados. Veja [Campos Harpia](Campos-Harpia).
Note que a propriedade é um dicionário cuja chave é o nome da propriedade e o valor é o valor padrão do campo.


Todos os atributos do plugin poderão ser escritos na forma $nome_do_atributo$ e serão substituidos pelo seu valor no momento da geração do código. Por exemplo, o atributo $id$ é substituído pelo id único do plugin no diagrama e o atributo $type$ é substituído pelo nome do plugin.

## Plugins C/OpenCV

Para plugins C/OpenCV, o método generate_vars deverá definir os InTypes e OutTypes do get_description do plugin. Para garantir que a conexão entre plugins aconteça, temos que seguir um padrão de código para estas variáveis. Toda entrada e/ou saída do tipo HRP_IMAGE deverá ser armazenada em uma variável do tipo IplImage e chamar block$id$_img_NX onde N é i para entrada e o para saída e X é o índice desta entrada em nosso dicionário. Veja o exemplo:

    # ------------------------------------------------------------------------------
    def get_description(self):
        return {"Label": "And",
                "Icon": "images/and.png",
                "Color": "10:180:10:150",
                "InTypes": {0: "HRP_IMAGE", 1: "HRP_IMAGE"},
                "OutTypes": {0: "HRP_IMAGE"},
                "TreeGroup": "Arithmetic and logical operations"
                }


    # ----------------------------------------------------------------------
    def generate_vars(self):
        return \
            'IplImage * block$id$_img_i0 = NULL;\n'+ \
            'IplImage * block$id$_img_i1 = NULL;\n' + \
            'IplImage * block$id$_img_o0 = NULL;\n'

Para consultar outros tipos de entrada e saída, verifique o [Foo Plugin OpenCV](Foo-Plugin-OpenCV) que apresenta todos os tipos de entradas e saídas e seus métodos de geração de código para C/OpenCV.

O método dealloc deverá desalocar estas variáveis:

    # ----------------------------------------------------------------------
    def generate_dealloc(self):
        return 'cvReleaseImage(&block$id$_img_i0);\n' + \
               'cvReleaseImage(&block$id$_img_i1);\n' + \
               'cvReleaseImage(&block$id$_img_o0);\n'

Importante dizer que, se você extender a classe OpenCVPlugin e seu plugin tiver apenas as entradas e saídas padrão, não é necessário implementar os métodos generate_vars e generate_dealloc.

Já o método get_function_call traz a implementação do plugin propriamente dito, como, por exemplo:

    # ----------------------------------------------------------------------
    def generate_function_call(self):
        return \
            '\nif(block$id$_img_i0 && block$id$_img_i1){\n' + \
            'block$id$_img_o0 = cvCloneImage(block$id$_img_i0);\n' + \
            'adjust_images_size(block$id$_img_i0, block$id$_img_i1, block$id$_img_o0);\n' + \
            'cvAnd(block$id$_img_i0, block$id$_img_i1, block$id$_img_o0,0);\n' + \
            'cvResetImageROI(block$id$_img_o0);\n' + \
            '}\n'


## Plugins javascript/webaudio

Plugins javascript/webaudio deverão também ter variáveis definidas a partir dos tipos de entrada e saída descritos no método get_description. Por exemplo:

    # ----------------------------------------------------------------------
    def get_description(self):
        return {"Label": "ADSR",
            "Icon": "images/show.png",
            "Color": "50:150:250:150",
            "InTypes": {0: "HRP_WEBAUDIO_SOUND", 1: "HRP_WEBAUDIO_FLOAT"},
            "OutTypes": {0: "HRP_WEBAUDIO_SOUND"},
            "TreeGroup": "Sound"
            }





# Configuração Dinâmica

InTypes = Dicionário com índice e tipos de entradas
OutTypes = Dicionário com índice e tipos de saídas

Os tipos de entrada e saída dependem da linguagem de programação e framework e são descritos aqui [Tipos de Entradas e saídas](Tipos-de-entradas-e-saídas).
