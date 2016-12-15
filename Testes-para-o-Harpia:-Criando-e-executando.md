Testes para o Harpia - Criando e executando
===========================================

Os testes desenvolvidos serão responsáveis pela busca de erros e falhas presentes no projeto.

Para isto, é necessário a instalação da ferramenta [**pytest**](http://doc.pytest.org/en/latest/contents.html) para a execução dos mesmos.

--------------------------
#INSTALAÇÃO DAS FERRAMENTAS
--------------------------
## PYTEST
Caso tenha o **pytest** (verificar se tem o mesmo): ``` pytest --version ```

Caso não tenha: ```pip install -U pytest```


--------------------------
#CRIAÇÃO DOS CASOS DE TESTE
--------------------------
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

Os casos de teste serão referentes às classes da pasta **harpia**. Desta forma, todos os casos de teste devem ter semelhanças às classes respectivas.

#### 3.1) NOMEAÇÃO DOS CASOS DE TESTE####

Tomemos como exemplo, o arquivo **system.py** situado em _harpia/_.
