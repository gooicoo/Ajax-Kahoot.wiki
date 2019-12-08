# Instrucciones
### Requisitos: Tener instalado git, MySQL y PHP
1. Clonar el repositorio: **git clone https://github.com/gooicoo/Ajax-Kahoot/**
2. Crear una base de datos con la shell de MySQL: **CREATE DATABASE kahoot;**
3. Seleccionar la base de datos que hemos creado: **USE kahoot;**
4. Crear el usuario con el que se realizarán las consultas en php.  
    * Para ello, ejecutar los comandos del fichero **sql/createUser.sql**  
    o  
    * ejecutar el comando: **source sql/createUser.sql**
5. Importar la base de datos: **source sql/kahoot.sql**
