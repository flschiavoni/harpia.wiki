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

