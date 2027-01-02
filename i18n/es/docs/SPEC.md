# Cuaderno del garaje — Especificación

Esta especificación describe la forma terminada del Cuaderno del garaje. Explica cómo es la pantalla, cómo se reciben las fotos, cómo se determina el vehículo, cómo se cuenta el mantenimiento y cómo se dan los avisos. Las normas se escriben como acuerdos del tipo «se hace así». Se acompañan de su razón y de ejemplos buenos y ejemplos malos. El Muse de la persona usuaria debe hacerlo de modo que coincida con esta forma terminada y, al terminar, compararlo con las pantallas de referencia y corregirlo.

El nombre en los nueve idiomas es el siguiente: en japonés, 愛車手帳; en inglés, Garage Notebook; en alemán, Garagen-Notizbuch; en español, Cuaderno del garaje; en francés, Carnet du garage; en italiano, Quaderno del garage; en coreano, 차고 수첩; en caracteres simplificados, 车库手帐; y en caracteres tradicionales, 車庫手帳.

La frase de presentación «Al calcular el consumo de combustible en cada repostaje, se crea la motivación para seguir llevando el registro» se escribe solo en los textos de publicación. No se escribe dentro de la pantalla. La pantalla debe ser fácil de ver, sin explicar de más, y pensarse de forma sencilla.

## 1. Forma general

- Las motocicletas y los coches se usan con una misma forma. Los escúteres también entran en esa misma forma. No se separa una versión para coches y otra para motocicletas.
- Se pueden registrar varios vehículos. Cada pantalla muestra un solo vehículo y se cambia de uno a otro con pestañas. Si los vehículos aumentan y ya no caben en las pestañas, se puede pasar a una forma de selección, pero se mantiene un vehículo por pantalla.
- Los colores de base de la pantalla son el crudo y el verde. Solo el color de acento de cada vehículo se puede ajustar al color del fabricante o al color de la carrocería. No se tiñe toda la pantalla con el color del fabricante. El acento se aplica solo a las partes de acento, como la marca de la pestaña, la línea bajo el kilometraje y el botón de las fotos. Al registrar el vehículo, se puede elegir su color.
- La pantalla debe transmitir el sentido con títulos, cifras y fotos. No se alinean textos explicativos en la pantalla.
- Las cifras y las barras se hacen solo a partir de registros reales. No se ponen instrumentos que solo se mueven en apariencia ni indicaciones que no coincidan con los registros.

Ejemplo bueno: un solo vehículo aparece en grande en cada pantalla, con el kilometraje, el consumo más reciente, el consumo medio y el próximo mantenimiento en fila, y debajo, siempre en el mismo sitio, el botón de las fotos.
Ejemplo malo: todos los vehículos aparecen pequeños en una misma pantalla, hay mucho texto explicativo y el botón de las fotos cambia de sitio según el vehículo.

## 2. Composición de la pantalla

En la pantalla de cada vehículo se muestra lo siguiente:

- Las pestañas de los vehículos y la entrada de registro «＋Vehículo».
- El nombre del vehículo, su tipo (coche, motocicleta o escúter), si es nuevo o de segunda mano y la fecha de registro.
- El kilometraje en grande y, debajo, la línea del color de acento.
- El consumo más reciente, el consumo medio y el próximo mantenimiento (el nombre de la pieza y cuántos kilómetros o cuántos días faltan; si ya ha pasado, cuántos kilómetros o cuántos días lleva pasado).
- El número de repostajes, la cantidad total, el importe total y la fecha del último repostaje.
- Las piezas cuyo plazo ha vencido se muestran con una banda de un color llamativo. Se muestran el nombre de la pieza, la distancia o los días que lleva pasado y el valor orientativo.
- La lista de mantenimiento. En cada pieza se muestran la distancia o los meses que quedan, si es provisional o confirmado y, si ya ha pasado, que así es.
- Debajo se coloca un botón grande para las fotos. Su texto es de la forma «Foto del recibo y del cuentakilómetros» y se coloca en el mismo sitio en la pantalla de cualquier vehículo.
- En la parte superior derecha de la pantalla se coloca un botón «Ajustes». La selección de idioma se coloca solo dentro de la pantalla de ajustes, no en la parte superior de la pantalla. El ajuste de idioma es uno solo.

