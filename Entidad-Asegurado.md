## Entidad Asegurado

**GET asegurado**

Todos los asegurados y las pólizas que corresponden a cada uno.

**GET asegurado/{id}**

El asegurado con el id indicado y una lista con las pólizas que posee.

```json
{ 
  "@id":1,
  "id":1,
  "nombre":"xxx xxxx",
  "direccion":"xxx 432",
  "edad":34,
  "polizas":[
    { 
      "@id":1,
      "id":1,
      "sumaAsegurada":500000,
      "pago":"Debito",
      "cobertura":{"id":1,"rama":"VIDA","nombre":"Vida Total"},
      "beneficiarios":[]
     }
   ]
}
```


**POST asegurado/add**

Agregar un asegurado, puede tener pólizas asociadas ( **no** recomendado ).

Ejemplo de parámetro que recibe desde el cliente.

```json
{
   "nombre": "Rocio Rosales",
   "direccion": "JJJ 101",
   "edad": "40"
}
```
	
**DELETE asegurado/{id}/update**

Modifica los datos de un asegurado, no utilizar para modificar las pólizas.

**DELETE asegurado/{id}/delete**

Elimina un asegurado y las polizas asociadas. (en cascada)