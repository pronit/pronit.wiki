## Discusión 0003

### Contexto

Uno de los aspectos mas importantes de PronIT es la parametrización. 
Si bien en muchos casos la parametrización consiste simplemente en la configuración de variables relacionadas con el contexto de una funcionalidad, existen casos donde la misma se hace mucho mas compleja.
Por ejemplo, que el usuario pueda definir la manera en que se calcula un impuesto sobre un documento implica una parametrización mucho mas compleja, dado que se tiene que especificar el comportamiento de una operación y no solamente los valores sobre los que se va a operar.
Está claro que el punto mas alto al que se puede llegar está relacionado con la posibilidad de implementar un lenguaje de scripting que permita al usuario definir el comportamiento de las operaciones programando.

### Propuesta

Se proponen dos alternativas:

1. Definir un modelo de clases capaz de permitir la personalización del comportamiento de una operación. Este modelo debería permitir especificar parámetros de entrada/salida, tipos de datos, y funciones atómicas que deberían poder invocar las operaciones.

2. Utilizar un lenguaje de scripting (puede ser el mismo PHP ejecutado en un sandbox).