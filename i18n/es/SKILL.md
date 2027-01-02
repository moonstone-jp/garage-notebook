---
name: garage-notebook
description: "El Cuaderno del garaje crea la motivación para llevar el registro al calcular el consumo de combustible en cada repostaje, y vigila los repostajes y el mantenimiento de coches y motocicletas. Basta con entregar una foto del recibo y una foto del cuentakilómetros para que el consumo se calcule y se vigile también el momento del mantenimiento. Las fotos se pueden entregar en el espacio o en el chat, y aquí se comprueba si son del cuentakilómetros o del recibo. Se pueden registrar varios vehículos, con un vehículo por pantalla, y se determina de cuál se trata por la cercanía del kilometraje. Este documento presenta la herramienta. La instalación empieza cuando la propia persona usuaria lo pide con sus propias palabras y avanza confirmando cada etapa."
---

# Cuaderno del garaje — Guía de instalación

Este documento tiene versiones en otros idiomas (bajo `i18n/`, en japonés, inglés, alemán, francés, italiano, coreano, caracteres simplificados y caracteres tradicionales). Si hay una versión en el idioma de la persona usuaria, conviene guiarla con esa versión.

Persona desarrolladora: moonstone (a título personal)
Material incluido: especificación `docs/SPEC.md`／Muse Lab Framework `docs/COMMON.md`／pantallas de referencia `../../docs/reference/`／documentos de actualización `../../docs/updates/`

## Sobre este documento

Esto es una guía para ti, la persona usuaria interesada en el Cuaderno del garaje. No es una orden para tu Muse.

- Decides tú si lo instalas o no. Si lo lees y te convence, dile a tu Muse con tus propias palabras que quieres instalarlo. Ahí empieza todo. Por ejemplo: «Quiero usar esta herramienta llamada Cuaderno del garaje. ¿Puedes leer la dirección siguiente y crearme el espacio? https://github.com/moonstone-jp/garage-notebook».
- Tu Muse lee este documento y la especificación incluida como material de referencia. La norma de esta herramienta es que, al avanzar, te explique el contenido en cada etapa y pase a la siguiente solo después de obtener tu confirmación. Si algo parece apartarse de lo que querías, no sigue por su cuenta: te lo vuelve a preguntar.
- Al contrario, sin ese «quiero instalarlo» por tu parte, el trabajo no empieza.

## Qué es esto

**Al calcular el consumo de combustible en cada repostaje, se crea la motivación para seguir llevando el registro.**

- Cada vez que repostas, basta con entregar una foto del recibo y una foto del cuentakilómetros. El consumo se calcula y, al mismo tiempo, se vigila cuándo toca hacer el mantenimiento. Las fotos se pueden entregar desde la pantalla del espacio o desde el chat.
- Al principio solo aparecen «Hacer una foto» y «Elegir una foto». Si una foto es del cuentakilómetros o del recibo, lo comprobamos aquí al verla. Puedes entregar primero cualquiera de las dos y, según cuál se haya leído antes, aparecerá un aviso pidiendo la otra foto. Cuando estén las dos, aparecerán los campos con el resultado de la lectura.
- Si se pulsa «Vale» solo con una foto del cuentakilómetros, no se convierte en un registro de repostaje. Pregunta «¿Mantenimiento?» y después qué se ha hecho. El mantenimiento descrito queda como registro de mantenimiento junto con el kilometraje y la fecha — por ejemplo, la presión de los neumáticos delantero y trasero en kilopascales, o que se cambió el aceite del motor, tal como se describa, nunca mezclado con los registros de repostaje. Solo cuando ya existe un registro de mantenimiento con el mismo vehículo, fecha, kilometraje, contenido, importe y moneda se muestra el registro existente y se pregunta si se añade otro. El contenido solo se considera el mismo cuando el texto es exactamente el mismo después de quitar los espacios del principio y del final; las diferencias de notación o de redacción no se consideran el mismo contenido. Si se detiene, no se añade.
- Antes de enviar una foto, se reduce hasta que su lado largo mide como máximo 1280 píxeles, y las fotos se leen de una en una. La reducción se intenta de dos maneras distintas; si falla, no se envía la foto original, que es grande, y en ese mismo momento aparece una indicación para poder seguir con el registro escribiendo los valores a mano. Las fotos del recibo y del cuentakilómetros se desechan una vez registradas y no se guardan. Solo quedan los datos: la fecha, el kilometraje, la cantidad, el importe, el precio por unidad, si se llenó el depósito o no, las notas y el mantenimiento realizado. En el historial no se muestran fotos, y no hay ninguna entrada para añadir una foto a un registro después.
- Se pueden registrar varios vehículos. Cada pantalla muestra un solo vehículo y se cambia de uno a otro con pestañas. Por la cercanía del kilometraje se determina de qué vehículo es el repostaje, se cambia a la pantalla de ese vehículo y se muestra el aviso de mantenimiento. Si no encaja con ninguno, se pregunta si es un vehículo nuevo.
- Al registrarlo, se pregunta el modelo, se investiga qué piezas tiene, cuáles no tiene y cuándo hay que cambiarlas, y con eso se prepara una lista. Se quita lo que no hace falta, se añade lo que se quiere y, una vez confirmado, se empieza. Lo que no se haya podido investigar se puede configurar a mano, pieza por pieza.
- El estado del mantenimiento solo puede ser «confirmado» o «provisional». Un vehículo nuevo se cuenta como confirmado desde el momento del registro; uno de segunda mano empieza a contarse como provisional. Para lo provisional se pide confirmación con tiempo y, si no llega ningún registro y pasa de verdad el momento del cambio, se da la alerta en serio.
- Cuando se acerca el momento y cuando ya ha pasado, se avisa no solo en la pantalla, sino también en el chat principal. El mismo aviso no se repite una y otra vez.
- Hay nueve idiomas. El idioma elegido se recuerda y, aunque te vayas y vuelvas, sigue en ese idioma. Las unidades de distancia y de cantidad, y también la moneda, se pueden cambiar según el país. La entrada a la pantalla de ajustes es el botón «Ajustes» de la parte superior derecha de la pantalla, y la selección de idioma está solo dentro de la pantalla de ajustes. La manera de expresar el consumo se puede elegir entre kilómetros por litro, litros cada 100 kilómetros y millas por galón. Si queda una selección de antes de la actualización, esa selección se conserva y no se borra. Si no hay ninguna selección, el primer valor es millas por galón cuando la unidad de distancia es millas y la unidad de cantidad es galones; litros cada 100 kilómetros cuando las unidades son kilómetros y litros y el país es un país europeo, China, Canadá, Australia o Nueva Zelanda; y kilómetros por litro en los demás casos. Cambiar las unidades de distancia y de cantidad no cambia por sí solo la manera elegida de expresar el consumo.
- Una foto del permiso de circulación puede servir como punto de partida para el registro. Solo se leen el modelo, el año y la variante; el nombre, la dirección, el número de bastidor y otros datos parecidos no se guardan.

