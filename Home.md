Wiki do CAEP!

Processo de instalação:
------------------------
1- Instale o Python 2 a partir do site oficial: https://www.python.org/ftp/python/2.7.8/Python-2.7.8.tgz<br>
2- Extraia a pasta do arquivo compactado Python-2.7.8.tgz<br>
3- Entre na pasta pelo terminal e digite os comandos: ./configure && make && sudo make install<br>
4- Verifique se o Python foi instalado através do comando: python --version<br>
5- Instale o PIP atráves do site oficial: https://pypi.python.org/packages/source/p/pip/pip-1.5.6.tar.gz#md5=01026f87978932060cc86c1dc527903e<br>
6- Extraia a pasta do arquivo compactado pip-1.5.6<br>
7- Salve o arquivo https://bootstrap.pypa.io/get-pip.py dentro da pasta extraída do pip e execute com o seguinte comando: python get-pip.py<br>
8- Instale o pip com os comandos: sudo python setup.py install<br>
9- Agora verifique se o pip foi instalado através do comando: pip --version<br>
10- Verifique se possui o git instalado através do comando: git --version<br>
10.1- Caso o git não esteja instalado, realize o download do mesmo através do site: http://git-scm.com/download/linux e instale<br>
11- Faça o clone do repositório com o comando: git clone https://github.com/CAEP-UnB/gestorpsi<br>
12- Instale o MariaDB do site oficial: https://downloads.mariadb.org/mariadb/10.0.13/<br>
13- Instale o libmariadbclient-dev(ou libmariadbclient-devel caso utilize derivados Red Hat/SUSE)<br>
14- Entre no MariaDB através do comando: mysql -u root -p e insira a sua senha de root<br>
15- Crie o banco gestorpsi através do comando: create database gestorpsi<br>
16- Entre na pasta que está o projeto, através do terminal<br>
17- Instale os requisitos através do comando: sudo pip install -r requirements.txt<br>
18- Na raiz do projeto entre na pasta gestorpsi e crie um arquivo chamado settings.py e copie o conteúdo do arquivo settings.py.DIST<br>
19- No novo arquivo settings.py altere os parâmetros de USERNAME, PASSWORD e HOST em DATABASES, para seus concordar com seu banco de dados e endereço local da máquina.<br>