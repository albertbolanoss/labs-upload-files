# Visión: labs-upload-files

## Problema

Cada sitio web corporativo que necesita recibir archivos de sus usuarios finales resuelve la subida por su cuenta: el equipo empieza de cero o copia código de otro proyecto sin poder verificar que cumple las buenas prácticas de seguridad.

Las validaciones que suelen implementarse, como revisar la extensión del nombre o el tipo que declara el navegador, son fáciles de engañar, porque ambos datos los controla quien envía el archivo.

- **Riesgo para la infraestructura:** archivos disfrazados, documentos que se expanden de forma desproporcionada al descomprimirse o subidas abusivas (muy grandes o muy lentas) pueden agotar o comprometer los servidores.
- **Riesgo para quien abre el archivo:** un documento puede llevar macros, código o referencias a recursos externos que se ejecutan o filtran información al abrirlo. Otras herramientas (visores, procesadores de texto, procesos automáticos de datos) y personas abren archivos que nadie validó.

## Para quién es

- **Desarrollador** (principal): integra la subida de documentos en un sitio web corporativo. Necesita hacerlo de forma más ágil y reusable, con la garantía de que se cumplen las buenas prácticas de seguridad, y a la vez ajustar a cada caso de uso los valores configurables de esas prácticas, como los tipos de documento aceptados, los tamaños máximos o los tiempos de subida.
- **Usuario final** (afectado): la persona a la que un sitio permite subir documentos, con el rol que ese sitio le dé (candidato, cliente, proveedor); la librería no conoce ese rol ni depende de él. Necesita que un documento legítimo se acepte y que, cuando uno se rechace, el sitio pueda mostrarle un motivo.
- **Quien abre un archivo aceptado** (afectado): las personas y herramientas (visores, procesadores de texto, procesos automáticos de datos) que abren los documentos guardados. Necesita que ningún archivo que abra traiga contenido activo, sin tener que validarlo.

Cuando la comodidad del desarrollador o del usuario final choca con la protección del servidor y de quien abre un archivo, gana la protección: ninguna parametrización desactiva una validación de seguridad, y un `.docm` legítimo se rechaza de todos modos.

## Alcance inicial

El alcance inicial cubre solo documentos de texto: PDF, DOCX y ODT. Son un caso de uso frecuente en sitios corporativos (hojas de vida, soportes, formularios) y sus riesgos más conocidos se pueden detectar analizando el propio archivo, sin depender de servicios externos.

Más adelante se considerarán otros tipos de archivo, como imágenes, hojas de cálculo o presentaciones, cada uno con las validaciones y los parámetros propios de su formato.

## Términos

- **Caso de uso**: cada vez que a un desarrollador le piden que un sitio web corporativo permita a sus usuarios finales subir documentos. Un mismo sitio puede tener más de uno; por ejemplo, uno para hojas de vida y otro para soportes.
- **Remitente**: quien envía un archivo a un sitio que usa la librería: un usuario final o cualquiera que se haga pasar por uno. Todo lo que el remitente controla (el contenido, el nombre, el tipo y el tamaño declarados, el ritmo de la subida) se considera no confiable.
- **Documento admitido**: archivo PDF (`.pdf`), Word (`.docx`) u OpenDocument Text (`.odt`, el formato de LibreOffice y otros procesadores de texto abiertos). Son los únicos tipos que se pueden aceptar en el alcance inicial.
- **Tipo real**: el tipo que se deduce del contenido del archivo, no de su nombre ni de lo que declara el remitente.
- **Contenido activo**: lo que se ejecuta o se carga por sí solo al abrir un documento: código ejecutable (como JavaScript), acciones automáticas o que ejecutan programas, macros, objetos incrustados de otras aplicaciones y recursos externos que se cargan solos (plantillas, imágenes o marcos remotos). Un hipervínculo que el lector debe pulsar no es contenido activo.
- **Validación de seguridad**: cada buena práctica de seguridad que se comprueba en un archivo, como verificar su tipo real, limitar su tamaño, controlar su nombre o rechazar el contenido activo. Todas vienen incorporadas: nadie tiene que definirlas, se aplican siempre en todos los casos de uso y ninguna se puede desactivar.
- **Parámetro**: valor configurable de una validación de seguridad, como el tamaño máximo de un PDF o la relación máxima de compresión de un DOCX. Todo valor que pueda variar entre casos de uso es un parámetro, y el desarrollador lo cambia sin modificar el código de la librería.
- **Parametrización**: el conjunto de parámetros que el desarrollador configura para un caso de uso, organizado según cada validación de seguridad y, cuando el valor depende del formato, según el tipo de documento:
  - **Tipo de archivo**: qué documentos admitidos acepta.
  - **Tamaño y tiempo**: el tamaño máximo de cada tipo, el tiempo máximo sin recibir datos y el tiempo total máximo de una subida.
  - **Descompresión** (DOCX y ODT): el número máximo de entradas, el tamaño máximo una vez descomprimido y la relación máxima de compresión.
  - **Análisis**: el tiempo y la memoria máximos para analizar un archivo.
  - **Almacenamiento**: el destino donde se guardan los archivos aceptados.
