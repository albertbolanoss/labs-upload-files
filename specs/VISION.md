# Vision: labs-upload-triage

## Problem
Actualmente cada vez que se requiere gestionar archivos (subir, descargar, actualizar) desde un sitio web corporativo; no se cuenta con un mecanismo reusable, sin reinventar la rueda. Ademas que debe garantizar la aplicacion de politicas de seguridad globales y la parametrizacion especificas definida por el caso de uso que necesita los desarrollares.

## Who it is for
<!-- HINT: one bullet per role. "- **<role>** (primary): <their situation and need>". Never just "users". -->
- Desarrolladores: Inician desde cero o reutilizan codigo existen sin estar seguros si cumple las politicas de seguridad. Requieren ser mas agiles y cumplir las politicas de seguridad a la vez que pueden establecer parametrizacion para cada caso de uso en la gestion de archivos.
- Seguridad: No tienen control de los desarrollos realizados a las politicas de seguridad y deben chequearlo en vivo cuando han desplegado a los ambientes de prueba o produccion y algunas veces participan en los peer review pero es imposible hacerlos para todos los proyectos y equipos de la corporacion.
- Usuario final: quien utiliza las funcionalidades implementadas por los desarrolladores respecto a la gestion de archivos y quien experimentan variaciones cuando lo utilizan en un sitio u otro.

## Desired outcome
<!-- HINT: 1-2 sentences. What is different for the primary actor once this exists. -->
Los desarrollores podran ser mas agiles en la reutilizacion de gestion de archivos y garantizar el cumplimiento de las politicas de seguridad a la vez que lograr adionar las parametrizacion requeridad para cada caso de uso.

## What users must be able to do
<!-- HINT: one capability per bullet. "- <Actor> can <observable action or result> so that <benefit>." Include what happens when things go wrong. No technologies. -->
- Seguridad debe poder habilitar / deshabilitar las politicas que aplican a todos los proyectos.
- Desarrollo debe poder gestionar crear, editar, deshabilitar parametrizaciones especificas para un o varios casos de uso.
- Desarrollo debe poder habilitar / deshailitar parametrizaciones a ser aplicadas en cada parametrizacion.
- Desarrollo debe poder reusar la gestion de archivos especificando la parametrizacion que se aplica e integrarlo en su desrrollo.
- Sistema debe garantizar que se cumplan las politicas de seguridad y parametrizacion antes de proceder con la gestion del archivo.
- Sistema debe autorizar solo mediante acceso de un JWT Machine to Machine.


## How we will know it works
<!-- HINT: one bullet per check you could do from the outside. Unknown numbers: "TBD: <what is measured>". Every capability needs at least one. -->
El desarrollador puede reusar la gestion de archivos y se cumplen a cabalidad las policas de seguridad y parametrizacion antes de proceder con la operacion solitada (upload, delete, edit)

## Constraints

Debe usarse tecnologias Javascript y typescript con un framework de backend y base de datos PostgreSQL y en general tecnologias gratuitas o que pueda trabajar en ambiente de desarrollo.

## Non-goals

- No provee componentes de interfaz (widgets de carga, pantallas) para el sitio web; cada sitio construye su propia UI y consume el servicio (later: un componente de UI reutilizable podría unificar la experiencia del usuario final).
- No procesa ni transforma el contenido de los archivos (OCR, extracción de datos, conversión de formatos, miniaturas, compresión) (eso es responsabilidad de cada aplicación consumidora).
- No es un gestor documental: no ofrece búsqueda, versionado de archivos, flujos de aprobación ni metadatos de negocio (fuera del alcance de la gestión segura de archivos).
- No autentica ni autoriza usuarios finales; solo valida al sistema consumidor mediante JWT Machine to Machine (los permisos del usuario final los gestiona la aplicación que integra el servicio).
- No emite ni administra los JWT; los consume de un proveedor de identidad existente (la gestión de identidades no es parte de este servicio).
- No reemplaza las revisiones de seguridad del resto de la aplicación consumidora; solo garantiza las políticas sobre la gestión de archivos.

## Open questions

- ¿Puede una parametrización ser más permisiva que una política global de Seguridad (por ejemplo, un tamaño mayor), o solo más restrictiva? ¿Quién gana si hay conflicto?
- Cuando Seguridad habilita o deshabilita una política, ¿aplica solo a operaciones nuevas o también a archivos ya almacenados?
- Si Desarrollo edita una parametrización usada por varios casos de uso, ¿el cambio afecta a todos de inmediato o se necesita versionar las parametrizaciones?
- ¿El servicio almacena los archivos (y dónde) o solo valida y los entrega al almacenamiento de cada aplicación?
- ¿Cuál es el catálogo inicial de políticas de seguridad? (tipo real del archivo vs. extensión, tamaño máximo, análisis antivirus, nombres de archivo, cifrado, retención).
- ¿Cómo se asocia un sistema consumidor (su JWT) con las parametrizaciones que puede usar? ¿Un equipo puede usar la parametrización de otro?
- ¿Cómo se autentican Seguridad y Desarrollo para administrar políticas y parametrizaciones? ¿También vía JWT M2M o con otro mecanismo?
- ¿Quién puede descargar, editar o eliminar un archivo: solo el sistema que lo subió o cualquier sistema autorizado?
- ¿Qué información recibe el sistema consumidor (y el usuario final) cuando una operación se rechaza? ¿Se estandarizan los mensajes de error?
- ¿Seguridad necesita trazabilidad (quién cambió qué política, qué archivos fueron rechazados y por qué) para dejar de verificar en vivo?
- TBD: cómo se mide que los desarrolladores son "más ágiles" (por ejemplo, tiempo para integrar un nuevo caso de uso).