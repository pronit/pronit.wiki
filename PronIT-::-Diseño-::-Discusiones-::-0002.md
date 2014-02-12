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

 
 
### Status de la discusión

* [_11/02/2014 - 20:00_] - **ABIERTA** - gcaseres