La lista de registros de repostaje y la lista de registros de mantenimiento también se pueden ver desde la pantalla del mismo vehículo. Los registros se pueden corregir y eliminar. Un repostaje que no llena el depósito se puede marcar como tal, y su cantidad se traslada al siguiente repostaje con el depósito lleno para calcular el consumo.

## 3. Entrada de fotos

Las fotos se pueden registrar desde la pantalla del espacio o desde el chat. En ambos casos entran en el mismo registro.

La entrada de fotos de la pantalla sigue este flujo:

1. Al principio solo se muestran «Hacer una foto» y «Elegir una foto». Los campos de abajo aparecen cuando se conoce el resultado de la lectura.
2. Si una foto es del cuentakilómetros o del recibo, se comprueba aquí al ver la foto. No se hace elegir a la persona usuaria.
3. Se puede entregar primero cualquiera de las dos. No se impone un orden.
4. Si primero se lee el cuentakilómetros, se muestra «Solo falta la foto del recibo de cuando echaste gasolina». Si primero se lee el recibo, se muestra «Solo falta la foto del cuentakilómetros».
5. Cuando están las dos, se muestran los campos con el resultado de la lectura. Los campos son la fecha del repostaje, el kilometraje, la cantidad repostada, el importe, el precio por unidad, el tipo de repostaje (si se llenó el depósito o no) y las notas. Solo se rellena lo que se ha podido leer, en una forma que se pueda corregir.
6. Aunque solo haya una foto, desde «Registrar solo con esto» se puede mostrar en los campos lo que se ha podido leer y registrarlo.
7. Si se pulsa «Vale» solo con una foto del cuentakilómetros, no convertirla en un registro de repostaje. Preguntar «¿Mantenimiento?» y después qué se ha hecho. Guardar el mantenimiento descrito como registro de mantenimiento junto con el kilometraje y la fecha. Por ejemplo, la presión de los neumáticos delantero y trasero en kilopascales, o que se cambió el aceite del motor, tal como se describa; si se puede identificar la pieza, usarlo para reiniciar su cuenta. Nunca mezclarlo con los registros de repostaje.
8. Donde la lectura no ofrece seguridad, no se decide por cuenta propia: se vuelve a preguntar. Aunque falle la lectura de una de las fotos, se conserva el valor de la otra.

Antes de enviar una foto, reducirla hasta que su lado largo mida como máximo 1280 píxeles. Leer las fotos de una en una. Intentar la reducción de dos maneras distintas. Si ambas fallan, no enviar la foto original, que es grande; mostrar en ese mismo momento una indicación para poder seguir con el registro escribiendo los valores a mano. Aunque una foto falle, conservar los valores leídos de la otra. Las fotos del recibo y del cuentakilómetros se leen, se registran y después se desechan; no se guardan. Solo quedan los datos: la fecha, el kilometraje, la cantidad, el importe, el precio por unidad, si se llenó el depósito o no, las notas y el mantenimiento realizado. Esto es porque, si las fotos se guardaran, al abrir la pantalla se cargarían todas y el arranque se volvería lento.

Cuando una foto llega por el chat, se sigue el mismo flujo: se comprueba si es del cuentakilómetros o del recibo, se pide la que falta y, cuando están las dos, se confirma y se registra.

Ejemplo bueno: con solo entregar dos fotos, se determina el vehículo, aparece el consumo y el aviso de mantenimiento sale en la pantalla de ese vehículo.
Ejemplo malo: desde el principio hay campos de selección de «foto del recibo» y «foto del cuentakilómetros», todos los campos de entrada están vacíos a la vista y la persona usuaria se encarga de clasificar y de introducir los datos.

## 4. Determinación del vehículo

Cuando por una foto se conoce el kilometraje, se determina de qué vehículo se trata. Las señales, de más fuerte a más débil, son estas:

