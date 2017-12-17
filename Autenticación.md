# **Autenticación**

* Hacer login en el sistema para poder obtener un "token" que nos permita utilizar el API en todos los ámbitos que lo requiera.

### *URL*
/apiv1/authenticate

### *Método para alta*
POST

### *Parámetros*
En el body en formato x-www-form-urlencoded
* clave
* email

**Todos obligatorios**

### * Ejemplo de respuesta que recibimos*

{
    "success": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNWEzNjQ3YmIxNTMzNGRlYjgzNzEzZTFiIiwiaWF0IjoxNTEzNTUyMzE3LCJleHAiOjE1MTM3MjUxMTd9.sKoHqJwP4tfZAJGiqK5BNGXF6eoJzt15FXiEtKJ44TQ"
}

### *Observaciones*