## Entidad Asegurado

**GET asegurado**

Todos los asegurados y las pólizas que corresponden a cada uno.

**GET asegurado/{id}**

El asegurado segun el id indicado y sus polizas.

**POST asegurado/add**

Agregar un asegurado, puede o no tener polizas asociadas.
	
**DELETE asegurado/{id}/update**

Modifica los datos de un asegurado, no utilizar para modificar las pólizas.

**DELETE asegurado/{id}/delete**

Elimina un asegurado y las polizas asociadas. (en cascada)