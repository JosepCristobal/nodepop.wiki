### Características generales

Para el desarrollo de esta práctica y despliegue de la aplicación Nodepop, se ha creado una máquina específica para ello.
El proveedor escogido ha sido AWS y las características de la máquina son: Sistema operativo Ubuntu, con 8Gb de HD e IP pública para poder vincular dominios.
El servidor se ha actualizado a la última versión disponible y se han abierto sólo los puertos necesarios, a través del firewall, para poder dar el servicio. 
También se han securizado los accesos, instalando el software de jail2band. 
Así mismo se han securizado los programas que dan servicio, no enseñando según que información que nos muestra por defecto.
Para dar un plus de seguridad, se han instalado certificados de seguridad, para poder ofrecer todas las peticiones bajo páginas seguras https.

### Arquitectura del servicio.
 * Se utiliza Node como servidor de aplicaciones y utilizamos PM2 como gestor de procesos, para mantener el servicio siempre
   activo. Node se arranca siempre junto al S.O., al igual que Mongodb, Nginx y PM2.
 
* Se utiliza Nginx como proxy inverso, para recibir las peticiones http y https y derivarlas a Node.

* Los archivos estáticos de la aplicación, como imágenes, css, etc. son servidos por Nginx aunque pertenezcan al servidor 
  de aplicaciones de Node. Para poder distinguir los que pertenecen al servidor de aplicaciones, les hemos añadido una
  cabecera http con el valor X-Owner:JosepCristobal.
  Para poder realizar la prueba adjuntamos este link: 
     https://node.pepetrans.com/images/Anuncios/iPhone5S.jpg

### Software instalado
* S.O. Ubuntu
* Nginx como servidor de páginas estáticas y proxy inverso para servidor de aplicaciones.
* Node como servidor de aplicaciones.
* PM2 como gestor de procesos. Nos garantiza que la aplicación siempre esté operativa.
* MongoDB como Base de Datos.
* Jail2ban software de seguridad ante posibles intrusiones.
* NVM para el control de versiones a ejecutar de Node.
* Nodepop programa para la gestión de una tienda de artículos de segunda mano (API).
* Certboot para la gestión de certificados de seguridad.

### Accesos a la aplicación/API
 #### Páginas estáticas:
  * https://pepetrans.com
  * https://www.pepetrans.com
  * Ip pública : https://35.178.11.9
 
 #### Acceso API Nodepop
  * https://node.pepetrans.com

 #### Acceso a imagen estática de Node a través de Nginx
  * https://node.pepetrans.com/images/Anuncios/iPhone5S.jpg

Nota: Todas las peticiones http se redirigirán a https