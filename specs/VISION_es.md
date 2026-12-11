# Visión: labs-upload-files

## Problema

Cada sitio web corporativo que necesita recibir archivos de sus usuarios finales resuelve la subida por su cuenta: el equipo empieza de cero o copia código de otro proyecto sin poder verificar que cumple las buenas prácticas de seguridad. Además, cada sitio construye su propia interfaz de subida, así que los usuarios finales encuentran comportamientos y mensajes distintos de un sitio a otro.

Las validaciones que suelen implementarse, como revisar la extensión del nombre o el tipo que declara el navegador, son fáciles de engañar, porque ambos datos los controla quien envía el archivo. Las comprobaciones que se hacen solo en el navegador son igual de fáciles de saltar.

- **Riesgo para la infraestructura:** archivos disfrazados, archivos que se expanden de forma desproporcionada al descomprimirse o decodificarse, o subidas abusivas (muy grandes, muy lentas o muy frecuentes) pueden agotar o comprometer los servidores.
- **Riesgo para quien abre el archivo:** un archivo puede llevar macros, código, fórmulas o referencias a recursos externos que se ejecutan o filtran información al abrirlo. Otras herramientas (visores, suites ofimáticas, navegadores, procesos automáticos de datos) y personas abren archivos que nadie validó.

## Para quién es

- **Desarrollador** (principal): integra la subida de archivos en un sitio web corporativo cuya interfaz está hecha con React y cuyo servidor corre en Node.js. Necesita hacerlo de forma más ágil y reusable, con la garantía de que se cumplen las buenas prácticas de seguridad, y a la vez ajustar a cada caso de uso los valores configurables de esas prácticas, como los tipos de archivo aceptados, los tamaños máximos, el tamaño del fragmento o los tiempos de subida.
- **Usuario final** (afectado): la persona a la que un sitio permite subir archivos, con el rol que ese sitio le dé (candidato, cliente, proveedor); la librería no conoce ese rol ni depende de él. Necesita que un archivo legítimo se acepte, saber pronto cuándo uno no se aceptará, seguir el avance de la subida y recibir un motivo comprensible cuando un archivo se rechace.
- **Quien abre un archivo aceptado** (afectado): las personas y herramientas (visores, suites ofimáticas, navegadores, procesos automáticos de datos) que abren los archivos guardados. Necesita que ningún archivo que abra traiga contenido activo, sin tener que validarlo.

Cuando la comodidad del desarrollador o del usuario final choca con la protección del servidor y de quien abre un archivo, gana la protección: ninguna parametrización desactiva una validación de seguridad ni supera los topes de la librería, y un `.docm` legítimo se rechaza de todos modos.

## Alcance

La librería cubre toda la vida de un archivo que los usuarios finales suben a un sitio web corporativo: seleccionarlo y enviarlo desde la interfaz del sitio, validarlo, guardarlo, entregarlo, reemplazarlo y eliminarlo.

Admite los siguientes tipos de archivo, agrupados en familias cuyos archivos se validan de la misma forma:

