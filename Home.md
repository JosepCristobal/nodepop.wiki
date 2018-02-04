#  **API Nodepop**
La API desarrollada en este proyecto, dará servicio a una app de venta de artículos de segunda mano, llamada Nodepop.
Con esta API se puede comunicar con la app versión iOS y versión Android.

## **Versión Actual**

0.0.1 Inicial estable

## **Características principales del app**

La pantalla principal de la app mostrará una lista de anuncios y permitirá buscar y poner filtros por varios criterios,   por ello, en el API se han provisto de lo métodos necesarios para poder cumplir con estos requisitos.
Cada anuncio mostrará los siguientes datos:
* Nombre del artículo.
* Si el artículo se vende o se busca.
* Precio. Precio del artículo si es una oferta de venta. Precio que está dispuesto a pagar un solicitante que busca.
* Foto del artículo. Sólo se permite una foto por artículo.
* Tags del artículo. Un artículo podrá ser catalogado con uno o varios de estos cuatro tags: work, lifestyle, motor y mobile

## **Características principales del API**
* Sólo podrán acceder usuarios previamente registrados a través de un token previamente facilitado en la validación de usuarios.
* El API proporciona servicios de registro de usuarios.
* Las claves de usuario se guardarán de forma encriptada en la BBDD.
* El API permite la creación, búsqueda con diferente filtros y paginación de los anuncios.
* Se ha incorporado una característica de modificación y borrado de anuncios.
* Tambien se ha incorporado el borrado de usuarios, no la modificación.
* En la esta versión los lenguajes soportados son el inglés con alguna notación en español.
* Los tags identifications para las búsquedas, sólo estarán en inglés.

## **Acceso al API**
* Todos los accesos se realizarán a través de http y sobre el puerto 3000 (http://localhost:3000).
* Todos los datos se recibirán en formato JSON
* El API aceptará, según lo módulos, métodos GET, POST, PUT y DELETE

## **Autenticación y seguridad**
* La autenticación se realizará con JSON Web Token (jwtAuth).
* La encriptación del password en la base de datos se ha realizado con bcrypt. La encriptación no es reversible.

## **Rendimiento**
* Se da la posibilidad de arrancar el servidor en modo lustre, pudiendo arrancar tantas instancias como cores tengamos en nuestro servidor. 
* Para arrancar en modo cluster con múltiples instancias: $npm cluster.

## **Servicios proporcionados**
* [Usuarios (registro, consulta, borrado).](https://github.com/JosepCristobal/nodepop/wiki/Registro-de-Usuarios)
* [Autenticación (email y clave)](https://github.com/JosepCristobal/nodepop/wiki/Autenticación)
* [Anuncios (consulta personalizada y paginada, modificación y baja).](https://github.com/JosepCristobal/nodepop/wiki/Anuncios)
* [Lista de Tags existentes.](https://github.com/JosepCristobal/nodepop/wiki/TAGs)
* [Servidor práctica DevOps](https://github.com/JosepCristobal/nodepop/wiki/Servidor-para-DevOps)