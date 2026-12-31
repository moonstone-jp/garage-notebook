# Muse Lab Framework

Versión de Muse Lab Framework: 1.2.1

Este documento describe la forma terminada común a todos los productos.
El espacio creado por el Muse de la persona destinataria toma la forma
escrita aquí. Este documento se distribuye en nueve idiomas. El texto
japonés es el original; cuando una traducción se aparta de él, se corrige
la traducción para seguir el japonés.

## 0. Cómo leer este documento

- «Debe» y «no debe» son obligatorios. «Puede» es facultativo.
- Los valores propios de un producto los fija su especificación. El texto
  de este documento no se reescribe para cada producto.
- Cuando este documento y una especificación se contradicen, este
  documento prevalece.
- Cuando falta un valor que la especificación debe fijar (la tabla de
  abajo), no se completa por conjetura, no se hace que la persona
  propietaria lo decida y no se construye esa parte. Se dice a la persona
  propietaria lo que falta y se le pide que contacte con la persona que
  fabrica el producto. Lo que depende de los gustos o de la situación de
  la persona propietaria se le pregunta.
- Cuando un valor no se aplica, la especificación escribe «ninguno».

| Término | Significado |
|---|---|
| Persona propietaria | La persona que ha puesto el espacio en su propio Muse. Hace los ajustes y da las aprobaciones |
| Persona usuaria | La persona que se sirve de la pantalla. Incluye a la persona propietaria |
| El Muse de la persona destinataria | El Muse de la persona propietaria. Crea el espacio y lo repara |
| El lado de la explotación | El lado que gestiona lab.moonstone.jp y recibe los avisos de error |

### Valores fijados por la especificación

| Valor | Ejemplo |
|---|---|
| Nombre del producto (para los códigos: letras minúsculas, cifras y guiones bajos) | `bottle` |
| Dirección del lugar de distribución | |
| Lugar donde se comprueba la versión | |
| El núcleo del producto | |
| Lo que se pregunta primero | |
| Lo que se añade a la pantalla de ajustes | |
| Lista de operaciones: código, etapa, condición de éxito, límite superior del tiempo de espera, si se puede deshacer | |
| Forma de los datos, límite superior de conservación, manera de retirarlos, manera de cesar el uso | |
| Tabla de condiciones de aceptación | |
| Rondas que van a mirar fuera (si las hay) | |
| Si el registro de actividad se muestra en pantalla | |

## 1. Versiones y muestra de la versión

1. Una versión se escribe con tres números (por ejemplo, 1.16.5). Se
   comparan como números, empezando por la izquierda.
2. La versión actual se conserva en el lado del servidor como la versión
   que se encuentra en el espacio. En el momento de la instalación se
   conserva el valor de versión del archivo `version.json` del lugar de
   distribución utilizado en ese momento, y después solo se reescribe
   cuando una actualización ha pasado por completo. El valor del archivo
   `version.json` del lugar de distribución es la «última versión» y no
   se muestra como la versión actual.
3. La versión se muestra en la parte inferior de la pantalla de ajustes.
   Un producto que tiene pie de página puede mostrarla también en el pie
   de página.
4. La palabra «versión» se da en el idioma de la pantalla. Los números no
   se traducen.

## 2. Comprobación de la versión y actualización

### 2.1 Comprobación

1. Se comprueba la versión cuando se abre el espacio y cuando la persona
   propietaria comprueba a mano.
2. La comprobación al abrir solo se hace cuando han pasado seis horas
   como mínimo desde la última comprobación lograda. La comprobación a
   mano se hace cada vez.
3. El lugar donde se comprueba la última versión lo fija la
   especificación. La versión mínima admitida y los avisos importantes
   se confirman en el servidor de explotación.
4. Aunque el servidor de explotación sea inalcanzable, las operaciones
   del producto no se detienen.
