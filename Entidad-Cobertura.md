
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

**PUT cobertura/{id}/update**

**DELETE cobertura/{id}/del**

**DELETE cobertura/delCover**