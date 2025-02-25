*Postfix es una aplicación que permite el uso y conexión de correos entre si, lo que hace que sus dependencias con thunderbird sean necesarias para su correcto funcionamiento*

- Para llevar a cabo la instalación y configuración de dichas aplicaciones se realiza el siguiente procedimiento.

1. Instalación del servicio Postfix y sus dependencias, para ello se ocupan los siguientes comandos:

**sudo apt update**

**sudo apt install postfix dovecot-core dovecot-pop3d dovecot-imapd -y**

2. Configurar el archivo de main.cf 

**sudo nano /etc/postfix/main.cf**

Y se lo modifica para dejarlo parecido a la siguiente manera:

> myhostname = mail.ejemplo.com

> mydomain = ejemplo.com

> myorigin = $mydomain

> inet_interfaces = all

> mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain

> relayhost =

> mynetworks = 127.0.0.0/8, 192.168.1.0/24

> mailbox_size_limit = 0    

> recipient_delimiter = +

> home_mailbox = Maildir/

> smtpd_banner = $myhostname ESMTP

> smtpd_tls_cert_file=/etc/letsencrypt/live/ejemplo.com/fullchain.pem

> smtpd_tls_key_file=/etc/letsencrypt/live/ejemplo.com/privkey.pem

> smtpd_use_tls=yes

> smtpd_tls_auth_only = yes

> smtpd_sasl_auth_enable = yes

> smtpd_sasl_local_domain = $myhostname

> smtpd_recipient_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination

> smtpd_tls_security_level = may

> smtp_tls_security_level = may

> smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt

3. Se configuran las autenticaciones mediante SASL:

- **sudo apt install libsasl2-modules -y**

- **sudo nano /etc/postfix/sasl/smtpd.conf**

Añadir lo siguiente, y posteriormente reiniciar el servicio: 

- **pwcheck_method = saslauthd**

- **mech_list = plain login**

4. Configurar Gmail para permitir envío y recepción de los correos:

- Añadir o modificar el siguiente grupo dentro del archivo de bash:

**relayhost = [smtp.gmail.com]:587**

**smtp_use_tls = yes**

**smtp_sasl_auth_enable = yes**

**smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd**

**smtp_sasl_security_options = noanonymous**

4.1 Posteriormente se crea un archivo con credenciales 

**sudo nano /etc/postfix/sasl_passwd**

4.2 Se añade el correo y su respectiva contraseña de inicio.

**[smtp.gmail.com]:587 usuario@gmail.com:contraseña**

5.Luego para finalizar la configuración se realiza lo siguiente:

**sudo postmap /etc/postfix/sasl_passwd**

**sudo chmod 600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db**

- Se reinicia el servicio de Postfix y se prueba que funcione correctamente el servicio de envío:

**echo "Correo de prueba" | mail -s "Prueba Postfix" usuario@gmail.com**


> Para configurar Thunderbird

- Una vez se ingresa a la aplicación se introduce el nombre, correo y la constraseña asignada. Luego se configura el servidor de entrada (El IMAP) y el SMTP. Lo que permitirá enviar y recibir correos por via Postfix y Thunderbird.