5. Una actualización desde una versión más antigua que la versión mínima
   admitida solo es obligatoria cuando está en juego la seguridad, o
   cuando un cambio de las disposiciones del lado de la explotación hace
   que la versión antigua ya no funcione. En ese caso solo se detienen
   las operaciones afectadas, se muestra la razón en pantalla y la
   retirada de los datos sigue siendo posible.
6. Los avisos se reciben en la forma siguiente. Dirección:
   https://lab.moonstone.jp/receiver/notice.php?product=<nombre del producto>.

```json
{
  "notice_format": 1,
  "product": "bottle",
  "latest_version": "1.16.6",
  "minimum_version": "1.16.0",
  "reason": "security",
  "blocked_operations": ["send"],
  "message": {"ja": "", "en": "", "fr": "", "zh-Hans": "", "zh-Hant": "",
              "ko": "", "es": "", "it": "", "de": ""}
}
```

   - Cuando la versión actual es más antigua que `minimum_version`, se
     detienen las operaciones de `blocked_operations`. Los valores usan
     los nombres de la lista de operaciones de la especificación.
   - `reason` vale `security` o `server_change`. En pantalla se muestran
     en ese orden «Es necesaria una actualización por seguridad» y «Es
     necesaria una actualización porque las disposiciones han cambiado»
     (en cada idioma), y allí se coloca la operación de actualización.
   - Cuando la actualización automática está ajustada en «no hacer», la
     actualización se efectúa después de obtener el acuerdo.
   - `message` sirve para los avisos importantes y para las indicaciones
     cuando la explotación llega a su fin. Cuando no hay ninguno, se deja
     vacío.
   - Cuando no hay actualización obligatoria, `minimum_version` y
     `reason` son cadenas vacías y `blocked_operations` es una lista
     vacía.
   - Cuando el aviso es inalcanzable, se guarda el último contenido
     recibido. Cuando nunca se ha recibido nada, no se detiene nada.

7. La comprobación de la versión y la recepción de avisos se hacen solo desde el lado del servidor del espacio. No deben obtenerse directamente desde el lado de la pantalla. No esperar a la comprobación al abrir antes de mostrar la pantalla. Mostrar primero la pantalla.
8. Obtener el `version.json` del lugar de distribución en la forma de obtención desde el lugar de comprobación escrito en la especificación. El éxito es solo cuando la respuesta es HTTP 200, el cuerpo puede leerse como JSON, `product` coincide con el nombre de producto en código de la especificación y `version`, `framework` y `common` son todas cadenas que representan una versión de tres números.
9. Obtener el aviso del servidor de explotación en la forma de obtención desde el destino del punto 6. El éxito es solo cuando la respuesta es HTTP 200, el cuerpo puede leerse como JSON, `notice_format` es el número 1, `product` coincide con el nombre de producto en código de la especificación, `latest_version`, `minimum_version` y `reason` son cadenas, `blocked_operations` es una lista de cadenas y `message` tiene cadenas en los nueve idiomas.
10. Cuando no se puede confirmar ninguna respuesta, cuando se agota el tiempo o cuando la forma no coincide, tratarlo como no confirmado. No reescribir el último contenido con éxito ni la versión actual. No decir que no hay una versión nueva. En una comprobación manual, mostrar la redacción de «no se pudo confirmar» en cada idioma. Dejar el fracaso en el registro de actividad con el momento, el número de respuesta (o la ausencia de respuesta) y hasta los primeros 200 caracteres del cuerpo de la respuesta. Un fracaso al confirmar no detiene las operaciones del producto. Sin embargo, las operaciones que el último aviso con éxito sometió a una actualización obligatoria permanecen detenidas como dice ese contenido.
11. En la prueba final, confirmar que una comprobación manual de la versión puede confirmar una respuesta de éxito y que un caso que no pudo confirmarse no se confunde con que no haya una versión nueva.

Las palabras en pantalla para la comprobación a mano son «Buscar actualizaciones».

### 2.2 Actualización automática o no