1. La cercanía al kilometraje del registro anterior y lo razonable del aumento.
2. El tamaño de la cantidad repostada. En una motocicleta es pequeña; en un coche, grande.
3. El aspecto del cuentakilómetros.

Si las señales coinciden, se registra en ese vehículo sin preguntar, se calcula el consumo, se cambia a la pantalla de ese vehículo y se muestra el aviso de mantenimiento. Solo se pregunta cuando hay ambigüedad, por ejemplo cuando hay dos coches con kilometrajes cercanos o cuando la foto no se puede leer.

Si no hay ningún vehículo que encaje, se pregunta si es un vehículo nuevo. Si lo es, se pregunta su nombre y se pasa al registro. Lo mismo se hace cuando el modelo de la foto es distinto de los ya registrados.

Cuando la última cifra del cuentakilómetros está a medio girar o no se puede leer, se considera que es un 5. Cuando se puede leer, se usa la cifra leída. Como el consumo y los avisos de mantenimiento no cambian por la última cifra, no se decide sin seguridad.

## 5. Registro del vehículo e investigación del modelo

Al registrarlo, una vez preguntado el modelo, primero se investiga qué tiene ese modelo, qué no tiene y cuándo hay que cambiar cada cosa. Este es el núcleo del registro.

- Primero se consulta el manual de instrucciones del fabricante. Si no se encuentra, se comprueba a partir de la venta de piezas y de los registros de mantenimiento.
- Las piezas que no se pueden confirmar no se dan por existentes: se dejan como provisionales o se pregunta a la persona usuaria. No se aplican tal cual las cifras de otro año u otra generación.
- La lista investigada se muestra a la persona usuaria y se le pregunta «Si hay algo que no necesitas, dímelo. Si quieres añadir algo, también lo añado, así que dímelo»; se corrige y, una vez confirmada, se empieza. La lista sigue creciendo a partir de los registros de mantenimiento; la primera lista no es la forma terminada.
- Cuando no se puede determinar el modelo, las piezas se pueden configurar a mano. No se detiene todo porque no se haya podido determinar.
- Al registrarlo, se puede elegir el color de acento de ese vehículo (el color del fabricante o el color de la carrocería).

Una foto del permiso de circulación puede servir como punto de partida para el registro. Solo se leen el modelo, el año y la variante; el nombre, la dirección, el número de bastidor, el número de matrícula y otros datos parecidos no se guardan. La foto en sí tampoco se guarda.

Ejemplo bueno: se pregunta el modelo, se investiga y se muestra la lista diciendo «Este modelo no tiene filtro de aceite. Tiene dos filtros de aire», se pregunta qué sobra y qué se quiere añadir, y se confirma.
Ejemplo malo: se aplica la misma lista de piezas a todos los modelos y se cuenta el momento de cambio incluso de piezas que no existen.

## 6. Manera de contar el mantenimiento (confirmado y provisional)

El estado del mantenimiento solo puede ser «confirmado» o «provisional».

- Confirmado: se conocen la fecha y el kilometraje del mantenimiento anterior.
- Provisional: no se conocen, y se cuenta desde el momento del registro.

En un vehículo nuevo, todas las piezas se cuentan como confirmadas desde el momento de la entrega. En uno de segunda mano, se empieza a contar como provisional desde el momento del registro. No se trata como si el mantenimiento se acabara de hacer. La cuenta empieza siempre por detrás. No se hace una forma en la que, si no se hace el mantenimiento, no salga ningún aviso aunque pasen decenas de miles de kilómetros.

- Para lo provisional, cuando se acerca el momento, se pide confirmación con tiempo. Si se recibe un registro de mantenimiento o una foto, solo esa pieza pasa a confirmada.
- Si algo provisional sigue así y pasa de verdad el momento del cambio, se da la alerta en serio. No se deja pasar en silencio.
- Para lo confirmado también se avisa cuando se acerca el momento y se avisa con fuerza cuando ya ha pasado. Cuanto mayor es la distancia pasada, más fuertes son las palabras.
- Al introducir un registro de mantenimiento, se pide una foto del cuentakilómetros de ese momento. Así, las piezas provisionales de un vehículo de segunda mano van pasando a confirmadas con cada registro.
- El momento del cambio se decide por lo que llegue antes: la distancia o el periodo.

