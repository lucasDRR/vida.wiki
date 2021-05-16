Vida es una API Rest para seguros de personas ( vida, accidentes y retiro)

## URLs

## Entidad Poliza

**GET  poliza**

Retorna todas las pólizas sin indicar el asegurado al que corresponde.

**GET poliza/{id}**

Retorna la póliza con el id indicado

**GET poliza/aseg**

Todas las pólizas de un asegurado, el Asegurado se pasa como parámetro en el body.

**POST poliza/add**

Guarda una póliza asociandola a un asegurado. 

**DELETE poliza/{id}/del**

Elimina la póliza con el id indicado. 

**DELETE poliza/del**

Elimina la póliza según la Poliza pasada como parámetro en el body.