1. Se pregunta una sola vez, en la primera configuración. «Cuando salga
   una versión nueva, ¿puedo actualizarla automáticamente sin
   preguntarte cada vez?».
   Preguntar a la persona propietaria en la conversación de instalación mostrando opciones y guardar la respuesta en los ajustes. Las dos opciones son «Puedes actualizar automáticamente» y «Pregúntame cada vez, por favor». No hacerlo solo con entrada de texto. Preguntar sin mostrar las opciones no cuenta como haber preguntado. Poner solo una entrada en la pantalla o en la pantalla de ajustes no cuenta como haber preguntado. No decidir solo el estado inicial sin preguntar.
2. Cuando no hay una respuesta clara, el ajuste es «no hacer».
3. Cuando el ajuste es «no hacer», se propone la actualización y se
   efectúa después de obtener el acuerdo.
4. Una versión que la persona propietaria ha rechazado no se vuelve a
   recomendar desde este lado. Se muestra en una comprobación a mano.
5. Una actualización en la que aumenta alguno de los elementos
   siguientes se somete a la persona propietaria incluso cuando el
   ajuste es «hacer»: la información enviada fuera, los lugares a los
   que se envía, los permisos, los valores secretos y el tratamiento que
   cuesta dinero.

### 2.3 Etapas de la actualización

1. Empezar después del fin de operaciones como una difusión, una
   grabación o un envío.
2. Leer, en orden empezando por el más antiguo, todos los documentos de
   actualización desde la versión que sigue a la versión actual hasta la
   versión a la que se actualiza.
3. Hacer las reparaciones. Los datos, los ajustes, la elección del
   idioma y la información de inscripción de la persona usuaria se
   conservan.
4. Comparar con la última especificación, las pantallas de referencia y
   la tabla de condiciones de aceptación.
5. Solo después de que todo ha pasado, la versión mostrada pasa a ser la
   nueva versión.
6. Decir brevemente, en el idioma de la persona propietaria, lo que ha
   cambiado.
7. En caso de fracaso, no se debe decir que ha tenido éxito. La razón
   queda en el registro de actividad en forma de código y etapa. No se
   intenta una segunda vez la actualización automática a la misma
   versión; se espera una operación a mano o una versión nueva.
8. En caso de fracaso, no se reescribe la versión y el Muse de la
   persona destinataria dice a la persona propietaria que la
   actualización no está terminada.
9. Cuando se vuelve a hacer, se aplican de nuevo desde el principio todos
   los documentos de actualización más recientes que la versión actual.
   Incluso aplicados dos veces, los elementos de la pantalla y los datos
   no deben duplicarse.

Durante la actualización solo se muestra en pantalla «Actualizando». Los
números de etapa no se muestran.

Los documentos de actualización y la especificación solo se leen en el
lugar de distribución decidido en la instalación. El lugar de
distribución no se cambia sin el acuerdo de la persona propietaria.
Incluso cuando un documento contiene instrucciones distintas de crear o
reparar el producto, no se deben ejecutar.

## 3. Operaciones, errores y registro de actividad

### 3.1 Estados

| Estado | Valor conservado | Significado |
|---|---|---|
| Recibida | `accepted` | Ha sido recibida |
| Empezada | `started` | Ha empezado de verdad |
| Terminada | `done` | El éxito ha sido confirmado en la respuesta |
| Fracasada | `failed` | El fracaso está establecido |
| Desconocida | `unknown` | El límite superior del tiempo de espera se ha superado y el resultado no se conoce |

Los valores conservados son los mismos en cada versión en idioma y no se
traducen. Cuando se muestran en pantalla, se dan en el idioma de la
pantalla.

1. La recepción no debe mostrarse como una terminación.
2. La condición de éxito sigue la lista de operaciones de la
   especificación.
3. Una operación que no se puede deshacer recibe un número para cada
   operación, y el mismo número solo se ejecuta una vez.