- **Huella criptográfica**: valor que se calcula a partir de los bytes exactos de un archivo y que cambia si cambia uno solo de ellos; permite comprobar después que el archivo no se modificó.

## Resultado deseado

Los desarrolladores reutilizan la misma librería en cada sitio para recibir documentos, sin partir desde cero: las buenas prácticas de seguridad ya vienen incorporadas y siempre se aplican, y cada caso de uso solo ajusta sus parámetros, sin modificar el código de la librería. Cada archivo aceptado es realmente del tipo que dice ser, no trae contenido activo, respeta la parametrización de su caso de uso y se guarda sin que su nombre ni su contenido puedan afectar al servidor.

## Qué deben poder hacer los usuarios

- **Desarrollador** puede incorporar la librería en su sitio para recibir documentos en un caso de uso, sin implementar desde cero ninguna validación de seguridad.
- **Desarrollador** puede configurar una parametrización propia para cada caso de uso de su sitio.
- **Desarrollador** puede cambiar cualquier parámetro sin modificar el código de la librería.
- **Desarrollador** sabe qué parámetro debe corregir cuando una parametrización no es válida; mientras tanto, ese caso de uso no acepta archivos.
- **Desarrollador** sabe, por cada archivo, si fue aceptado o rechazado.
- **Desarrollador** recibe, por cada archivo rechazado, un motivo estandarizado (por ejemplo, tipo no permitido, tamaño excedido o contenido activo) que le permite informar al usuario final sin exponer detalles internos.
- **Desarrollador** recibe, por cada archivo aceptado, un identificador, el nombre original normalizado y la huella criptográfica de su contenido.
- **Desarrollador** puede revisar el registro de cada archivo aceptado o rechazado en su sitio, con su resultado, su motivo y el caso de uso.

## Cómo sabremos que funciona

### Integración

- Un desarrollador integra la subida de documentos de un nuevo caso de uso sin implementar desde cero ninguna validación de seguridad. Por definir: número máximo de días para lograrlo.
- Un desarrollador incorpora la librería sin instalar ni operar servicios o infraestructura adicionales (antivirus, colas o almacenamiento en la nube): todas las validaciones se resuelven analizando el archivo dentro del propio sitio.

### Parametrización

