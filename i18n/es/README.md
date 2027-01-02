# Cuaderno del garaje

Las versiones en otros idiomas están en `i18n/`: [日本語](../../README.md)／[English](../en/README.md)／[Deutsch](../de/README.md)／[Français](../fr/README.md)／[Italiano](../it/README.md)／[한국어](../ko/README.md)／[简体字](../zh-Hans/README.md)／[繁體字](../zh-Hant/README.md)

**Al calcular el consumo de combustible en cada repostaje, se crea la motivación para seguir llevando el registro.**

El Cuaderno del garaje es un cuaderno que vigila los repostajes y el mantenimiento de coches y motocicletas. Cada vez que repostas, basta con entregar una foto del recibo y una foto del cuentakilómetros: el consumo se calcula y, al mismo tiempo, se vigila cuándo toca hacer el mantenimiento. Las fotos se pueden entregar desde la pantalla del espacio o desde el chat. Si una foto es del cuentakilómetros o del recibo, lo comprobamos aquí al verla. Puedes entregar primero cualquiera de las dos.

Se pueden registrar varios vehículos. Cada pantalla muestra un solo vehículo y se cambia de uno a otro con pestañas. Por la cercanía del kilometraje se determina de qué vehículo es el repostaje, se cambia a la pantalla de ese vehículo y se muestra el aviso de mantenimiento. Al registrar un vehículo, se pregunta el modelo, se investiga qué piezas tiene, cuáles no tiene y cuándo hay que cambiarlas, y con eso se prepara una lista. Se quita lo que no hace falta, se añade lo que se quiere y, una vez confirmado, se empieza.

- Las motocicletas y los coches se usan con una misma forma. También entran los escúteres.
- El estado del mantenimiento solo puede ser «confirmado» o «provisional». Un vehículo nuevo se cuenta como confirmado desde el momento del registro; uno de segunda mano empieza a contarse como provisional. Si algo provisional sigue así y pasa de verdad el momento del cambio, se da la alerta en serio.
- Cuando se acerca el momento y cuando ya ha pasado, se avisa no solo en la pantalla, sino también en el chat principal. El mismo aviso no se repite una y otra vez.
- Hay nueve idiomas: japonés, inglés, alemán, español, francés, italiano, coreano, caracteres simplificados y caracteres tradicionales. El idioma elegido se recuerda y, aunque te vayas y vuelvas, sigue en ese idioma. Las unidades de distancia y de cantidad, y también la moneda, se pueden cambiar según el país. La entrada a la pantalla de ajustes es el botón «Ajustes» de la parte superior derecha de la pantalla, y la selección de idioma está solo dentro de la pantalla de ajustes. La manera de expresar el consumo se puede elegir entre kilómetros por litro, litros cada 100 kilómetros y millas por galón. Si queda una selección de antes de la actualización, esa selección se conserva y no se borra. Si no hay ninguna selección, el primer valor es millas por galón cuando la unidad de distancia es millas y la unidad de cantidad es galones; litros cada 100 kilómetros cuando las unidades son kilómetros y litros y el país es un país europeo, China, Canadá, Australia o Nueva Zelanda; y kilómetros por litro en los demás casos. Cambiar las unidades de distancia y de cantidad no cambia por sí solo la manera elegida de expresar el consumo.
- Los nombres de las piezas se muestran con las palabras habituales de cada país. En español serían, por ejemplo, filtro de aire, filtro de aceite, filtro del habitáculo, bujía de encendido, líquido de frenos, líquido refrigerante, batería, cadena y correa de transmisión.
- Una foto del permiso de circulación puede servir como punto de partida para el registro. Solo se leen el modelo, el año y la variante; el nombre, la dirección, el número de bastidor y otros datos parecidos no se guardan.
- Las fotos del recibo y del cuentakilómetros se leen, se registran y después se desechan; no se guardan. Solo quedan los datos: la fecha, el kilometraje, la cantidad, el importe, el precio por unidad, si se llenó el depósito o no, las notas y el mantenimiento realizado. En el historial no se muestran fotos, y tampoco hay ninguna entrada para añadir una foto a un registro después. Antes de enviar una foto, se reduce hasta que su lado largo mide como máximo 1280 píxeles, y las fotos se leen de una en una. Solo cuando ya existe un registro de mantenimiento con el mismo vehículo, fecha, kilometraje, contenido, importe y moneda se muestra el registro existente y se pregunta si se añade otro. El contenido solo se considera el mismo cuando el texto es exactamente el mismo después de quitar los espacios del principio y del final; las diferencias de notación o de redacción no se consideran el mismo contenido.