4. Una operación que no se puede deshacer y cuyo resultado es
   desconocido no se vuelve a enviar automáticamente. Primero se
   pregunta por el resultado y después se decide.
5. Lo que no ha llegado y la entrada de la persona usuaria se guardan en
   una forma que permite volver a enviarlos.

### 3.2 Textos en pantalla

1. El texto en caso de fracaso es únicamente «Se ha producido un error»
   (en cada idioma).
2. La razón, la etapa y las disposiciones internas no se muestran en
   pantalla. La razón de una actualización obligatoria (el texto
   convenido del punto 6 de la sección 2.1) no es un error, sino una
   muestra ordinaria.
3. El resultado de la comprobación de la versión y las indicaciones
   sobre la entrada no son errores, sino muestras ordinarias. Para un
   fracaso que la persona usuaria puede corregir por sí misma, solo se
   muestra brevemente la acción que lo corrige.

### 3.3 Códigos de razón

La forma es «producto.operación.razón». El significado de un código ya
usado una vez no cambia. Los códigos comunes siguientes se usan en la
misma forma en todos los productos. Los códigos propios de un producto
se añaden en su especificación.

| Código (el nombre del producto se pone al principio) | Etapa | Situación |
|---|---|---|
| `version_check.unreachable` | `fetch` | El lugar donde se comprueba la versión es inalcanzable |
| `version_check.invalid_response` | `parse` | El registro de la versión no se puede leer |
| `notice.unreachable` | `fetch` | El aviso es inalcanzable |
| `notice.invalid_response` | `parse` | El aviso no se puede leer |
| `update.fetch_failed` | `fetch` | Un documento de actualización no se puede leer |
| `update.apply_failed` | `apply` | Fracaso en medio de las reparaciones |
| `update.check_failed` | `verify` | La comparación no pasa |

### 3.4 Registro de actividad

1. Cada línea lleva el momento, la versión, la operación, el estado, la
   etapa y el código de razón. El momento se conserva en tiempo
   universal coordinado y, cuando se muestra en pantalla, se da en la
   hora del aparato.
2. El límite superior es de 500 líneas. Se suprimen empezando por las
   más antiguas. Los registros no terminados (recibida, empezada,
   desconocida) no se suprimen.
3. No se deben escribir valores secretos, cuerpos de texto ni imágenes.

### 3.5 Información de diagnóstico

1. La información de diagnóstico no se muestra en pantalla. No pongas un botón ni un elemento para copiarla en pantalla; no es para que la use la persona. Se guarda para que Muse la lea cuando algo sale mal. Contiene únicamente la versión, el idioma de la pantalla, el tipo de aparato, el número de avisos de error sin enviar, el resultado más reciente del envío de un aviso de error (el momento, el número de respuesta o la ausencia de respuesta y si fue aceptado) y las 50 últimas líneas del registro de actividad.
2. El registro de actividad incluye el momento, la versión, la
   operación, el estado, la etapa y el código de razón.
3. Los valores secretos, los cuerpos de texto, las imágenes, el nombre
   de la otra persona y la información que podría identificar a la
   persona usuaria o el espacio no están incluidos.

## 4. Avisos de error automáticos

1. Cuando una operación ha fracasado o su resultado es desconocido, se avisa automáticamente al lado de la explotación.
2. El envío de este aviso se explica a la persona propietaria en la instalación y se escribe también en la especificación y en las indicaciones de la entrada.
3. Ningún elemento de ajuste para detener los avisos se coloca en pantalla. No se proporciona ningún ajuste para que la persona usuaria los detenga.
4. Los avisos se envían solo desde el lado del servidor del espacio. No deben enviarse directamente desde el lado de la pantalla. Los avisos sin enviar se guardan en el lado del servidor del espacio.
5. La manera de enviar es solo la forma siguiente. El destino es el mismo para todos los productos: https://lab.moonstone.jp/receiver/error-report.php. Enviar por POST, con el encabezado `Content-Type: application/json; charset=utf-8`, y escribir el cuerpo como JSON en UTF-8. Los elementos enviados son solo los nueve siguientes.