- Un archivo de un tipo que la parametrización de su caso de uso no acepta se rechaza, aunque sea un documento admitido.
- Un archivo que supera el tamaño máximo configurado para su tipo se rechaza, aunque no supere el de otro tipo que el mismo caso de uso acepta.
- Si dos casos de uso del mismo sitio aceptan tipos o tamaños distintos, cada archivo se valida con la parametrización de su propio caso de uso.
- Cuando un desarrollador cambia un parámetro, sin modificar el código de la librería, las subidas siguientes de ese caso de uso se validan con el valor nuevo.
- Una parametrización que acepta un tipo que no es un documento admitido, o que tiene un límite negativo o ilimitado, no se aplica: su caso de uso no acepta ningún archivo y el desarrollador sabe qué parámetro corregir.
- Ninguna parametrización desactiva una validación de seguridad: con cualquier parametrización válida, un archivo con contenido activo, cifrado o cuyo tipo real no es un documento admitido se rechaza.

### Tipo de archivo

- Un archivo cuyo tipo real no es un documento admitido se rechaza, aunque su extensión sí lo sea (por ejemplo, un ejecutable renombrado a `.pdf`).
- Un archivo cuya extensión, tipo declarado por el remitente y tipo real no coinciden se rechaza.
- Un archivo que es válido como dos formatos a la vez (políglota, por ejemplo PDF y ZIP) se rechaza.
- Un `.docx` u `.odt` que no tiene la estructura completa de su formato se rechaza.
- Un documento cifrado o protegido con contraseña se rechaza, porque su contenido no se puede revisar.

### Tamaño y tiempo

- Un archivo que supera el tamaño máximo configurado se rechaza en cuanto lo excede, sin recibirlo completo, aunque el remitente declare un tamaño menor.
- Una subida que deja de enviar datos durante más del tiempo máximo configurado se interrumpe y se rechaza.
- Una subida que no termina dentro del tiempo total máximo configurado se interrumpe y se rechaza.

### Nombre del archivo

- Un archivo aceptado se guarda con un nombre generado que no depende del nombre original; el nombre original solo se conserva como dato.
- Dos subidas con el mismo nombre original generan dos archivos distintos; ninguna sobrescribe a otra.
- Ningún nombre original, por malicioso que sea (con rutas relativas o absolutas), hace que un archivo quede guardado fuera de su destino.
- Un archivo cuyo nombre original contiene caracteres de control o caracteres invisibles de formato (byte nulo, inversión de la dirección del texto, ancho cero) se rechaza.
- El nombre original se conserva normalizado: dos nombres que se ven iguales pero usan caracteres Unicode distintos quedan registrados igual.

### Contenido

- Un PDF con JavaScript, acciones automáticas o que ejecutan programas, o contenido ofuscado para esconderlos, se rechaza.
- Un `.docx` u `.odt` con macros, objetos incrustados de otras aplicaciones o recursos externos que se cargan solos se rechaza.
- Un documento con hipervínculos que el lector debe pulsar, y sin contenido activo, se acepta.
- Un `.docx` u `.odt` cuyo XML intenta cargar entidades externas (referencias a archivos o direcciones fuera del documento) se rechaza sin resolverlas.
- Un `.docx` u `.odt` que al descomprimirse supera los límites configurados de número de entradas, tamaño total o relación de compresión se rechaza, sin llegar a descomprimirlo por completo.
- Un `.docx` u `.odt` con entradas cuyas rutas salen del paquete, o con enlaces simbólicos, se rechaza.
- Un archivo cuyo análisis supera el tiempo o la memoria máximos configurados se rechaza, y las demás subidas siguen atendiéndose con normalidad.

### Rechazo por defecto

- Si una validación no puede completarse (por un error inesperado o un archivo que no se puede analizar), el archivo se rechaza.
- Un archivo solo queda disponible en su destino después de superar todas las validaciones; un archivo rechazado nunca queda disponible.

### Resultado y registro

- El motivo de cada rechazo pertenece a una lista estandarizada y no revela detalles internos (por ejemplo, rutas del servidor o mensajes de error del análisis).
- Dos archivos aceptados nunca reciben el mismo identificador.
- La huella criptográfica de un archivo aceptado corresponde exactamente a los bytes que se recibieron y guardaron.
- Cada archivo aceptado o rechazado queda registrado con su resultado, su motivo y el caso de uso.

## Restricciones

