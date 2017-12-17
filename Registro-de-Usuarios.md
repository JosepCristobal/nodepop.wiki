# **Registro**
* En este módulo podremos crear un usuario nuevo
* Modificar
* Borrar

## *Crear*
### *URL*
/apiv1/usuarios

### *Método para alta*
POST

### *Parámetros*
* name
* clave
* email

**Todos obligatorios**

## *Método para Consulta de usuarios*
GET  (Parámetros en la query)

### *Parámetros consulta*
* token (Obligatorio).
**Los demás opcionales**
* name
* clave
* email

**Permite paginación, ordenación y elección de campos a retornar**
* limit 
* skip
* sort
* fields
## *Método para Borrado de usuarios*
DELETE  (Parámetros en la query)

### *Parámetros para el borrado*
* ':id' obligatorio con el id del registro del usuario en la BBDD.
* token (Obligatorio).



### *Observaciones*
* No se admiten usuarios duplicados en su cuenta de email.
* Existe validación del formato en el correo electrónico.
* Pasamos los parametros en el body en formato x-www-form-urlencoded para las altas.