| Familia | Extensiones |
|---------|-------------|
| Imágenes | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp` |
| PDF | `.pdf` |
| Office Open XML | `.docx`, `.xlsx`, `.pptx` |
| OpenDocument | `.odt`, `.ods`, `.odp` |
| Texto plano | `.txt`, `.log` |
| Datos estructurados | `.csv`, `.tsv`, `.json`, `.xml` |
| Audio | `.mp3`, `.wav`, `.ogg`, `.m4a` |
| Video | `.mp4`, `.mov`, `.webm` |
| Comprimidos | `.zip` |

Cualquier otra extensión se rechaza; las que se evaluaron y se descartaron aparecen, con sus motivos, en Fuera de alcance. Esta visión fija el alcance completo; el orden en que se construyen las familias y las capacidades le corresponde al roadmap.

## Términos

- **Caso de uso**: cada vez que a un desarrollador le piden que un sitio web corporativo permita a sus usuarios finales subir archivos. Un mismo sitio puede tener más de uno; por ejemplo, uno para hojas de vida y otro para soportes.
- **Remitente**: quien envía un archivo a un sitio que usa la librería: un usuario final o cualquiera que se haga pasar por uno. Todo lo que el remitente controla (el contenido, el nombre, el tipo y el tamaño declarados, el ritmo de la subida y el propio navegador, componente incluido) se considera no confiable.
- **Componente**: la parte de la librería hecha en React que el sitio coloca en su interfaz. Le da al usuario final la experiencia de subida y los avisos tempranos, pero no decide nada: la parte de servidor vuelve a comprobarlo todo.
- **Parte de servidor**: la parte de la librería que corre en el servidor Node.js del sitio. Aplica todas las validaciones de seguridad y guarda, entrega, reemplaza y elimina los archivos.
- **Tipo admitido**: archivo con una de las extensiones listadas en Alcance. Son los únicos tipos que se pueden aceptar.
- **Familia**: grupo de tipos admitidos cuyos archivos se validan de la misma forma, como las imágenes o el audio.
- **Extensión**: el tipo que indica el nombre del archivo, leído según las buenas prácticas: solo cuenta la última extensión (`cv.pdf.exe` es un `.exe`), y no se distinguen mayúsculas de minúsculas.
- **Tipo real**: el tipo que se deduce del contenido del archivo según las buenas prácticas de seguridad (su firma y su estructura interna), nunca de su nombre ni de lo que declara el remitente.
- **Fragmento**: cada pieza en que se divide un archivo para enviarlo. La parte de servidor vuelve a unir las piezas y valida el archivo completo.
- **Contenido activo**: lo que se ejecuta o se carga por sí solo al abrir un archivo: código ejecutable (como JavaScript en un PDF), acciones automáticas o que ejecutan programas, macros, objetos incrustados de otras aplicaciones, recursos externos o conexiones de datos que se cargan solos (plantillas, imágenes, marcos o datos remotos) y, en los archivos CSV y TSV, que son datos planos, cualquier celda que una hoja de cálculo ejecutaría como fórmula. Un hipervínculo que el lector debe pulsar no es contenido activo, salvo que su dirección ejecute código (como `javascript:` o `data:`).
- **Validación de seguridad**: cada buena práctica de seguridad que se comprueba en un archivo, como verificar su tipo real, limitar su tamaño, controlar su nombre o rechazar el contenido activo. Todas vienen incorporadas: nadie tiene que definirlas, se aplican siempre en todos los casos de uso y ninguna se puede desactivar.
- **Parámetro**: valor configurable de una validación de seguridad, como el tamaño máximo de un PDF o la relación máxima de compresión de un comprimido. Todo valor que pueda variar entre casos de uso es un parámetro, y el desarrollador lo cambia sin modificar el código de la librería. Todo parámetro, salvo los tipos aceptados, tiene un valor por defecto seguro y recomendado, que se aplica cuando el desarrollador no lo configura. Además, todo límite tiene un tope fijado por la librería que ninguna parametrización puede superar.
- **Parametrización**: el conjunto de parámetros de un caso de uso. El desarrollador la define una sola vez; el componente solo la usa para avisar pronto, y la parte de servidor es la que la aplica. Se organiza según cada validación de seguridad y, cuando el valor depende del formato, según la familia o el tipo:
  - **Tipo de archivo**: qué tipos admitidos acepta. No tiene valor por defecto: mientras el desarrollador no los declare, el caso de uso no acepta archivos.
  - **Cantidad**: el número máximo de archivos por envío.
  - **Tamaño y tiempo**: el tamaño máximo de cada tipo, el tiempo máximo sin recibir datos y el tiempo total máximo de una subida.
  - **Fragmentos**: el tamaño del fragmento, si una subida interrumpida se reanuda donde quedó o empieza de nuevo (por defecto empieza de nuevo) y cuánto tiempo se conservan las partes de una subida interrumpida.
  - **Descompresión** (Office Open XML, OpenDocument y comprimidos): el número máximo de entradas, el tamaño máximo una vez descomprimido, la relación máxima de compresión y, en los comprimidos, la profundidad máxima de anidación.
  - **Dimensiones y duración** (imágenes, audio y video): el número máximo de píxeles y la duración máxima.
  - **Enlaces** (PDF): si un PDF puede tener enlaces que salen del documento, a direcciones web o de correo. Por defecto no puede; los enlaces a otras páginas del mismo documento no se ven afectados.
  - **Análisis**: el tiempo y la memoria máximos para analizar un archivo.
  - **Cuotas**: el número máximo de archivos y de bytes que un usuario final puede subir en un periodo. El sitio le indica a la parte de servidor quién es el usuario final; la librería no lo autentica.
  - **Almacenamiento**: el destino donde se guardan los archivos aceptados.
- **Huella criptográfica**: valor que se calcula a partir de los bytes exactos de un archivo y que cambia si cambia uno solo de ellos; permite comprobar después que el archivo no se modificó.

## Resultado deseado

Los desarrolladores reutilizan la misma librería en cada sitio con React y Node.js para recibir archivos, sin partir desde cero: colocan el componente en la interfaz y la parte de servidor en el servidor, las buenas prácticas de seguridad ya vienen incorporadas y siempre se aplican, y cada caso de uso solo declara sus tipos aceptados y ajusta los parámetros que difieren de los valores por defecto seguros, sin modificar el código de la librería. Los usuarios finales encuentran la misma experiencia de subida en todos los sitios. Cada archivo aceptado es realmente del tipo que indica su extensión, no trae contenido activo, respeta la parametrización de su caso de uso, se guarda tal como se recibió sin que su nombre ni su contenido puedan afectar al servidor, y solo se entrega mientras siga intacto.

## Qué deben poder hacer los usuarios

- **Desarrollador** puede incorporar la librería en su sitio, componente y parte de servidor, para recibir archivos en un caso de uso sin implementar desde cero ninguna validación de seguridad.
- **Desarrollador** puede configurar una parametrización propia para cada caso de uso de su sitio, declarando solo los tipos aceptados y los parámetros que difieren de los valores por defecto.
- **Desarrollador** puede cambiar cualquier parámetro sin modificar el código de la librería.
- **Desarrollador** puede adaptar la apariencia y los textos del componente a su sitio sin modificar el código de la librería.
- **Desarrollador** sabe qué parámetro debe corregir cuando una parametrización no es válida; mientras tanto, ese caso de uso no acepta archivos.
- **Desarrollador** sabe, por cada archivo, si fue aceptado o rechazado.
- **Desarrollador** recibe, por cada archivo rechazado, un motivo estandarizado (por ejemplo, tipo no permitido, tamaño excedido o contenido activo) que le permite informar al usuario final sin exponer detalles internos.
- **Desarrollador** recibe, por cada archivo aceptado, un identificador, el nombre original normalizado y la huella criptográfica de su contenido.
- **Desarrollador** puede entregar, reemplazar y eliminar un archivo aceptado mediante la parte de servidor, una vez que su sitio ha decidido quién puede hacerlo.
- **Desarrollador** puede revisar el registro de cada subida, entrega, reemplazo y eliminación en su sitio, con su resultado, su motivo y el caso de uso.
- **Usuario final** puede seleccionar uno o varios archivos, arrastrándolos y soltándolos o con un selector de archivos, y enviarlos.
- **Usuario final** recibe un aviso antes de enviar un archivo cuya extensión o tamaño el caso de uso no acepta.
- **Usuario final** puede seguir el avance de cada subida y cancelarla.
- **Usuario final** puede reanudar una subida interrumpida donde quedó, cuando el caso de uso lo permite.
- **Usuario final** recibe, por cada archivo rechazado, un motivo que puede entender.

## Cómo sabremos que funciona

### Integración

- Un desarrollador integra la subida de archivos de un nuevo caso de uso sin implementar desde cero ninguna validación de seguridad. Por definir: número máximo de días para lograrlo.
- Un desarrollador incorpora la librería sin instalar ni operar servicios o infraestructura adicionales (antivirus, colas o almacenamiento en la nube): todas las validaciones se resuelven analizando el archivo dentro del propio sitio.
- Un caso de uso que solo declara sus tipos aceptados funciona, con el valor por defecto seguro de cada uno de los demás parámetros.

### Componente y parte de servidor

- Un archivo enviado directamente al servidor, sin pasar por el componente, se valida exactamente igual que uno enviado con él.
- Nada de lo que envía el remitente, ni siquiera un componente modificado, cambia la parametrización que aplica la parte de servidor.
- El componente avisa de un archivo cuya extensión o tamaño su caso de uso no acepta antes de enviarlo, usando la misma parametrización que aplica la parte de servidor.
- El componente muestra los nombres originales solo como texto plano: un nombre que contiene HTML o código se muestra literalmente y nunca se ejecuta.
- El desarrollador cambia la apariencia y los textos del componente sin modificar el código de la librería.

### Parametrización

- Un archivo de un tipo que la parametrización de su caso de uso no acepta se rechaza, aunque sea un tipo admitido.
- Un archivo que supera el tamaño máximo configurado para su tipo se rechaza, aunque no supere el de otro tipo que el mismo caso de uso acepta.
- Si dos casos de uso del mismo sitio aceptan tipos o tamaños distintos, cada archivo se valida con la parametrización de su propio caso de uso.
- Cuando un desarrollador cambia un parámetro, sin modificar el código de la librería, las subidas siguientes de ese caso de uso se validan con el valor nuevo.
- Un caso de uso que no declara sus tipos aceptados no acepta ningún archivo, y el desarrollador sabe que debe declararlos.
- Una parametrización que acepta un tipo que no es admitido, o que tiene un valor negativo, ilimitado o por encima de su tope, no se aplica: su caso de uso no acepta ningún archivo y el desarrollador sabe qué parámetro corregir.
- Ninguna parametrización desactiva una validación de seguridad: con cualquier parametrización válida, un archivo con contenido activo, cifrado o cuyo tipo real no es un tipo admitido se rechaza.

### Tipo de archivo

- Un archivo cuyo tipo real no coincide con su extensión se rechaza (por ejemplo, un ejecutable renombrado a `.pdf` o una imagen PNG renombrada a `.jpg`).
- Un archivo sin extensión se rechaza, y solo se revisa la extensión que cuenta: `cv.pdf.exe` se trata como un `.exe`.
- El tipo que declara el remitente nunca decide si un archivo se acepta.
- Un archivo que es válido como dos formatos sin relación a la vez (políglota, como un PDF que también es un ZIP o una imagen con un comprimido añadido al final) se rechaza. Un formato construido sobre otro no es políglota: un DOCX es un paquete ZIP y un archivo CSV también es texto plano.
- Un archivo que no tiene la estructura completa y válida de su formato se rechaza (por ejemplo, una imagen truncada o un DOCX al que le faltan partes obligatorias).
- Un archivo de texto plano o de datos estructurados que contiene datos binarios, caracteres de control distintos de tabuladores y saltos de línea, o texto en una codificación que no se acepta, se rechaza.
- Un archivo JSON, XML, CSV o TSV cuyo contenido no es válido en su formato se rechaza.
- Un archivo cifrado o protegido con contraseña, o un comprimido con una entrada cifrada, se rechaza, porque su contenido no se puede revisar.

### Tamaño y tiempo

- Un archivo que supera el tamaño máximo configurado se rechaza en cuanto lo excede, sin recibirlo completo, aunque el remitente declare un tamaño menor.
- Una subida que deja de enviar datos durante más del tiempo máximo configurado se interrumpe y se rechaza.
- Una subida que no termina dentro del tiempo total máximo configurado se interrumpe y se rechaza.
- Un envío con más archivos que el máximo configurado se rechaza.
- Una imagen o un video cuyo número de píxeles supera el máximo configurado se rechaza sin llegar a decodificarlo por completo.
- Un archivo de audio o de video que dura más que el máximo configurado se rechaza.

### Subida por fragmentos

- Un archivo enviado por fragmentos se valida completo: solo se acepta después de que han llegado todos sus fragmentos y el archivo completo ha superado todas las validaciones.
- Un fragmento más grande que el tamaño de fragmento configurado se rechaza.
- Con el valor por defecto, una subida interrumpida no deja nada en el servidor y empieza de nuevo.
- Cuando el caso de uso permite reanudar, una subida interrumpida continúa donde quedó hasta que se agota el tiempo configurado; después, sus partes se descartan.
- Nadie, salvo el remitente que inició una subida, puede continuarla ni leer sus partes.

### Nombre del archivo

- Un archivo aceptado se guarda con un nombre generado que no depende del nombre original; el nombre original solo se conserva como dato.
- Dos subidas con el mismo nombre original generan dos archivos distintos; ninguna sobrescribe a otra.
- Ningún nombre original, por malicioso que sea (con rutas relativas o absolutas), hace que un archivo quede guardado fuera de su destino.
- Un archivo cuyo nombre original contiene caracteres de control o caracteres invisibles de formato (byte nulo, inversión de la dirección del texto, ancho cero) se rechaza.
- El nombre original se conserva normalizado: dos nombres que se ven iguales pero usan caracteres Unicode distintos quedan registrados igual.

### Contenido

- La librería nunca modifica un archivo: los bytes guardados son exactamente los bytes recibidos. Un archivo con contenido activo se rechaza, no se corrige.
- Un PDF con JavaScript, acciones automáticas o que ejecutan programas, o contenido ofuscado para esconderlos, se rechaza.
- Un PDF con un enlace a una dirección web o de correo se rechaza, salvo que la parametrización de su caso de uso acepte enlaces; una dirección escrita como texto plano no es un enlace.
- Aunque su caso de uso acepte enlaces, un PDF con un enlace a otro archivo o a una ubicación de red se rechaza.
- Un archivo Office Open XML u OpenDocument con macros, objetos incrustados de otras aplicaciones, o recursos externos o conexiones de datos que se cargan solos se rechaza.
- Un archivo CSV o TSV con una celda que una hoja de cálculo ejecutaría como fórmula se rechaza; un número simple como `-5` no es una fórmula.
- Un archivo cuyo XML intenta cargar entidades externas (referencias a archivos o direcciones fuera del archivo), o cuyas entidades se expanden de forma desproporcionada, se rechaza sin resolverlas.
- Un archivo con un enlace cuya dirección ejecuta código, como `javascript:`, se rechaza, aunque el lector deba pulsarlo.
- Fuera de los PDF, un archivo con hipervínculos que el lector debe pulsar, y sin contenido activo, se acepta.
- Un archivo cuyo análisis supera el tiempo o la memoria máximos configurados se rechaza, y las demás subidas siguen atendiéndose con normalidad.

### Contenido comprimido

- Un archivo Office Open XML, OpenDocument o comprimido que al descomprimirse supera los límites configurados de número de entradas, tamaño total o relación de compresión se rechaza, sin llegar a descomprimirlo por completo.
- Un archivo Office Open XML, OpenDocument o comprimido con entradas cuyas rutas salen del paquete, o con enlaces simbólicos, se rechaza.
- Un comprimido solo se acepta si cada archivo que contiene es de un tipo que su caso de uso acepta y supera las validaciones de ese tipo.
- Un comprimido anidado a más profundidad que la máxima configurada se rechaza.

### Cuotas

- Cuando un usuario final alcanza el máximo configurado de archivos o de bytes de un periodo en un caso de uso, sus subidas siguientes en ese caso de uso se rechazan hasta que termina el periodo.
- Las cuotas se cuentan por usuario final según lo identifica el sitio; la librería no autentica a los usuarios finales.

### Entrega, reemplazo y eliminación

- Un archivo solo se entrega después de comprobar que su huella criptográfica sigue coincidiendo con sus bytes guardados; si no coincide, no se entrega y el evento queda registrado.
- Un archivo entregado se envía con su tipo real y como descarga, para que el navegador nunca lo ejecute como parte del sitio (por ejemplo, un archivo XML no puede ejecutar código en el contexto del sitio).
- Un archivo de reemplazo se valida con la parametrización de su caso de uso, como cualquier subida; el archivo anterior sigue disponible hasta que el nuevo se acepta, y si el nuevo se rechaza, el anterior se conserva.
- Un archivo eliminado ya no se puede entregar ni reemplazar.

### Rechazo por defecto

- Si una validación no puede completarse (por un error inesperado o un archivo que no se puede analizar), el archivo se rechaza.
- Un archivo solo queda disponible en su destino después de superar todas las validaciones; un archivo rechazado, un fragmento o una subida incompleta nunca quedan disponibles.

### Resultado y registro

- El motivo de cada rechazo pertenece a una lista estandarizada y no revela detalles internos (por ejemplo, rutas del servidor o mensajes de error del análisis).
- Dos archivos aceptados nunca reciben el mismo identificador.
- La huella criptográfica de un archivo aceptado corresponde exactamente a los bytes que se recibieron y guardaron.
- Cada subida, entrega, reemplazo y eliminación queda registrado con su resultado, su motivo, el caso de uso y, cuando el sitio lo identifica, el usuario final.

## Restricciones

- Se entrega como una librería que cada sitio incorpora en su propio código, no como un servicio aparte que haya que desplegar y operar. Fuente: decisión del responsable del proyecto, diciembre de 2026.
- Se reutiliza en la interfaz de cada sitio como un componente de React. Fuente: requisito impuesto al proyecto, diciembre de 2026.
- Su parte de servidor corre en el servidor Node.js de cada sitio. Fuente: decisión del responsable del proyecto, diciembre de 2026.

## Fuera de alcance

- Analizar archivos con antivirus o ponerlos en cuarentena con estados (requieren un servicio de antivirus, en contra de no instalar infraestructura adicional; mientras tanto, ningún archivo queda disponible hasta superar todas las validaciones).
- Modificar archivos: eliminar metadatos (incluida la ubicación de fotos y videos), neutralizar fórmulas, recodificar o reconstruir documentos sin contenido activo (la librería rechaza, no corrige; el sitio que necesite eliminar los metadatos de ubicación lo hace por su cuenta).
- Aceptar cualquier extensión fuera de los tipos admitidos, como `.docm`, `.xlsm`, `.pptm`, `.pages`, `.html`, `.js` o `.exe`.
- Aceptar estas extensiones, que se evaluaron y se descartaron:
  - `.md` y `.svg`: se convierten en HTML o se ejecutan en un navegador, con scripts, enlaces `javascript:` y recursos remotos; aceptarlos de forma segura dejaría solo texto plano (Markdown) o rechazaría casi todos los archivos reales (SVG).
  - `.sql`, `.yaml` y `.yml`: código o configuración que un programa ejecuta o convierte en objetos; la librería solo puede garantizar que son texto, y los usuarios finales de un sitio corporativo no los necesitan.
  - `.doc`, `.xls`, `.ppt` y `.rtf`: el vehículo habitual de macros, campos DDE y objetos incrustados, en formatos binarios o permisivos cuya revisión completa cuesta más de lo que aportan; las suites ofimáticas actuales guardan DOCX, XLSX, PPTX o PDF.
  - `.tif`, `.tiff`, `.bmp` y `.avif`: TIFF permite esconder datos en cualquier parte del archivo y casi ningún navegador lo muestra, BMP no tiene uso actual y AVIF todavía es poco común y complejo; JPG y PNG los reemplazan.
  - `.aac` y `.flac`: AAC es una secuencia de tramas sin contenedor (M4A lleva el mismo audio en un contenedor que se puede validar), y FLAC es música sin pérdida, sin uso corporativo, que admite bloques de datos arbitrarios.
  - `.mkv` y `.avi`: casi nada los produce en un contexto corporativo; MKV permite adjuntar archivos de cualquier tipo dentro del video, y AVI admite decenas de códecs antiguos.
  - `.rar`, `.7z`, `.tar`, `.gz` y `.tar.gz`: leer RAR y 7z exige el código de sus fabricantes, y su compresión sólida y sus nombres cifrados impiden revisarlos dentro de los límites; TAR y GZIP traen enlaces, dispositivos y un contenido que solo se conoce después de descomprimirlo. El usuario final puede enviar un ZIP.
- Garantizar que un archivo que supera todas las validaciones no pueda aprovechar un fallo desconocido del programa que lo abre (solo reconstruir el archivo o un antivirus reducen más ese riesgo, y ambos están fuera de alcance).
- Activar o desactivar validaciones de seguridad (siempre se aplican todas; la parametrización solo ajusta sus valores dentro de sus topes).
- Definir reglas o revisar registros desde un punto central para todos los proyectos (las buenas prácticas ya vienen incorporadas; cada sitio configura su propia parametrización y revisa su propio registro).
- Interfaces que no están hechas con React y servidores que no corren en Node.js.
- Mostrar el contenido de los archivos al usuario final, como vistas previas (el componente solo muestra los nombres, como texto plano; el sitio que muestre el nombre original en otro lugar debe tratarlo como texto no confiable).
- Procesar o transformar el contenido de los archivos: reconocimiento de texto (OCR), extracción de datos, conversión de formatos, miniaturas o compresión (es responsabilidad de cada sitio que usa la librería).
- Funcionar como gestor documental: búsqueda, versionado de archivos, flujos de aprobación o metadatos de negocio.
- Autenticar o autorizar a usuarios finales (lo hace el sitio: decide quién puede subir, descargar, reemplazar o eliminar, y le indica a la librería quién es el usuario final).
- Reemplazar las revisiones de seguridad del resto del sitio (la librería solo cubre la subida de archivos y su entrega, reemplazo y eliminación).

## Preguntas abiertas

- ¿Cuál es el valor por defecto y el tope de cada parámetro (tamaños por tipo, tiempos, tamaño del fragmento, tiempo de conservación de las subidas interrumpidas, descompresión, dimensiones y duración, análisis y cuotas)?
- Cuando se corrige o se agrega una validación de seguridad, ¿cómo y en cuánto tiempo deben recibir el cambio los sitios que ya usan la librería?
- ¿Cuál es la lista de motivos de rechazo estandarizados y qué detalle adicional de cada rechazo queda solo en el registro?
- ¿Se conservan los archivos rechazados para analizarlos después, o se descartan? ¿Cuánto tiempo se conserva el registro?
- ¿Se rechazan los PDF con archivos adjuntos incrustados o con formularios, o sus adjuntos se revisan como los archivos dentro de un comprimido?
- ¿El parámetro de enlaces también debe aplicarse a los archivos Office Open XML y OpenDocument, que también pueden tener enlaces?
- ¿Qué codificaciones de texto se aceptan en los archivos de texto plano y de datos estructurados: solo UTF-8, o también otras comunes en las exportaciones de hojas de cálculo?
- ¿Cómo se aplican las cuotas en un caso de uso donde los usuarios finales suben archivos sin identificarse, como un formulario público?
- ¿Un archivo reemplazado conserva su identificador o recibe uno nuevo?
- ¿El componente también permite al usuario final descargar, reemplazar o eliminar sus archivos, o cada sitio lo hace con sus propias pantallas?
- ¿En qué idiomas vienen los textos del componente y qué nivel de accesibilidad debe cumplir?
- Por definir: número máximo de días para que un desarrollador integre la subida de archivos en un nuevo caso de uso.