- Se entrega como una librería que cada sitio incorpora en su propio código, no como un servicio aparte que haya que desplegar y operar. Fuente: decisión del responsable del proyecto, diciembre de 2026.

## Fuera de alcance

- Descargar, reemplazar o eliminar archivos (más adelante: esta visión empieza por la subida).
- Analizar archivos con antivirus o ponerlos en cuarentena con estados (más adelante: requieren un servicio de antivirus y llevar el estado de cada archivo entre pasos; mientras tanto, ningún archivo queda disponible hasta superar todas las validaciones).
- Verificar la huella criptográfica de un archivo antes de cada uso (más adelante: llega con la descarga; el alcance inicial ya calcula y entrega la huella).
- Aplicar cuotas por usuario final, en número de archivos y bytes por periodo de tiempo (más adelante: requieren identificar al usuario final y llevar contadores entre subidas).
- Limpiar documentos reconstruyéndolos sin contenido activo (más adelante: el alcance inicial rechaza, no corrige).
- Aceptar `.doc`, `.docm` o `.rtf` (admiten macros u objetos incrustados en formatos más difíciles de revisar; el usuario final puede guardarlos como DOCX o PDF).
- Aceptar archivos de Pages de Apple, `.pages` (más adelante: su formato interno no está documentado públicamente, así que no se puede garantizar que no traiga contenido activo; Pages exporta a DOCX y PDF).
- Aceptar imágenes, SVG, CSV, hojas de cálculo, presentaciones o comprimidos genéricos (más adelante: las protecciones propias de esos formatos, como limitar píxeles, eliminar metadatos de ubicación, servir SVG de forma aislada o neutralizar fórmulas, llegarán con ellos).
- Activar o desactivar validaciones de seguridad (siempre se aplican todas; la parametrización solo ajusta sus valores).
- Definir reglas o revisar registros desde un punto central para todos los proyectos (las buenas prácticas ya vienen incorporadas; cada sitio configura su propia parametrización y revisa su propio registro).
- Proveer componentes de interfaz para el sitio web, como selectores de archivos o pantallas de carga; cada sitio construye su propia interfaz (más adelante: un componente reutilizable podría unificar la experiencia del usuario final, que hoy encuentra comportamientos distintos de un sitio a otro).
- Mostrar archivos o nombres al usuario final (el sitio que muestre el nombre original debe tratarlo como texto no confiable).
- Procesar o transformar el contenido de los archivos: reconocimiento de texto (OCR), extracción de datos, conversión de formatos, miniaturas o compresión (es responsabilidad de cada sitio que usa la librería).
- Funcionar como gestor documental: búsqueda, versionado de archivos, flujos de aprobación o metadatos de negocio.
- Autenticar o autorizar a usuarios finales (lo hace el sitio que usa la librería).
- Reemplazar las revisiones de seguridad del resto del sitio (la librería solo cubre la subida de documentos).

## Preguntas abiertas

- ¿Cada parámetro tiene un valor por defecto que se aplica si el desarrollador no lo configura, o debe configurarlos todos? Si hay valores por defecto, por definir cuáles (tamaño máximo por tipo, tiempos de subida, límites de descompresión y de análisis).
- ¿Hay valores máximos que ninguna parametrización puede superar (por ejemplo, de tamaño o de relación de compresión), o el desarrollador puede fijar cualquier valor válido?
- Cuando se corrige o se agrega una validación de seguridad, ¿cómo y en cuánto tiempo deben recibir el cambio los sitios que ya usan la librería?
- ¿Cuál es la lista de motivos de rechazo estandarizados y qué detalle adicional de cada rechazo queda solo en el registro?
- ¿Se conservan los archivos rechazados para analizarlos después, o se descartan? ¿Cuánto tiempo se conserva el registro?
- ¿Se rechazan los PDF con archivos adjuntos incrustados o con formularios?
- Por definir: número máximo de días para que un desarrollador integre la subida de documentos en un nuevo caso de uso.