Tu pantalla se crea como un espacio de Muse. Es como si tu Cuaderno del garaje se añadiera dentro de tu Muse de siempre. No hace falta instalar otra aplicación.

Persona desarrolladora: moonstone (a título personal)
Licencia: Apache License 2.0 (el archivo `../../LICENSE` incluido)

> Muse es un servicio de Meta. El Cuaderno del garaje es una herramienta no oficial creada a título personal por moonstone y no tiene relación con Meta.

## Para instalarlo

Lee primero la guía para quien va a instalarlo.

- **Guía de instalación: [SKILL.md](SKILL.md)**
- Los detalles de cómo se construye están en la especificación que describe la forma terminada, [docs/SPEC.md](docs/SPEC.md). Las pantallas de referencia están en [../../docs/reference/](../../docs/reference/).

La instalación empieza cuando la propia persona usuaria le dice a su Muse, con sus propias palabras, que quiere instalarlo. Por ejemplo, así:

> Quiero usar esta herramienta llamada Cuaderno del garaje. ¿Puedes leer la dirección siguiente y crearme el espacio?
> https://github.com/moonstone-jp/garage-notebook

Tu Muse irá creando la pantalla como tu espacio, confirmando contigo cada etapa.

## Cómo incorporarlo

Este repositorio se distribuye en el formato de Agent Skills (un conjunto cuyo punto de entrada es `SKILL.md`).

Coloca la carpeta completa que contiene `SKILL.md` en el lugar donde tu agente guarda sus habilidades. El nombre de ese lugar cambia según el agente. Coloca también las carpetas `docs/` e `i18n/` incluidas, sin cambiar el orden de las carpetas.

## Contenido

| Lugar | Contenido |
|---|---|
| `SKILL.md` | Entrada para las personas. Presentación de la herramienta y sus normas |
| `docs/SPEC.md` | Especificación (descripción de la forma terminada: pantalla, entrada de fotos, determinación del vehículo, manera de contar el mantenimiento, forma de los avisos, idiomas y unidades, y procedimiento para rehacerlo y distribuirlo) |
| `docs/COMMON.md` | Muse Lab Framework (el mismo texto en todos los productos: la forma común para las versiones, las actualizaciones, los errores, los idiomas y las cosas semejantes) |
| `../../docs/reference/` | Pantallas de referencia (muestras en las que no se distinguen los registros personales) |
| `../../docs/updates/` | Documentos de actualización de cada versión (la forma completa y actual de la parte que ha cambiado) |
| `../` | Versiones en cada idioma (entrada, especificación, Muse Lab Framework y documentos de actualización) |
| `../../version.json` | Versión actual |
| `../../CHANGELOG.md` | Registro de cambios |

## Sobre las versiones

La versión se publica en `../../version.json` y el registro de cambios se guarda en `../../CHANGELOG.md`.

## Sobre los avisos de error

Cuando una operación ha fracasado, solo el nombre y la versión del producto, la operación y el código de razón, la etapa, el momento en que ha ocurrido, el idioma elegido y el tipo de aparato se avisan automáticamente al punto de terminación del servidor de explotación (lab.moonstone.jp) que gestiona la persona desarrolladora. Los cuerpos de texto, el nombre de la otra persona, las imágenes, los valores secretos, las direcciones y los lugares, y la información que podría identificar a la persona usuaria no se envían.

Si tienes dificultades, el lugar al que dirigirse es el lugar de distribución, https://github.com/moonstone-jp/garage-notebook.
