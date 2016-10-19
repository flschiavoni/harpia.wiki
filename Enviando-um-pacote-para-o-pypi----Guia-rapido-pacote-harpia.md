
Neste exemplo vamos considerar que o pacote `setup.py` já está configurado.
Crie um arquivo de autentifição chamado `.pypirc` este arquivo vai ficar na sua pasta home. Adicione o seu usuario e senha no arquivo de configuração.

    [distutils]
     index-servers =
     pypi
     pypitest
    [pypi]
     repository=https://pypi.python.org/pypi
     username=seu_nomedeusuario
     password=sua_senha
    [pypitest]
     repository=https://testpypi.python.org/pypi
     username=seu_nomedeusuario
     password=sua_senha


Para testar o nome para enviar o pacote entre na pasta do harpia altere para o ramo newgui e digite:



 `python setup.py register -r pypitest`

Agora digite:



`python setup.py sdist upload -r pypitest`

Desse modo vamos enviar o pacote para o servidor de teste pypitest.