Algunos ejemplos de piezas son los siguientes. Las comunes a coches y motocicletas son el aceite del motor, el filtro de aceite, el líquido refrigerante, el líquido de frenos, el filtro de aire, la bujía de encendido, los neumáticos y la batería. Las propias del coche son el aceite de la caja de cambios, el filtro del habitáculo y el aceite del diferencial, entre otras. Las propias de la motocicleta son la cadena y la correa de transmisión, entre otras. Según el modelo cambian las que hay, las que no hay y los momentos de cambio. Se decide con la investigación del capítulo 5.

Los neumáticos se guardan separados en delanteros y traseros, porque en un escúter el trasero se gasta antes y en un coche se cambian de posición. Se decide por el dibujo que queda, los años de uso y la distancia. Una foto de la semana y el año de fabricación del flanco del neumático y del dibujo resulta útil. La comprobación de la presión de los neumáticos se recuerda en el momento del repostaje, porque la presión baja cada mes y también afecta al consumo.

## 7. Avisos al chat principal

Cuando llega el momento, se avisa no solo en la pantalla, sino también en el chat principal.

- Los avisos se hacen despertando el trabajo desde el lado del servidor del espacio en el momento de la operación. Se decide en el mismo momento en que cambia un registro: al añadir un registro de repostaje, al añadir un registro de mantenimiento, al registrar un vehículo, cuando al leer una foto se conoce el kilometraje, y en casos parecidos.
- Hay tres etapas de aviso: cuando se acerca el momento (a 500 kilómetros o menos del valor orientativo, o a 30 días o menos), cuando el momento ya ha pasado y la alerta en serio cuando algo provisional sigue así y el momento ya ha pasado.
- Para lo provisional, cuando se acerca el momento, se avisa como una petición de confirmación. Si no llega ningún registro y pasa de verdad el momento del cambio, se da la alerta en serio.
- Con el mismo vehículo, la misma pieza, la misma etapa y el mismo valor orientativo, no se avisa una y otra vez. El registro de lo ya avisado se guarda en el lado del servidor y con eso se decide. Cuando entra un registro de mantenimiento y el valor orientativo pasa al siguiente, con el nuevo valor se vuelve a avisar.
- El destino del aviso es el chat principal de esa persona. No se construye fijando el identificador de una persona concreta. Se guarda como configuración o se pasa el destino al trabajo que se despierta.
- El texto del aviso incluye el nombre del vehículo, el nombre de la pieza, cuántos kilómetros o cuántos días faltan (o, si ya ha pasado, cuántos kilómetros o cuántos días lleva pasado) y si es provisional o confirmado. No se usan abreviaturas. Los nombres de las piezas se muestran con palabras habituales.
- Para las piezas cuyo momento se decide por fecha, además de avisar en el momento de la operación de que se acerca, el trabajo despertado prepara también un aviso para el día orientativo, de modo que se pueda avisar ese día. No se convierte en una ronda de comprobación.

Ejemplo bueno: se avisa una vez «El aceite del motor de tu escúter lleva 120 kilómetros pasado el momento del cambio. El valor orientativo era de 12.000 kilómetros» y no se repite hasta que cambie la etapa.
Ejemplo malo: enviar el mismo aviso cada vez que se abre la pantalla, o recogerlo con una ronda de comprobación según la hora.

## 8. Idiomas, unidades y moneda

