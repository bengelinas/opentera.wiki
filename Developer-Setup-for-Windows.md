# Getting Started for Developers - Windows 10 x64 Edition
Author : Philippe Arsenault  
Last revision : 2020-09-23

To get started with this project and develop, clone the following directory and choose the dev branch. You can copy the following command in a command window :
```sh
$  git clone --recursive -b dev https://github.com/introlab/opentera.git
```

## Requirements

#### 1. Install Visual Studio C++ 2017 Community Edition
__[Visual Studio C++ 2017 Community Edition](https://visualstudio.microsoft.com/fr/vs/older-downloads/)__  
![ ](images/Windows/VSC2017.PNG)
#### 2. Install Qt Creator 5.14.2
__[Qt's download page](https://www.qt.io/download-open-source)__
This step will require you to get a free Qt account.

During the install, use default settings and diretories. Also, when choosing the 5.14.2 version, only install the following :
 - MSVC 2017 64-bit (ie. Qt Charts, Qt Quick 3D, Qt ___, Etc.)
 - Qt charts
 - Qt Quick 3D (Technology Preview)
 - Qt Data Visualization
 - Qt Lottie Animation (Technology Preview)
 - Qt Purchasing
 - Qt Virtual Keyboard
 - Qt WebEngine
 - Qt Network Authorization
 - Qt WebGL Streaming Plugin
 - Qt Script (Deprecated)
 - Qt Debug Information Files
 - Qt Quick Timeline (Technology Preview)
 
Under Developer and Designer tools
 - Qt Creator 4.13.0 CDB Debugger support
 - Debugging tools for Windows
 - CMake 3.17.1 64-bit
 - Ninja 1.10.0  
 ![ ](images/Windows/Qt.PNG)
#### 3. Install Miniconda 3
__[Miniconda 3](https://conda.io/miniconda.html)__
#### 4. Install PyCharm Community Edition 
Install the latest edition here : __[PyCharm](https://www.jetbrains.com/pycharm/)__
#### 5. Install PostgreSQL Version 12
__[PostgreSQL](https://www.postgresql.org/download/)__  
During the installation, choose a password and note it. It will be needed later. 
Do not install the stack manager when prompted.
#### 6. Install Redis server V3.2.1
__[Redis Server](https://github.com/MicrosoftArchive/redis/releases)__
#### 7. Install Nginx 1.19.2
__[Nginx 1.19.2](http://nginx.org/download/)__  
Once downloaded, unzip the content in a known location. You will need the path of that location later on.
#### 8. Install OpenSSL
__[OpenSSL](https://slproweb.com/products/Win32OpenSSL.html)__
#### 9. Install NodeJS
__[NodeJS](https://nodejs.org/en/)__

## Database Creation

1. Open the pgAdmin4 program
2. It should've opened a web page, use the password created at step 5 of the requirements section.   
![ ](images/Windows/PGAdmin_pw.PNG)
3. On the left side, click on PostgreSQL and then Databases. Select one of the database.
4. On the toolbar, click on the Tools menu and select the Query tool option. If the option is greyed out, make sure you have a database selected.  
![ ](images/Windows/Query_tool.PNG)  
As you can see, my databases are already created. Continue on the following steps.
5. Once the text editor is opened, type the following commands one by one :  
```sh
$  create database openteralogs;
```  
```sh
$  create database test;
```  
```sh
$  create database openterafiles;
```  
```sh
$  create database videodispatch;
```  
```sh
$  create database bureauactif;
```  
Run each command individually. It should create the database.  
6. Make an update of the database by refreshing your browser  
7. Open the Query tool again, and input the following code, all at once this time :
```sh
$  user TeraAgent with encrypted password 'tera';
$  grant all privileges on database test to TeraAgent;
$  ALTER USER TeraAgent WITH PASSWORD 'tera';
$  grant all privileges on database openteralogs to TeraAgent;
$  grant all privileges on database openterafiles to TeraAgent;
$  create user videodispatch with encrypted password 'videodispatch';
$  grant all privileges on database videodispatch to videodispatch;
$  ALTER USER videodispatch WITH PASSWORD 'videodispatch';
$  create user bureauactif with encrypted password 'bureauactif';
$  grant all privileges on database bureauactif to bureauactif;
$  ALTER USER bureauactif WITH PASSWORD 'bureauactif';
```

## Tera Server Setup
#### Qt Creator 
1. Open the CMakeLists.txt file with Qt creator (`...\teraserver\CMakeLists.txt`) and execute the CMake  
2. Choose the 5.14.2 Desktop application 
3. On the left hand side menu, go into the Project tab.
4. Change the Build steps to only 'python -env' and execute the CMake
![ ](images/Windows/CMake.PNG)
5. Go back into the Project tab and change the Build Steps to 'python -all'
6. Execute the CMake again and build the project

#### NodeJS installation
1. Open a terminal in the `...\teraserver\easyrtc` folder.
2. Input the following
```sh
$  npm install
```

#### PyCharm
1. Open PyCharm on the folder `...\teraserver\python`
2. In Files -> Settings-> Project : python -> Python Interpreter, click on the show all option in the selection bar.
3. In the Virtualenv tab, choose the existing environment. Change the interpreter to the following :
`...\teraserver\python\env\python-3.8\python.exe`  
The end result should look like this :  
![ ](images/Windows/PyCharm.PNG)
4. Generate the SSL certificates by opening the CreatesCertificates.py and execute it.

#### Nginx 
1. In the `...\teraserver\python\config` folder create the following files :
- start_nginx.bet
- stop_nginx.bet  
Theses files can be created from .txt files. Make sure that Windows does show the complete extension of the file as it can result in having a start_nginx.bat.txt file instead.
2. Edit the two files as such 
- start_nginx.bat
```sh
$  @echo off
$  cd ''complete path to nginx folder''
$  start nginx -c ''complete path of config file'' -p ''complete path to nginx folder''
```
As an example, 
```sh
@echo off
cd C:\User\nginx-1.19.2
start nginx -c C:\User\opentera\teraserver\python\config\nginx.conf -p C:\User\nginx-1.19.2
```
- stop_nginx.bat
```sh
$  @echo off
$  cd ''complete path to nginx folder''
$  nginx -s quit
```
As an example,
```sh
@echo off
cd C:\User\nginx-1.19.2
nginx -s quit
```
If you used absolute paths, the .bat files can be moved elsewhere for convenience. 

## Start the TeraServer
At each computer start, the following steps should be taken to ensure the operation of the server : 
1. Execute the start_nginx.bat file
2. In PyCharm , execute the TeraServer.py code
A method to ensure the success of the operation, try to acess in your internet browser the documentation adress :
__[https://localhost:40075/doc](http://nginx.org/download/)__

## OpenTeraPlus Setup
It is mandatory to have OpenTera correctly installed to gain acess to OpenTera+.

1. Clone the following directory with the submodules using :
```sh
$  git clone --recursive -b dev-new-ui https://github.com/introlab/openteraplus.git
```
2. Create a folder under you main disk (C:\) with the following structure :  
`C:\Libs\ffmpeg`  
__This path is case sensitive.__ 
3. Download the 'Dev' and 'Shared' branch of the Ffmpeg program  
__[Dev and Shared](https://ffmpeg.zeranoe.com/builds/)__
4. Unzip the content of the two folders and copy the content of the two into `C:\Libs\ffmpeg`
   It will be necessary to overwrite some content as the 'Dev' and 'Shared' has some common elements.
   The final structure should look like this :  
   ![ ](images/Windows/ffmpeg.PNG)  
5. Open the CMakeLists.txt file from `...\openteraplus\CMakeLists.txt` with Qt Creator
6. Left click on the project and execute CMake
7. Build the application
8. In the left tool bar, choose the following debug options :  
Project : OpenTeraPlus  
Compiler : Debug  
Execute : TeraClient  
![ ](images/Windows/debug.PNG)  
If you execute the program, the logging page should pop-op :  
![ ](images/Windows/teraplus_ui.PNG)  
The user code and the password will be given by system owner. Please refer to doumdi : dominic.letourneau@usherbrooke.ca