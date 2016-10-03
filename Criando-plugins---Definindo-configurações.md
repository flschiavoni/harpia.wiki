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
