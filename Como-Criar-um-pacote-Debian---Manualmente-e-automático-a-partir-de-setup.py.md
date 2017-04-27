# Gerar pacotes debian a partir do setup.py

 Vamos utilizar o make-deb e dh-virtualenv para criarmos um pacote debian a partir do setup.py.

# Passo Inicial

Configure o setup.py, caso não saiba como configurar acesse [criando pacote pypi](https://github.com/flschiavoni/harpia/wiki/Como-criar-um-pacote-para-o-pypi).

Instale o dh-virtualenv

> sudo apt-get install dh-virtualenv

Instale o make-deb

> pip install make-deb
 

# Criando o pacote

Acesse o diretório da aplicação onde se encontra o setup.py e execute os seguintes comandos:

> make-deb

> dpkg-buildpackage -us -uc

Pronto, o seu pacote .deb foi criado no diretório anterior.
Obs: Lembre-se de listar todas as dependências no setup.py.

[GitHub do Make-deb](https://github.com/nylas/make-deb)

[ GitHub VirtualLenv](https://github.com/spotify/dh-virtualenv)

# Criando o pacote .deb na "unha":
Segue uma lista de tutorias simples de como criar um pacote debian manualmente:

[ Criando um pacote debian - Documentação oficial](https://debian-handbook.info/browse/pt-BR/stable/debian-packaging.html)

[Criando Pacotes deb no Ubuntu - Aprigio](http://www.aprigiosimoes.com.br/2013/04/12/criando-pacotes-deb-no-debian-e-ubuntu/)

[Criando Pacotes deb - Viva Linux](https://www.vivaolinux.com.br/artigo/Criando-um-pacote-DEB-manualmente)
