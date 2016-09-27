# Como começar

Realize um fork do projeto flschiavoni

Siga os seguintes passos para começar:

1. Se você não possui a ferramenta git, instale-a com o comando

**sudo apt-get install git**

2. Realize um git clone <endereço do seu repositório>

**git clone https://github.com/flschiavoni/harpia.git**

3. Acesse a pasta do harpia que foi baixada.

**cd harpia**

4. Instale as dependências necessárias para o ramo newgui.

**sudo apt-get install libopencv-dev python-opencv python-gtk2 python-glade2 python-gnome2 python-pip  libgoocanvas-2.0-common gir1.2-goocanvas-2.0**
 
**sudo pip install BeautifulSoup4**

5. Mude de ramo através do comando 

**git checkout newgui**

6. Instale o harpia

**sudo python setup.py install**

7. Execute-o digitando no terminal

**harpia**

