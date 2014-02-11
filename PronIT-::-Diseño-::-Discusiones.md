## Discusión 0001

### Contexto

El modelo de datos heredado de KZN utiliza en repetidas ocasiones un patrón de diseño a la hora de modelar en donde las relaciones 1-1 entre una entidad y otra se convierten en una relación N-M con una entidad intermedia que actúa de historial.

A modo de ejemplo: Sociedad --monedaLegal--> Moneda.

Este tipo de relación, en el modelo de datos está definida de la siguiente manera:

Sociedad --> MonedaLegal --> Moneda

Donde MonedaLegal, es una entidad intermedia con atributos (fechaDesde, fechaHasta) permitiendo así modelar la idea de que una Sociedad a través del tiempo fue contando con diferentes Monedas Legales. Por último se observa que la moneda legal vigente puede obtenerse a partir de las tuplas de MonedaLegal donde fechaHasta sea NULL.

### Propuesta

Se propone dejar de hacer uso de este patrón debido a que (en la mayoría de las situaciones) no parece necesario mantener un historial de asociaciones y se está generando un modelo demasiado complejo.

Dentro del ejemplo provisto, se puede observar que crear esta entidad intermedia, implica que luego aquellas otras entidades que requieran relacionarse con una MonedaLegal de una Sociedad tendrán una relación contra MonedaLegal y no contra Moneda. Esto permitiría que cuando la sociedad cambie su moneda, las entidades anteriores puedan seguir relacionadas con la moneda anterior (y realizar cálculos en base a ese valor "histórico").

Sin embargo, si la entidad intermedia no existiera, podría modelizarse el mismo concepto ya que las entidades quedarían relacionadas contra Moneda y el hecho que la sociedad haya modificado su moneda, no generaría ningún problema.