Vida es una API Rest para seguros de personas ( vida, accidentes y retiro)

## URLs

## Entidad Poliza

**GET  poliza**

Retorna todas las pólizas sin indicar el asegurado al que corresponde.

**GET poliza/{id}**

Retorna la póliza con el id indicado

**GET poliza/aseg**

Todas las pólizas de un asegurado, el Asegurado se pasa como parámetro en el body (solo es necesario que este el *id* pero si esta completo también funciona correctamente.

Ejemplo de parámetro esperado desde el cliente:

```json
{
    "id": 1,
    "nombre": "xxxxx xxxx",
    "direccion": "xxxx 432",
    "edad": 34
}
```
Respuesta:

```json
[
    {
        "@id": 1,
        "id": 1,
        "sumaAsegurada": 500000,
        "pago": "Debito",
        "cobertura": {
            "id": 1,
            "rama": "VIDA",
            "nombre": "Vida Total"
        },
        "beneficiarios": []
    }
]
```

**GET poliza/asegurado**

Retorna una lista con la información básica de cada póliza de un asegurado, espera como parametro un objeto Asegurado ( solo el id debe ser válido ). En la respuesta no está la lista de beneficiarios y solo trae el nombre de la cobertura. 

```json
[
    {
        "cobertura": {
            "nombre": "Vida Ahorro"
        },
        "sumaAsegurada": 900000,
        "pago": "debito",
        "inicioVigencia": "2018-03-12",
        "cuota": 500.0,
        "id": 2
    },
    {
        "cobertura": {
            "nombre": "Deportistas"
        },
        "sumaAsegurada": 1000000,
        "pago": "debito",
        "inicioVigencia": "2020-04-12",
        "cuota": 600.0,
        "id": 4
    }
]
```



**POST poliza/add**

Guarda una póliza asociandola a un asegurado. Se recomienda obtener antes las cobreturas disponible y el asegurado al cual se quiere asociar la nueva póliza.

Ejemplo de parámetro esperado:

```json
{
    "sumaAsegurada": 980000,
    "pago": "debito",
    "inicioVigencia": "2020-03-12",
    "cuota": 480.0,
    "cobertura": {
        "id": 6
    },
    "asegurado": {
        "id": 1
    }
}
```
Respuesta:

```json
{
    "@id": 1,
    "id": 6,
    "sumaAsegurada": 980000,
    "pago": "debito",
    "inicioVigencia": "2020-03-12",
    "cuota": 480.0,
    "cobertura": {
        "id": 6,
        "rama": null,
        "nombre": null
    },
    "beneficiarios": null
}
```
Los **null** solo se muestran en la respuesta, en la base de datos se guardan los valores correspondientes. Para ver los valores reales hacer un consulta nueva (GET).

**DELETE poliza/{id}/del**

Elimina la póliza con el id indicado, también se eliminan los beneficiarios asociados a la poliza. 

**DELETE poliza/del**

Elimina la póliza y los beneficiarios de la misma. Se pasa la Poliza que se desea borrar como parámetro desde el cliente. 