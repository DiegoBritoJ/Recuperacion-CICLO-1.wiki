*Para llevar a cabo la configuración del servidor del tipo DNS en el entorno virtual de Centos9 se utilizó la herramienta de bind9, la misma que fue instalada y configurada mediante una secuencia de comandos.*
Para ello se llevo a cabo una serie de pasos:
1. Instalar bind9. Mediante los siguientes comandos 

- **sudo apt update**

- **sudo apt install bind9 -y** 

2. Modificar y configurar el archivo para funcionamiento en nuestra zona DNS.

**sudo nano etc/bind/named.conf.local**

En donde se añade y modifica lo que se marca como ejemplo por el dominio que se desee utilizar.

zone "ejemplo.com" {

    type master;

    file "/etc/bind/db.ejemplo.com";

};

3. Se debe crear un archivo base para editarlo y realizar la configuración:

- **sudo cp /etc/bind/db.local /etc/bind/db.ejemplo.com**

- **sudo nano /etc/bind/db.ejemplo.com**


4. Reiniciar los servicios y verificar su funcionamiento, para posteriormente comprobar su funcionamiento mediante el comando:

**nslookup www.direccióndeldominio.com 192.168.x.x**






