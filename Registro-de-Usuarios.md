# **Registro**
* En este módulo podremos crear un usuario nuevo
* Modificar
* Borrar

## *Crear*
### *URL*
/apiv1/usuarios

### *Método*
POST

### *Parámetros*
* name
* clave
* email

**Todos obligatorios**

### *Observaciones*
* No se admiten usuarios duplicados en su cuenta de email.
* Existe validación del formato en el correo electrónico.
* Pasamos los parametros en el body en formato x-www-form-urlencoded.