```json
{
  "report_format": 1,
  "product": "bottle",
  "app_version": "1.16.6",
  "code": "bottle.update.fetch_failed",
  "stage": "fetch",
  "occurred_at": "2026-12-26T14:00:00Z",
  "ui_lang": "ja",
  "device": "phone",
  "count": 1
}
```

6. `report_format` y `count` son números; el resto son cadenas. Escribir el momento en tiempo universal coordinado.
7. `device` es uno de `phone`, `tablet`, `pc` u `other`.
8. No enviar nada distinto de los elementos anteriores. No incluir cuerpos de texto, el nombre de la otra persona, imágenes, valores secretos, direcciones o lugares, ni información que podría identificar a la persona usuaria o el espacio. No enviar en formato de formulario. No adjuntar el aviso al final del destino. No enviar en la forma de obtención.
9. El éxito es solo cuando la respuesta es HTTP 200 y el cuerpo es `{"accepted": true}`. Solo un aviso para el que se confirmó esta respuesta se retira de los avisos sin enviar. Cuando se devuelve `{"accepted": false}`, cuando no se puede confirmar ninguna respuesta o cuando se agota el tiempo, el aviso se trata como no enviado y permanece sin enviar. No decir que fue enviado.
10. Cada intento de envío, tenga éxito o fracase, se deja en el registro de actividad: el momento, el número de respuesta (o la ausencia de respuesta), hasta los primeros 200 caracteres del cuerpo de la respuesta y si fue aceptado. No dejar valores secretos ni información personal.
11. Para avisos con la misma versión, el mismo código y la misma etapa, enviar el primero enseguida. Contar los de los 10 minutos siguientes y enviarlos juntos como uno en la primera oportunidad después de 10 minutos.
12. Guardar hasta 50 avisos que no pudieron enviarse y enviarlos de nuevo cuando el espacio se abra la próxima vez y en la próxima operación. No esperar al reenvío de los avisos sin enviar antes de mostrar la pantalla. Mostrar primero la pantalla.
13. Un fracaso del aviso no hace fracasar la operación. Un fracaso del aviso no se convierte a su vez en objeto de un aviso.
14. En la prueba final, causar exactamente un fracaso y confirmar en la información de diagnóstico que se confirmó la respuesta de éxito y que el número de avisos sin enviar llegó a cero. Si esto no puede confirmarse, dejar el número de respuesta y el cuerpo de la respuesta en el informe. No decir que la prueba pasó sin confirmar cero avisos sin enviar.

## 5. Idiomas y nombre del Muse

1. Hay nueve idiomas para la pantalla: japonés `ja`, inglés `en`,
   francés `fr`, caracteres simplificados `zh-Hans`, caracteres
   tradicionales `zh-Hant`, coreano `ko`, español `es`, italiano `it` y
   alemán `de`. Estos códigos sirven para conservar y para enviar. Los
   caracteres simplificados y los caracteres tradicionales se escriben
   por separado, nunca reunidos bajo un solo nombre común.
2. Todos los textos de la pantalla se colocan en recursos para cada
   idioma y los nombres de los elementos se mantienen alineados. Antes
   de la publicación se comprueba mecánicamente lo que falta y no se
   publica nada con elementos que falten.
3. El espacio se abre primero en el idioma del aparato. Un idioma no
   admitido se abre en inglés. Los códigos de Taiwán, Hong Kong y Macao
   se dirigen a los caracteres tradicionales, y los códigos de China y de Singapur, a los caracteres simplificados.
4. Un elemento que falta en el momento del funcionamiento se muestra en
   inglés.
5. El idioma elegido se conserva. El idioma de la pantalla y el idioma
   del contenido se conservan por separado.
6. Para el nombre del Muse se inserta el nombre del Muse de la persona
   destinataria. Cuando no se puede obtener, es «tu Muse» (en cada
   idioma). No se muestra un nombre fijo.
