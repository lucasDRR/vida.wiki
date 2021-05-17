Vida es una API Rest para seguros de personas ( vida, accidentes y retiro)

## URLs

## Entidad Poliza

**GET  poliza**

Retorna todas las pólizas sin indicar el asegurado al que corresponde.

**GET poliza/{id}**

Retorna la póliza con el id indicado

**GET poliza/aseg**

Todas las pólizas de un asegurado, el Asegurado se pasa como parámetro en el body.

Ejemplo del parámetro esperado:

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

**POST poliza/add**

Guarda una póliza asociandola a un asegurado. Se recomienda obtener antes las cobreturas y el asegurado al cual asociar la póliza.

Ejemplo del parámetro esperado:

```json
{
    "sumaAsegurada": 100000,
    "pago": "Debito",
    "cobertura": {
            "id": 6
    },
    "asegurado": {
        "id": 1
    }
}
```

**DELETE poliza/{id}/del**

Elimina la póliza con el id indicado. 

**DELETE poliza/del**

Elimina la póliza según la Poliza pasada como parámetro en el body.