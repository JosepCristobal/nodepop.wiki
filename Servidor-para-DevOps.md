### Características generales

Para el desarrollo de esta práctica y despliegue de la aplicación Nodepop, se ha creado una máquina específica para ello.
El proveedor escogido ha sido AWS y las características de la máquina son: Sistema operativo Ubuntu, con 8Gb de HD e IP pública para poder vincular dominios.
El servidor se ha actualizado a la última versión disponible y se han abierto sólo los puertos necesarios, a través del firewall, para poder dar el servicio. También se han securizado los accesos, instalando el software de jail2band. Así mismo
se han securizado los programas que dan servicio, no enseñando según que información que nos muestra por defecto.
Para dar un plus de seguridad, se han instalado certificados de seguridad, para poder ofrecer todas las peticiones bajo páginas seguras https.

### Software instalado
* S.O. Ubuntu
* Nginx como servidor de páginas estáticas y proxy inverso para servidor de aplicaciones.
* Node como servidor de aplicaciones.
* PM2 como gestor de procesos. Nos garantiza que la aplicación siempre esté operativa.
* MongoDB como Base de Datos.
* Jail2ban software de seguridad ante posibles intrusiones.


https://node.pepetrans.com/images/Anuncios/iPhone5S.jpg