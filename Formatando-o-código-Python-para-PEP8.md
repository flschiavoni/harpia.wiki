Instalando pacotes necessários:

    sudo apt-get install pip
    sudo pip install --upgrade autopep8

Para verificar se um arquivo está no formato PEP8:

    pep8 nome_do_arquivo

Para realizar a mesma verificação em vários arquivos em um diretório:

    pep8 nome_do_diretorio

Para ajustá-los automaticamente:
  
    autopep8 nome_do_arquivo --in-place

Para ajustar vários arquivos automaticamente:

    autopep8 nome_do_diretorio -r --in-place

Algumas modificações automáticas do AUTOPEP8 podem causar problemas no funcionamento no código, mas no caso de surgirem dúvidas, é possível utilizar o modo agressivo do AUTOPEP8 que realiza mudanças mais complexas no código. ATENÇÃO: Esse método pode ocasionar erros. Use com cautela.

    autopep8 --in-place --aggressive --aggressive nome_do_arquivo

Mais informações sobre o modo agressivo do AUTOPEP8: https://pypi.python.org/pypi/autopep8

Além desses métodos, é possível utilizar pacotes para os editores de texto sublime e atom com a capacidade de encontrar conformidades no código:

-Atom:
Para instalar os pacotes, basta clicar no menu EDIT, PREFERENCES, INSTALL, inserir o nome dos pacotes na barra de busca e apertar ENTER. Os pacotes são:

    python-autopep8
    linter-flake8

-Sublime:
O PACKAGE CONTROL só está diponível na versão paga do programa. Abra o menu de pacotes através do atalho CTRL + SHIFT + P. Após, clique em PACKAGE CONTROL: INSTALL PACKAGE no menu que aparecer. Após a instalação, acesse o menu PREFERENCES, PACKAGE CONTROL. Selecione INSTALL PACKAGE no menu que aparecer. Instale os seguintes pacotes:
    
    AutoPEP8
    SublimeLinter-pep8
    Python Flake8 Lint

Após o uso de alguma dessas ferramentas, é possível que vá surgir um erro relacionado à ordem dos cabeçalhos:

    PyGIWarning: Gtk was imported without specifying a version first.
    Use gi.require_version('Gtk', '3.0') before import to ensure that the right version gets loaded.
    from gi.repository import Gtk

Para resolvê-lo, basta inverter a posição dos cabeçalhos para que a versão do GTK seja verificada e depois importada.

Antes:

    from gi.repository import Gtk
    gi.require_version('Gtk', '3.0')

Depois:

    gi.require_version('Gtk', '3.0')
    from gi.repository import Gtk

Adicione também uma exceção ao PEP8 na parte mais superior do código:

    # noqa: E402
