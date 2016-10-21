1 - **Realizar a importação do módulo gettext:**

    import gettext

2 - **Inserir o método _() para cada uma das strings do código. Exemplos:**

    ANTES:      print("FORA TEMER!")
    DEPOIS:     print(_("FORA TEMER!"))

    ANTES:      print('Olá, %s! Você tomou %s milkshakes!' % (nome, valor))
    DEPOIS:     print(_('Olá, %s! Você tomou %s milkshakes!') % (nome, valor))

3 - **Extrair as strings por meio do comando:**
	
    pygettext -o nome_do_codigo.pot nome_do_codigo.py

4 - **Abrir o arquivo .pot contendo as strings do código através do comando:**
	
    poedit linguagem.pot

Criar uma nova tradução dentro do poedit. Selecione o idioma de saída, edite as strings, salve o arquivo. Pelo terminal, também é possível converter o arquivo .pot para .mo através do comando: 

    msgfmt hello.pot -o hello.mo

5 - **Instalar o aspell e um dicionário de inglês para auxiliar nas traduções (OPCIONAL):**

    apt-get install aspell 
    apt-get install aspell-en

en: inglês /
es: espanhol /
pt: português /
fr: francês /
it: italiano /

6 - **Salvar o arquivo .mo**

7 - 

    ... EM CONSTRUÇÃO ...


8 - **Referências**

22.1. gettext — Multilingual internationalization services:  https://docs.python.org/2/library/gettext.html

Translate Your Python 3 Program with the gettext Module: http://inventwithpython.com/blog/2014/12/20/translate-your-python-3-program-with-the-gettext-module/

gettext – Message Catalogs: https://pymotw.com/2/gettext/

gettext — Message Catalogs: https://pymotw.com/3/gettext/

Passo a Passo: https://ndvo.wordpress.com/2009/05/26/usando-gettext-com-o-python/

Passo a Passo: http://wiki.python.org.br/TraduzindoSeuPrograma

Viva o Linux: https://www.vivaolinux.com.br/dica/Internacionalizacao-dos-programas-em-Python

I18N: http://www.mattlayman.com/2015/i18n.html

**EXEMPLO FUNCIONAL:**

    #!/usr/bin/env python
    # -*- coding: <utf-8> -*-

    import gettext

    nameFileTraduction = 'hello'  # nome do arquivo de traducao

    namefolderLocationFileTraduction = 'locale'
    #  localizacao inicial do arquivo de traducao,
    #  a localizacao completa eh locale\pt_BR\LC_MESSAGES

    language = gettext.translation(
        nameFileTraduction,
        namefolderLocationFileTraduction, languages=["en_US"])
    #  Default é setado como en_US para os casos em que não há tradução disponivel
    #  para o idioma do usuario

    language.install()  # instalacao da Linguagem requerida

    _ = language.gettext  # renomeando o gettext para _

    print _("Hello World!!!")  # O seu programa continua basicamento o mesmo
    print _("GET OUT TEMER")


