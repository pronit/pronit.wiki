# Discusiones

 * [Discusión - 0001 - **CERRADA**](/pronit/pronit/wiki/PronIT-::-Diseño-::-Discusiones-::-0001) - Relaciones N-M
 * [Discusión - 0002 - **ABIERTA**](/pronit/pronit/wiki/PronIT-::-Diseño-::-Discusiones-::-0002) - Modelo de regiones geográficas
 * [Discusión - 0003 - **ABIERTA**](/pronit/pronit/wiki/PronIT-::-Diseño-::-Discusiones-::-0003) - Modelo de operaciones parametrizables

## Esquema para generar una nueva discusión:

Si se desea agregar una nueva discusión a la wiki, se deben respetar las siguientes indicaciones:

### Plantilla

```
## Discusión CODIGO_DISCUSION

### Contexto

CONTEXTO_DE_LA_DISCUSION

### Propuesta

PROPUESTA_A_SER_DISCUTIDA

### Comentarios

COMENTARIOS_O_REPLICAS_DE_LA_DISCUSION

### Status de la discusión

STATUS_DE_LA_DISCUSION

```

### Leyenda de plantilla

#### CODIGO_DISCUSION

Valor numérico de 4 dígitos con ceros adelante. Ej. 0001, 0002, 0003...

#### STATUS_DE_LA_DISCUSION

Lista no numerada de los diferentes estados por los que pasa la discusión respetando el siguiente formato:

```
* [_FECHADISCUSION - HORA_DISCUSION_] - **ESTADO_DISCUSION** - NOMBRE_USUARIO
* [_FECHADISCUSION - HORA_DISCUSION_] - **ESTADO_DISCUSION** - NOMBRE_USUARIO
```

Ejemplo:

```
* [_10/01/2014 - 23:35_] - **ABIERTA** - gcaseres
* [_01/05/2014 - 20:17_] - **CERRADA: [CODIGO_DECISION]** - ldelia
```

Estados de discusión posibles:

 * `ABIERTA` - La discusión está en proceso de debate.
 * `CERRADA: [CODIGO_DECISION]` - El debate terminó y la decisión tomada se encuentra en el código especificado.


#### COMENTARIOS_O_REPLICAS_DE_LA_DISCUSION

La plantilla para comentarios es la siguiente:

```
#### ASUNTO_COMENTARIO - [_FECHA_COMENTARIO - HORA_COMENTARIO_] - NOMBRE_USUARIO

DETALLE_COMENTARIO

#### ASUNTO_COMENTARIO - [_FECHA_COMENTARIO - HORA_COMENTARIO_] - NOMBRE_USUARIO

DETALLE_COMENTARIO
```