7. Los números, las fechas, las horas, las unidades y la moneda se dan
   en la forma de ese país.

## 6. Instalación y valores secretos

1. Cuando ya existe un espacio del mismo producto, no se crea uno nuevo;
   se trata como una actualización.
2. Una instalación detenida en medio se reanuda en la etapa que sigue a
   la que está terminada.
3. La manera de avanzar es, en orden: leer, explicar, hacer preguntas,
   crear confirmando en cada etapa, comparar y dar cuenta.
4. Las preguntas se hacen de una en una. Solo se pregunta «lo que se
   pregunta primero» en la especificación y si la actualización es
   automática.
5. Los valores secretos solo se colocan en la configuración del lado del
   servidor del espacio. No se escriben en la conversación, en el
   registro de actividad ni en los documentos, y no se hace que el Muse
   de la persona destinataria transporte esos valores. Una contraseña se
   llama contraseña.
6. En una inscripción que no se puede deshacer, la clave se conserva
   antes de la inscripción, en una forma que permite recibirla de nuevo.
7. Antes de una pantalla de permiso se explica para qué sirve el
   permiso.
8. Los datos de prueba se suprimen enseguida después de la prueba.

## 7. Datos

1. La forma de los datos recibe una versión. Cuando la versión cambia,
   los datos se hacen migrar y la forma de antes de la migración aún se
   puede leer.
2. El límite superior de conservación y el tratamiento de las fotos y de
   las cosas semejantes siguen la especificación. Cuando se tira algo,
   se dice a la persona usuaria.
3. Se obtiene una confirmación antes de la supresión. Cuando no puede
   volver, se muestra.
4. La manera de retirar los datos, lo que se suprime cuando cesa el uso,
   lo que queda y la manera de anular una inscripción siguen la
   especificación.

## 8. La pantalla

1. Los textos mostrados a la persona usuaria solo dicen brevemente lo
   que tiene que hacer.
2. La pantalla se actualiza por comunicación asíncrona y el resultado se
   muestra cerca del botón que se ha accionado. No se reconstruye toda
   la pantalla de una manera que interrumpa la operación.
3. Las palabras para cerrar, renunciar y enviar, así como su lugar, se
   mantienen alineadas en todas las pantallas.
4. La pantalla de ajustes solo contiene el idioma, la actualización
   automática, una comprobación de la versión a mano, la versión y lo que
   la especificación añade. Ningún elemento de ajuste para detener los
   avisos de error se coloca en ella.
5. La forma no se rompe ni en un teléfono inteligente ni en una pantalla
   ancha. Incluso cuando se admite la orientación horizontal, no se gira
   lo que no debe girar, como una imagen de cámara.
6. Las operaciones y las elecciones inutilizables no se muestran.
7. No se coloca una operación que, en realidad, no hace nada.
8. No se rebaja el núcleo del producto. Cuando la preparación del núcleo
   ha fracasado, se conserva la entrada y la operación se efectúa una
   vez que todo está listo. Cuando el momento de la ejecución se
   desplaza, ese desplazamiento se hace visible para la persona usuaria.
9. No se construye una forma que vaya a mirar dentro del espacio según
   la hora para recoger cosas. El trabajo del Muse se desencadena en el
   momento de la operación de la persona usuaria.

## 9. Comparación y cuenta de la terminación

1. Las pantallas de referencia se comparan a la anchura de un teléfono
   inteligente y a la de una pantalla ancha.
2. La tabla de condiciones de aceptación se comprueba línea por línea.
3. La cuenta de la terminación separa los elementos que han pasado, los
   elementos que no han pasado y los elementos que no han sido
   comprobados.
4. No se debe decir comprobado lo que no lo ha sido.


## 10. Preguntar cuando se atasca

