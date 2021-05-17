
**GET cobertura**

Retorna una lista con todas las coberturas disponibles.

**GET cobertura/{id}**

Retorna la cobertura con el id indicado.

Ejemplo de respuesta: 

```json
{
    "id": 1,
    "rama": "VIDA",
    "nombre": "Vida Total"
}
```

**GET  cobertura/rama/{rama}**

Retorna una lista con todas las coberturas de una rama determinada. Ramas disponibles: Vida, AP (accidentes personales) y Retiro.
Si el parámetro pasado no corresponde a una rama existente retorna una lista vacia ( temporalmente ).

Ejemplo de URL:

 ` ../cobertura/rama/vida` 

**GET  cobertura/rama**

Retorna una lista con las coberturas de una rama determinada, la rama se pasa como parámetro en la consulta.
Si el parámetro pasado no corresponde a una rama existente retorna una lista vacia ( temporalmente ).

Ejemplo de consulta: 

` ../cobertura/rama?rama=vida` 


**POST cobertura/add**

Agregar una nueva cobertura, una cobertura incluye una rama y un nombre comercial.

Ejemplo de parámetro esperado:

```json
{
    "rama": "RETIRO",
    "nombre": "Retiro Joven"
}
```
Respuesta: 

```json
{
    "id": 7,
    "rama": "RETIRO",
    "nombre": "Retiro Joven"
}
```


**PUT cobertura/{id}/update**

Modificar la rama o el nombre de una cobertura, retorna el objeto con los datos modificados. Espera un parámetro en el body con la siguiente estructura: 

```json
{
    "id": 7,
    "rama": "RETIRO",
    "nombre": "Retiro Joven"
}
```
También se espera el *id* de la cobertura a modificar en la URL.


**DELETE cobertura/{id}/del**

Borra la cobertura que tiene el *id* indicado en la URL. Utilizar si antes se recuperaron las coberturas existentes.

**DELETE cobertura/delCover**

Borra la cobertura en base a el parámetro pasado en el body. 

Ejemplo de parámetro esperado: 

```json
{
    "id": 1,
    "rama": "VIDA",
    "nombre": "Vida Temporal"
}