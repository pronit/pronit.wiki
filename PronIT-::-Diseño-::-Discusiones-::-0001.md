## Discusión 0001

### Contexto

El modelo de datos heredado de KZN utiliza en repetidas ocasiones un patrón de diseño a la hora de modelar en donde las relaciones 1-1 entre una entidad y otra se convierten en una relación N-M con una entidad intermedia que actúa de historial.

A modo de ejemplo: Sociedad --monedaLegal--> Moneda.

Este tipo de relación, en el modelo de datos está definida de la siguiente manera:

Sociedad --> MonedaLegal --> Moneda

Donde MonedaLegal, es una entidad intermedia con atributos (fechaDesde, fechaHasta) permitiendo así modelar la idea de que una Sociedad a través del tiempo fue contando con diferentes Monedas Legales. Por último se observa que la moneda legal vigente puede obtenerse a partir de las tuplas de MonedaLegal donde fechaHasta sea NULL.

### Propuesta

Se propone dejar de hacer uso de este patrón debido a que (en la mayoría de las situaciones) no parece necesario mantener un historial de asociaciones y se está generando un modelo demasiado complejo.

Dentro del ejemplo provisto, se puede observar que crear esta entidad intermedia, implica que luego aquellas otras entidades (de ahora en más entidades del contexto) que requieran relacionarse con una MonedaLegal de una Sociedad tendrán una relación contra MonedaLegal y no contra Moneda. Esto permitiría que cuando la sociedad cambie su moneda, las entidades anteriores puedan seguir relacionadas con la moneda anterior (y realizar cálculos en base a ese valor "histórico").

Sin embargo, si la entidad intermedia no existiera, podría modelizarse el mismo concepto ya que las entidades quedarían relacionadas contra Moneda y el hecho que la sociedad haya modificado su moneda, no generaría ningún problema.

Está claro, que el patrón heredado de KZN expresa dos cosas que el mecanismo propuesto no expresa:
 - Valores históricos
 - La entidad del contexto solo puede relacionarse con la moneda legal asociada a la sociedad.

El primer ítem es simple de comprender y se debe tener en cuenta solo en los casos que por una cuestión funcional se requiera expresar el concepto de historial.

El segundo ítem no parece ser importante, la entidad del contexto puede estar relacionada con la Sociedad y la Moneda (de manera redundante al menos temporalmente hasta que la moneda deje de ser la vigente para esa sociedad).

La validación de que la Moneda sea la Moneda Legal Vigente de la Sociedad se puede hacer por comportamiento e incluso se podría tomar directamente de la Sociedad para evitar errores (hablando siempre de modelo y no de interfaz gráfica).

### Comentarios

### Status de la discusión

* [_11/02/2014 - 16:43_] - **ABIERTA** - gcaseres
* [_13/02/2014 - 18:00_] - **CERRADA: [[0001](/pronit/pronit/wiki/PronIT-::-Diseño-::-Decisiones-::-0001)]** - gcaseres