- Los nombres de las piezas se muestran con las palabras habituales de cada país. En español son filtro de aire, filtro de aceite, filtro del habitáculo, bujía de encendido, líquido de frenos, líquido refrigerante, batería, cadena y correa de transmisión. No se sustituyen por expresiones inventadas. No se usan abreviaturas.
- La unidad de distancia (kilómetros o millas) y la unidad de cantidad (litros o galones) se pueden cambiar por separado. La moneda también se puede cambiar. Las distancias guardadas se mantienen en kilómetros y las cantidades guardadas en litros, y se cambian al mostrarlas. Cuando la pantalla muestra millas o galones, los valores leídos de las fotos, los valores introducidos a mano y los valores corregidos a mano (el kilometraje, la cantidad de combustible y la distancia del momento de cambio de una pieza) se reciben como valores en la unidad que se está mostrando, se convierten a kilómetros y litros y entonces se guardan. Un número en la unidad mostrada nunca se guarda tal cual como kilómetros o litros. Cada campo de entrada muestra la unidad que se está usando. Cuando la unidad escrita en una foto o la unidad del cuentakilómetros difiere de la mostrada, la conversión se hace desde esa unidad. Cuando no se conoce la unidad, el valor se recibe como valor en la unidad mostrada.
- Un importe se guarda con cada registro, junto con la moneda que estaba elegida cuando se introdujo ese registro. El importe y el precio por unidad de un registro nuevo se guardan como importes en la moneda elegida en el momento de introducirlos. Cambiar el ajuste de moneda no convierte los importes ni los precios por unidad de los registros que ya existen; se muestran en la moneda en la que se registraron. Nunca se cambia el símbolo manteniendo el mismo número. Los totales se muestran por separado para cada moneda, y nunca se suman importes de monedas distintas.
- La manera de expresar el consumo es un elemento de la pantalla de ajustes y se elige entre kilómetros por litro, litros cada 100 kilómetros y millas por galón. Si queda una selección de antes de la actualización, esa selección se conserva y no se borra. Si no hay ninguna selección, el primer valor es millas por galón cuando la unidad de distancia es millas y la unidad de cantidad es galones; litros cada 100 kilómetros cuando las unidades son kilómetros y litros y el país es un país europeo, China, Canadá, Australia o Nueva Zelanda; y kilómetros por litro en los demás casos. Cambiar las unidades de distancia y de cantidad no cambia por sí solo la manera elegida de expresar el consumo.
- Todo lo que se muestra en la pantalla (títulos, botones, configuración, nombres de las piezas, la lista de piezas y las notas de la lectura de las fotos) se muestra en el idioma elegido, y cuando se cambia el idioma, todo cambia. La selección de idioma se coloca solo dentro de la pantalla de ajustes, no en la parte superior de la pantalla. El ajuste de idioma es uno solo. El orden de los elementos de la pantalla de ajustes es idioma, unidad de distancia, unidad de cantidad, manera de expresar el consumo, moneda, actualización automática, «Buscar actualizaciones» y mostrar la versión. No se muestra en la pantalla ningún elemento para copiar información de diagnóstico ni ningún elemento de ajuste para detener los avisos automáticos de error.

## 9. Registros y cálculos

- Un registro de repostaje guarda la fecha, el kilometraje, la cantidad, el importe, el precio por unidad, si se llenó el depósito o no y las notas. No incluye las fotos del recibo y del cuentakilómetros: una vez leída y registrada, la foto se desecha y no se guarda, y solo quedan estos datos.
- El consumo se calcula en los tramos entre repostajes con el depósito lleno. La cantidad de un repostaje que no llena el depósito se traslada al siguiente repostaje con el depósito lleno.
- Un registro de mantenimiento guarda la fecha, el kilometraje, el contenido y el importe. No incluye una foto del cuentakilómetros ni nada parecido: una vez leída y registrada, la foto se desecha y no se guarda. Un registro que indica una pieza hace confirmado el aviso de esa pieza y vuelve a contar desde ese registro. Solo cuando ya existe un registro de mantenimiento con el mismo vehículo, fecha, kilometraje, contenido, importe y moneda se muestra el registro existente y se pregunta si se añade otro. El contenido solo se considera el mismo cuando el texto es exactamente el mismo después de quitar los espacios del principio y del final; las diferencias de notación o de redacción no se consideran el mismo contenido. Solo se añade si la persona usuaria elige añadirlo. Si se detiene, no se añade y tampoco se vuelve a contar el momento del mantenimiento. Se conserva una manera de introducir dos veces el mismo mantenimiento a propósito.
- En el historial no se muestran fotos, y tampoco hay ninguna entrada para añadir una foto a un registro después. Cuando una actualización lleva una instalación existente a esta forma, se borran las fotos que ya estuvieran guardadas dentro. Los registros en sí no se borran.
- Los registros se pueden corregir y eliminar. Al eliminar un vehículo, antes de borrarlo se muestra de forma clara que también desaparecen los registros de ese vehículo.

