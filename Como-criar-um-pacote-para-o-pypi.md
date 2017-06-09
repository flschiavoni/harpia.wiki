# O que é o Pypi?

O pypi é um repositório de pacotes para programas ou módulos desenvolvidos em python. Os programas armazenado nesse repositório, podem ser instalados de maneira prática utilizando o gerenciado de pacotes pip.

O pypi é divido em dois repositórios, sendo um chamado pypi Test , destinado para testes e o Pypi Live, destinado para realizar a distribuição da aplicação. Recomendamos que se crie uma conta em ambos repositórios para realizar este tutorial.

# Passos Iniciais
* Realize a instalação do pip e do setuptools.

   Ubuntu:

     > sudo apt update 

     > sudo apt install python-pip

     Instalando o SetupTools utilizando o Pip.

    > pip install -U pip setuptools

* Criação de contas nos repositórios Pypi..
  * Crie uma conta no [Pypi Live](https://pypi.python.org/pypi).
  * Crie uma conta no [Pypi Test](https://testpypi.python.org/pypi).

  Utilize o mesmo e-mail para facilitar as configurações.

# Tutorial

1. Crie um arquivo .pypirc na pasta home, essa etapa não é obrigatória, porém a mesma poupa tempo na hora de configurar as credencias de envio.
```
    [distutils]
     index-servers =
     pypi
     pypitest
    [pypi]
     repository=https://pypi.python.org/pypi
     username= usuário_criado_no_pypi_live
     password= senha_pypi_live
    [pypitest]
     repository=https://testpypi.python.org/pypi
     username= usr_pypi_test
     password= senha_pypi_teste
```
2. Os pacotes para serem distribuídos no pypi, devem os possuir os seguintes arquivos básicos: setup.cfg, setup.py, README.
Segue uma estrutura básica.

```
├── programa_teste
│   ├── programa_teste.py
├── LICENSE
├── README.md
├── setup.cfg
├── setup.py

```

3.  Criando o setup.py e setup.cfg

setup.py
```
# -*- coding: utf-8 -*-
from setuptools import setup

setup(
    name='programa_teste',
    version='0.1.1',
    url='https://#',
    license='MIT License',
    author='*',
    author_email='email@42.com',
    keywords='programa_teste',
    description=u'Programa de teste',
    packages=['programa_teste'],
    install_requires=[Dependencias],
)
```

setup.cfg

Indica a localização do arquivo de README.

```
[metadata]
description-file = README.md

```

# Enviando o pacote para o repositório de teste

Nessa etapa, verificamos se o nome do nosso pacote não está em uso e registramos o mesmo.

> python setup.py register -r pypitest

Agora enviamos o pacote:

> python setup.py sdist upload -r pypitest

# Testando o pacote

Podemos testar um pacote disponível no servidor de teste da seguinte maneira
> pip install -i https://testpypi.python.org/pypi programa_teste

# Pypi Live

Podemos enviar um pacote para servidor de distribuição alterando somente o destino:

> python setup.py register -r pypi

Enviando o pacote

> python setup.py sdist upload -r pypi

# Fontes e tutoriais
[python club](http://pythonclub.com.br/como-distribuir-sua-aplicacao-python-com-pypi.html)

[How to Host your Python Package on PyPI with GitHub](https://www.codementor.io/arpitbhayani/host-your-python-package-using-github-on-pypi-du107t7ku)

[How to submit a package to PyPI](http://peterdowns.com/posts/first-time-with-pypi.html)

[Documentação](https://wiki.python.org/moin/CheeseShopTutorial#Submitting_Packages_to_the_Package_Index)

# SetupTools

https://setuptools.readthedocs.io/en/latest/setuptools.html#developer-s-guide

# Video Aulas
[Como criar um pacote pypi](https://www.youtube.com/playlist?list=PLV7VqBqvsd_0u42lQtg4FU-rWeOSsbzOT)
