## Discusión 0002

### Contexto

Luego de la última charla con Patricio Arana se visualizó la necesidad de tener un mecanismo genérico y práctico para modelar la información relacionada con las divisiones territoriales.

Si bien en el contexto de la Provincia de Buenos Aires es común hablar de Pais->Provincia->Partido->Localidad, en otras provincias el concepto de Partido se denomina Departamento y en otros paises como España, entre País y Provincia existe la Comunidad Autónoma.

### Propuesta

Se propone un modelo en forma de árbol. Los nodos del árbol se denominan _Divisiones administrativas_ y la descripción de la división (país, provincia, comunidad autónoma, departamento) está dada por el _Nivel_.

![Modelo](http://yuml.me/8126a7a5)

Si bien este modelo es genérico, se propone solo a modo de inicio de la discusión ya que puede tener algunos problemas:

 * No es posible expresar que una Entidad solo puede asociarse con un Nivel de división administrativa específico. Es decir si una entidad solo puede asociarse con una provincia, con este modelo solo es posible asociarla con algo de tipo DivisionAdministrativa y la validación habría que hacerla por comportamiento.


### Comentarios

#### Primer análisis - [_11/02/2014 - 20:00_] - gcaseres

El primer análisis que se hizo muestra que hace falta contemplar también el siguiente punto:

 * Cada nivel administrativo maneja información distinta y la estructura de datos correspondiente a cada nivel debería estar bien definida.


#### Segundo análisis - [_13/02/2014 - 17:00_] - gcaseres

Luego de varias iteraciones se resolvió lo siguiente:

 * El problema de las diferentes estructuras de datos según el nivel de división administrativa se resuelve generando Bundles específicos para cada País. (Bundles de localización). 

 * Se propone que el core tenga una clase "DivisionAdministrativa" de la cual pueden heredar las divisiones administrativas definidas en los Bundles de localización.

 * Se entiende por "DivisionAdministrativa" a todas aquellas divisiones administrativas que contiene un País. Por este motivo, la clase "Pais" corresponde también al core.

 Hasta el momento se propone el siguiene boceto de modelo:

![Modelo](http://yuml.me/87d99c57)


 Notar que las clases concretas que heredan de DivisionAdministrativa (DivAdmin) deberán estar definidas en el Bundle específico de la localización.

 Es importante destacar que el método `getNivel` de DivAdmin es abstracto y que debe ser implementado por las diferentes divisiones adminsitrativas definidas en los bundles de localización. Se espera entonces que cada clase correspondiente a cada división administrativa es capaz de devolver el nivel en que se encuentra en la jerarquía de divisiones de cada localización (país).

#### Tercer análisis - [_13/02/2014 - 17:00_] - gcaseres

Se realizó el análisis de un modelo basado en metadatos para simplificar y generalizar cuestiones relacionadas con la definición de estructuras de datos específicas por regionalización o parametrización por parte del usuario.

Se define hasta el momento un esquema de metadatos especificado en: **TODO: Definir link**.

Para este caso específico toma como base el concepto de División Administrativa, sin embargo la localización de cada estructura de datos queda definida en forma de datos, y no en forma de clases especificadas por nuevos Bundles.

El principal motivo de esta decisión tiene que ver con inconvenientes relacionados con ver los Bundles como componentes "pluggables". La definición estándar de Symfony para los Bundles, ve a los mismos como módulos dependientes entre sí que no pueden ser agregados o quitados sin tener un impacto sobre el sistema.

Si bien el acceso/consulta de los metadatos es mas complejo que el acceso a propiedades comunes de un objeto, esta solución es mucho mas genérica y estas complejidades pueden ser encapsuladas según corresponda.

### Status de la discusión

* [_11/02/2014 - 20:00_] - **ABIERTA** - gcaseres
* [_13/02/2014 - 18:00_] - **CERRADA: [[0002](/pronit/pronit/wiki/PronIT-::-Diseño-::-Decisiones-::-0002)]** - gcaseres
* [_25/03/2014 - 13:00_] - **ABIERTA** - gcaseres