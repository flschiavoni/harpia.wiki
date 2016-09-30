Um plugin do Harpia é uma classe Python que extende harpia.model.Plugin cujo nome do arquivo deverá ser o nome do plugin com letras minúsculas, seguindo o PEP8, e colocado em um diretório que representa sua linguagem de programação e framework.

Exemplos:

javascript/webaudio/meuplugin.py
c/openCV/meupluginnovo.py

Nesta classe, reimplementamos o método get_description que retorna as informações sobre o plugin. A descrição é um dicionário que deverá ter os seguintes campos:

Label = Nome do plugin 
Icon = Imagem / ícone do plugin
Color = Cor do plugin em RGBA
InTypes = Dicionário com índice e tipos de entradas
OutTypes = Dicionário com índice e tipos de saídas
TreeGroup = Grupo / Categoria do plugin

Exemplo:

    def get_description(self):
        return {"Label": "Gain",
            "Icon": "images/show.png",
            "Color": "50:150:250:150",
            "InTypes": {0: "HRP_WEBAUDIO_SOUND", 1: "HRP_WEBAUDIO_SOUND", 2: "HRP_WEBAUDIO_FLOAT"},
            "OutTypes": {0: "HRP_WEBAUDIO_SOUND"},
            "TreeGroup": "Sound"
            }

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



