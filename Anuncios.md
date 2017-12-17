# **Anuncios**
En este módulo podremos
* Crear un anuncio nuevo
* Modificar
* Borrar

## *Crear*
### *URL*
/apiv1/anuncios

### *Método para alta*
POST

Pasamos los parametros en el body en formato x-www-form-urlencoded para las altas.

### *Parámetros*
* nombre
* venta  (true o false)
* precio
* foto
* tags: (repetiremos la clave tag tantas veces como calificadores tengamos)

**Todos obligatorios**

## *Método para Consulta de anuncios*
GET  (Parámetros en la query)

### *Parámetros consulta*
* token (Obligatorio).
**Los demás opcionales**
* nombre  Nombre del articulo. Buscaremos por los que empiecen con las letras del nombre
* venta  (true o false)
* precio filtraremos por los siguientes criterios
   * 10-50 buscaremos anuncios que estén en este rango de precios.
   * 10- buscaremos anuncios que sobrepasen esta cantidad.
   *-50  buscaremos anuncios que no sobrepasen esta cantidad.
   * 50  buscaremos anuncios que tengan esta cantidad.
* tags pondremos los calificadores separados por comas.
* includeTotal true o false Nos devolverá el total de registros contenidos en la consulta, sin tener en cuenta la paginación.

** También permite paginación, ordenación y elección de campos a retornar**
* limit 
* skip
* sort
* fields


## *Método para Borrado de Anuncios*
DELETE  (Parámetros en la query)

### *Parámetros para el borrado*
* ':id' obligatorio con el id del registro del usuario en la BBDD.
* token (Obligatorio).

## *Método para la modificación de Anuncios*
PUT (Parámetros en la query)

### *Parámetros para la modificación*
* ':id' obligatorio con el id del registro del usuario en la BBDD.
* token (Obligatorio).

### *Observaciones*