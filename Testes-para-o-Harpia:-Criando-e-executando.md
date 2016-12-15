
Os testes desenvolvidos serão responsáveis pela busca de erros e falhas presentes no projeto.

Para isto, é necessário a instalação da ferramenta [**pytest**](http://doc.pytest.org/en/latest/contents.html) para a execução dos mesmos.

--------------------------
#INSTALAÇÃO DAS FERRAMENTAS

## PYTEST
Caso tenha o **pytest** (verificar se tem o mesmo): ``` pytest --version ```

Caso não tenha: ```pip install -U pytest```


--------------------------
#CRIAÇÃO DOS CASOS DE TESTE

## 1) CRIAÇÃO DA PASTA _TEST_

A pasta **test** é um importante marco para a execução dos casos de teste. A partir dela serão criados e executados os casos.

A pasta **test** será criada junto da pasta **harpia**. Ou seja, as duas estarão no mesmo nível em relação a **raiz**. Abaixo, segue o exemplo:

```
harpia/
      launcher/
               ...
      scripts/
               ...
      harpia/
             model/
             GUI/
             control/
             plugins/
```

Desta forma, a pasta **test** deve ser criada da seguinte forma (como uma cópia da pasta **harpia**):

```
harpia/
      launcher/
             ...
      harpia/
             ...
      test/
             model/
             GUI/
             control/
             plugins/
```

## 2) CRIAÇÃO DOS ARQUIVOS \_\_INIT\_\_.PY

A cada pasta criada, inclusive a **test**, deve ser criado um arquivo vazio com o nome de **\_\_init\_\_.py**.

## 3) CRIAÇÃO DOS ARQUIVOS DE TESTES

Os casos de teste serão referentes às classes da pasta **harpia**. Desta forma, todos os casos de teste devem ter semelhanças às classes respectivas. A posição de um caso de teste deve seguir a classe ao qual ele referencia.

<br>

#### 3.1) NOMEAÇÃO DOS CASOS DE TESTE

Para que um caso seja executado, cada caso deve ter em seu nome o prefixo **test_**. Tomemos como exemplo, o arquivo **system.py** situado em _harpia/_.

Como ele se encontra na pasta **harpia/**, o caso de teste referente a **system.py** deve ser criado na pasta **test/** com o nome: **test_system.py**.

<br>

#### 3.2) IMPORTAÇÕES PARA O ARQUIVO

A primeira importação no arquivo será do teste unitário. Em seguida, deverá ser importada a classe a ser testada. Adiante, 
as dependências relativas às funções da classe em questão.

Um exemplo seria do arquivo **test_system.py**:
```
from unittest import TestCase
from harpia.system import System
```

Um outro exemplo seria do arquivo **test_blockmodel.py**, presente na pasta **model/**:
```
from unittest import TestCase
from harpia.model.blockmodel import BlockModel
from harpia.model.plugin import Plugin
```

<br>

#### 3.3) CRIAÇÃO DA CLASSE DE TESTE

A criação da classe deve ter como nome: prefixo **Test** + seguido do nome da classe. Como parâmetro, deve conter **TestCase**. 

Por exemplo, na classe de teste para **System()**:

```
class TestSystem(TestCase):
```

Ou, por exemplo, na classe de teste para **BlockModel()**:

```
class TestBlockModel(TestCase):
```

<br>

#### 3.4) FUNÇÃO setUp(self)

aaaaaa

<br>

#### 3.5) FUNÇÕES DE TESTE

aaaaaaaa

<br>

--------------------------
#EXECUÇÃO DOS CASOS DE TESTE

A execução pode ser realizada de duas formas: executar todos os casos de teste, ou, executar um único caso de teste (ou seja, de forma individual).

* **Executar todos os casos de teste:** Na pasta **test/**, digite no terminal: ```pytest```

* **Executar casos de teste individualmente:** Na pasta desejada (dentro da pasta **test/**), digite no terminal:  ```pytest <nome do arquivo>```. Por exemplo: ```pytest test_system.py``` na pasta **test/**.
