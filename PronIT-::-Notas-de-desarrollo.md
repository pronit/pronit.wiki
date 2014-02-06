# Sonata Admin

## Problema de compatibilidad con Symfony 2.4

SonataAdmin no es totalmente compatible con Symfony 2.4. Se comprobó que cuando se quiere validar un formulario anidado utilizando el option "cascade_validation" en el formulario padre, se produce un error dado que SonataAdmin intenta invocar al método "getChildren" que fue marcado deprecated en la versión 2.3 de Symfony y eliminado en la 2.4.