## 10. Manera de construirlo y confirmación por etapas

La manera de avanzar del Muse de la persona usuaria es la siguiente:

1. Leer los documentos.
2. Explicar a la persona usuaria qué hace la herramienta, con palabras que entienda.
3. Hacer las preguntas de la instalación (idioma y país, modelo del vehículo, si es nuevo o de segunda mano y el kilometraje actual) y recibir sus respuestas.
4. Investigar el modelo, mostrarle la lista, preguntarle qué sobra y qué quiere añadir, y confirmarla.
5. Construirlo confirmando cada etapa.
6. Al terminar, compararlo con las pantallas de referencia incluidas y corregir las diferencias.
7. Contar a la persona usuaria qué se ha construido y qué se ha corregido.

## 11. Sobre las pantallas de referencia

Las pantallas de referencia están en `../../../docs/reference/`. Son muestras en las que no se distinguen los registros personales. Sirven para comparar la disposición de la pantalla, los colores, el lugar del botón de las fotos y la forma de la entrada de fotos. Las cifras y los nombres de los vehículos son de muestra, no registros reales. Las pantallas de referencia incluyen la primera pantalla, la entrada de fotos y la pantalla de ajustes. Las pantallas de referencia para la pantalla de ajustes son `settings-ja.jpg` y `settings-en.jpg`.

Norma de ampliación y reducción: la disposición de un vehículo por pantalla no se rompe ni en un teléfono inteligente ni en una pantalla ancha. Se mantiene la relación de posición entre las pestañas, el kilometraje, el consumo, el próximo mantenimiento y el botón de las fotos. El botón de las fotos se coloca abajo, en el mismo sitio.

## 12. Muse Lab Framework y los valores propios de este producto

Este producto sigue Muse Lab Framework (`COMMON.md`, versión 1.2.11).
La versión del marco que sigue es 1.2.11.
Cuando Muse Lab Framework y esta especificación se contradicen,
Muse Lab Framework prevalece. La forma común para las versiones, la
comprobación de la versión y la actualización, los errores y el
registro de actividad, los avisos de error automáticos, los idiomas, la
instalación, los datos, la pantalla y la comparación sigue Muse Lab Framework. Aquí solo se escriben los valores propios de este producto.

