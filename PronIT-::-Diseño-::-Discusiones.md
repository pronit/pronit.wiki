# Discusión 0001

## Contexto
El modelo de datos heredado de KZN utiliza en repetidas ocasiones un patrón de diseño a la hora de modelar en donde las relaciones 1-1 entre una entidad y otra se convierten en una relación N-M con una entidad intermedia que actúa de historial.

A modo de ejemplo: Sociedad --monedaLegal--> Moneda.

Este tipo de relación, en el modelo de datos está definida de la siguiente manera:

Sociedad --> MonedaLegal --> Moneda

Donde MonedaLegal, es una entidad intermedia con atributos (fechaDesde, fechaHasta) permitiendo así modelar la idea de que una Sociedad a través del tiempo fue contando con diferentes Monedas Legales. Por último se observa que la moneda legal vigente puede obtenerse a partir de las tuplas de MonedaLegal donde fechaHasta sea NULL.

## Propuesta