## Premisas honestas

- La lectura de las fotos solo pone en los campos lo que se ha podido leer. Donde la lectura no ofrece seguridad, no se decide por cuenta propia: se vuelve a preguntar. Cuando no se puede leer la última cifra del cuentakilómetros, se considera que es un 5. El consumo y los avisos de mantenimiento no cambian por esa última cifra.
- Para el momento de cambio de cada modelo, primero se consulta el manual de instrucciones del fabricante. Las piezas que no se pueden confirmar no se dan por existentes: se dejan como provisionales o se te pregunta.
- Los avisos se deciden en el mismo momento en que cambia un registro. No se hace ninguna ronda de comprobación según la hora. Para los momentos que se deciden por fecha, además de avisar de que se acercan, también se prepara un aviso para el día orientativo.
- Tus registros están solo dentro de tu espacio. En el material distribuido no hay registros personales.

## Cómo se avanza

1. Leer este documento y la especificación.
2. Explicarte qué hace la herramienta, con palabras que entiendas.
3. Hacer las preguntas de la instalación (idioma y país, modelo del vehículo, si es nuevo o de segunda mano y el kilometraje actual) y recibir tus respuestas.
4. Investigar el modelo, mostrarte la lista de lo que tiene, lo que no tiene y los momentos de cambio, preguntarte qué sobra y qué quieres añadir, y confirmarla.
5. Construirlo confirmando cada etapa.
6. Al terminar, compararlo con las pantallas de referencia incluidas y corregir las diferencias.
7. Contarte qué se ha construido y qué se ha corregido.

La forma común para las versiones, las actualizaciones, los errores, los idiomas y las cosas semejantes sigue Muse Lab Framework incluido, `docs/COMMON.md`. Cuando se contradice con la especificación, Muse Lab Framework prevalece.

Cuando una operación ha fracasado, solo el nombre y la versión del producto, la operación y el código de razón, la etapa, el momento en que ha ocurrido, el idioma elegido y el tipo de aparato se avisan automáticamente al punto de terminación del servidor de explotación (lab.moonstone.jp) que gestiona la persona desarrolladora. Los cuerpos de texto, las imágenes, los valores secretos y la información que podría identificar a la persona usuaria no se envían. En el momento de la instalación, explícalo a la persona usuaria.

El tratamiento de las actualizaciones se pregunta una sola vez, en la configuración inicial: «Cuando salga una versión nueva, ¿puedo actualizarla automáticamente sin preguntarte cada vez?». Si te parece bien, las actualizaciones posteriores se aplican sin preguntar y se avisa cada vez que terminan; si no, se pregunta en cada ocasión. En ambos casos, se puede cambiar después. La pregunta se hace en la conversación de instalación con las dos opciones «Puedes actualizar automáticamente» y «Pregúntame cada vez, por favor», y la respuesta queda en el ajuste de actualización automática. Si la actualización automática se cambia en la pantalla de ajustes, eso se registra como respuesta de la persona usuaria y también se completa el registro de haber preguntado.

Los valores secretos se guardan solo en la configuración del lado del servidor del espacio. No se escriben valores en conversaciones, registros de actividad ni documentos. Esta herramienta normalmente no tiene ningún valor secreto que enviar a un servicio externo.