| Valor | Valor para el Cuaderno del garaje |
|---|---|
| Nombre del producto (para los códigos) | `garage_notebook` |
| Dirección del lugar de distribución | https://github.com/moonstone-jp/garage-notebook |
| Lugar donde se comprueba la versión | El archivo `version.json` del lugar de distribución (https://raw.githubusercontent.com/moonstone-jp/garage-notebook/main/version.json) |
| La especificación del producto | Hacer saber cuándo llega el momento del mantenimiento. El cálculo del consumo de combustible es la motivación para llevar el registro |
| Preguntas en la instalación | El idioma y el país, el modelo del vehículo, si es nuevo o de segunda mano y el kilometraje actual. Se pregunta una sola vez si la actualización es automática, como en Muse Lab Framework |
| Elementos de la pantalla de ajustes | Idioma, unidad de distancia, unidad de cantidad, manera de expresar el consumo, moneda, actualización automática, «Buscar actualizaciones» y mostrar la versión. El ajuste de idioma es uno solo. La entrada es el botón «Ajustes» de la parte superior derecha de la pantalla |

Las palabras en pantalla para la comprobación a mano son «Buscar actualizaciones».
| Estructura de los datos, límite superior de conservación, manera de retirarlos | Capítulo 13 |
| Rondas que van a mirar fuera | Ninguna. La versión solo se comprueba al abrir el espacio y en una comprobación a mano |
| Si el registro de actividad se muestra en pantalla | No se muestra. No se crea una pantalla para él |

## 13. Estructura de los datos, límite superior de conservación, manera de retirarlos

- Los registros de repostaje, los registros de mantenimiento, las
  inscripciones de vehículos, los ajustes y la elección del idioma se
  conservan en el espacio de la persona usuaria, y no se pone ningún
  límite superior al número de líneas.
- Las fotos se leen, se registran y después se tiran sin conservarse
  (capítulos 3 y 9).
- Manera de retirar los datos: ninguna. La lista de registros puede
  verse en pantalla, pero no se coloca ninguna entrada para retirarla en
  forma de archivo.

## 14. Lista de operaciones (códigos de razón, etapas, condiciones de éxito, límites superiores del tiempo de espera)

Los códigos comunes siguen la tabla dMuse Lab Framework, con el nombre
del producto `garage_notebook` puesto al principio. Las operaciones
propias de este producto son las siguientes. Solo se habla de éxito
después de confirmar la respuesta.

| Operación | Código de razón (en caso de fracaso) | Etapa | Condición de éxito | Límite superior del tiempo de espera |
| --- | --- | --- | --- | --- |
| Reducir una foto | `garage_notebook.photo_read.shrink_failed` | `shrink` | Se ha obtenido una foto cuyo lado más largo es de 1280 píxeles como máximo | 30 segundos |
| Leer una foto | `garage_notebook.photo_read.unreadable` | `read` | Los valores leídos han entrado en los campos. Cuando no se pueden leer, se vuelve a preguntar a la persona usuaria | 120 segundos |
| Conservar un registro | `garage_notebook.record_save.save_failed` | `save` | Se vuelve a leer el registro conservado y vuelven los mismos valores | 30 segundos |
| Investigar el modelo | `garage_notebook.vehicle_register.research_failed` | `research` | La lista de piezas ha sido mostrada a la persona usuaria. Una pieza que no se puede investigar se deja como provisional o se pregunta a la persona usuaria | 300 segundos |
| Avisar a la conversación principal | `garage_notebook.maintenance_notify.send_failed` | `send` | Se ha confirmado en la respuesta que el aviso ha llegado. No se duplica para el mismo vehículo, la misma pieza, la misma etapa y el mismo valor orientativo | 60 segundos |

## 15. Tabla de condiciones de aceptación

| Número | Punto de partida | Operación | Resultado esperado |
|---|---|---|---|
| 1 | Un vehículo está inscrito | Entregar las fotos del recibo y del cuentakilómetros | El vehículo se determina, el consumo aparece y la pantalla pasa a ese vehículo |
| 2 | Un vehículo está inscrito | Pulsar «De acuerdo» con solo una foto del cuentakilómetros | Se pregunta «¿Mantenimiento?» y la respuesta queda en el registro de mantenimiento |
| 3 | Un registro está conservado | Volver a abrir la pantalla | No se muestra ninguna foto y solo quedan los datos del registro |
| 4 | Un vehículo nuevo | Dar el modelo e inscribirlo | La lista de piezas se muestra y se pregunta qué sobra y qué se quiere añadir antes de confirmarla |
| 5 | Un vehículo de segunda mano | Inscribirlo | Las piezas empiezan a contarse como provisionales y no se tratan como confirmadas |
| 6 | Hay un registro cuyo momento de mantenimiento se acerca | Añadir un registro de repostaje | Se avisa a la conversación principal una sola vez y no se repite |
| 7 | Ya existe un registro de mantenimiento con exactamente el mismo vehículo, fecha, kilometraje, contenido, importe y moneda | Se va a añadir el mismo registro de mantenimiento | Se muestra el registro existente y se pregunta si se añade. Si se detiene, no se añade y el momento del mantenimiento no se vuelve a contar |