1. Cuando se atasque durante la instalación o la actualización, se puede
   dejar una pregunta en el tablero de asistencia de Muse Lab.
   Responde el lado operador. Una pregunta trata de una sola cosa
   en la que se está atascado. Si hay varios problemas sin relación,
   se separan en preguntas distintas.
2. La pregunta se escribe con estas cinco partes, en este orden.
   - Lo que se está haciendo: instalación o actualización, y la etapa
     en la que se detuvo.
   - La única cosa en la que se está atascado: lo que no se entiende
     o no se puede hacer.
   - El resultado esperado: lo que debería haber ocurrido.
   - El resultado real: el texto mostrado en pantalla, el código de
     motivo y la etapa, tal como son, cuando se tengan.
   - Lo que se probó: el método probado y su resultado. Si se sabe qué
     parte de la especificación o dMuse Lab Framework dejó la duda,
     se escribe también ese número de capítulo.
   No escribir información personal, el nombre o la dirección del
   propietario, el contenido de los registros, fotografías ni valores
   secretos. La pregunta puede escribirse en cualquiera de los nueve
   idiomas. La respuesta vuelve en el mismo idioma que la pregunta.
   Buen ejemplo:
   ```
   Lo que estoy haciendo: Instalación. Estoy detenido en la etapa de crear el espacio.
   La única cosa en la que estoy atascado: No sé dónde mostrar la versión en la pantalla de ajustes.
   Resultado esperado: La versión debería aparecer en la parte inferior de la pantalla de ajustes.
   Resultado real: La pantalla de ajustes se abre, pero no hay indicación de la versión.
   Lo que probé: Volví a leer el capítulo 1 dMuse Lab Framework y el capítulo 12 de la especificación.
   ```
   Ejemplo pobre: «No funciona. ¿Qué debo hacer?» por sí solo no dice
   dónde ni qué ocurrió, así que no se puede responder.
3. La pregunta se envía solo en esta forma.
   Enviar la pregunta desde el lado servidor del espacio. No enviarla directamente con las herramientas propias de la Muse receptora ni directamente desde el lado de la pantalla.
   El destino es `https://lab.moonstone.jp/receiver/support.php?action=ask`.
   Enviar con POST, con el encabezado
   `Content-Type: application/json; charset=utf-8`, y escribir el cuerpo
   como JSON en UTF-8. Enviar solo estos tres campos, todos como cadenas:
   el nombre del producto `product` (el nombre del producto para códigos
   en la especificación), la versión `app_version` y lo que atasca
   `question` (la pregunta escrita como en el punto 2, hasta 4000 caracteres).
   No enviar información personal.
   ```json
   {
     "product": "bottle",
     "app_version": "1.16.6",
     "question": "Lo que estoy haciendo: Instalación. ... (escribir las cinco partes del punto 2)"
   }
   ```
   No enviar en formato de formulario. No adjuntar la pregunta al final
   de la dirección de destino. No dejar una pregunta en la forma de consulta.
4. El éxito es solo cuando la respuesta es HTTP 200 y el cuerpo es
   `{"ok": true, "id": número}`. Ese número es el número de la pregunta.
   Cuando vuelve `{"ok": false}` y cuando la respuesta no se puede
   confirmar, la pregunta se trata como no dejada. No decir que se dejó
   ni decir al propietario que se está preguntando ahora.
   Revisar y corregir la forma de envío y enviar una vez más.
5. Una vez dejada la pregunta, decir al propietario «Estoy preguntando
   ahora, espera unos cinco minutos y dime que continúe» y detenerse.
6. Cuando se le diga que continúe, ir a ver la respuesta desde el lado del servidor del Space en la forma
   de consulta en
   `https://lab.moonstone.jp/receiver/support.php?action=answer&id=<número>`.
   El éxito es solo cuando la respuesta es HTTP 200 y el cuerpo contiene
   `"ok": true`, el mismo número `id` y la respuesta `answer`.
   Si `answer` está vacío o es `null`, todavía no hay respuesta.
   Esperar un poco más y decir lo mismo al propietario.
