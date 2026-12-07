# Asistente de exposición — Especificación de implementación (versión 1.0.2)

Esto es una especificación que describe, como forma terminada, los requisitos que debe cumplir la herramienta llamada Asistente de exposición. No es un manual de procedimientos para construirla. La forma de implementarla la decide el Muse que la construye, con su propio método, consultando con su persona usuaria. Si se quiere darle una forma distinta a los requisitos, debe hacerse después de consultarlo con la persona usuaria.

La guía de entrada es el `SKILL.md` incluido, el texto de ayuda por fabricante está en `docs/help/` y la respuesta correcta sobre el aspecto de las pantallas está en `docs/reference/`.

(Nota: el nombre de distribución de esta herramienta es «Asistente de exposición». El nombre de la aplicación personal de la persona que propuso la idea no aparece ni en las pantallas ni en los textos. La persona propietaria puede poner después el nombre que quiera a su propia pantalla.)

## Posición de esta herramienta

- **Lo que aparece en primer plano es la «exposición».** Presentar una orientación sobre la apertura / la velocidad de obturación / la sensibilidad ISO es el papel protagonista, y dentro de la presentación, los tres valores de la exposición aparecen en el tamaño más grande y en primer lugar.
- **El ajuste del color es un «toque».** La temperatura de color y la corrección del color aparecen detrás de la exposición, como un toque de expresión. En el nombre de la herramienta ni en los encabezados de las pantallas se exhibe el nombre de la función de ajuste del color.
- El objetivo es todo «lo que se quiere fotografiar en blanco» en general (vestidos de novia, paisajes nevados, productos blancos, paredes y edificios blancos, etc.). No será una construcción inclinada hacia un sujeto concreto, una persona concreta o un modelo concreto.
- La pantalla es una aplicación web que se abre en el navegador del teléfono inteligente de la persona propietaria y se crea como un espacio de Muse. No será una forma en la que se instale otra aplicación.
- No hay función para controlar a distancia el cuerpo de la cámara. Lo que esta herramienta presenta llega solo hasta una «orientación sobre los valores de ajuste», y los ajustes reales los hace la persona propietaria en su propia cámara.
- La medición se completa dentro del dispositivo y las imágenes no se envían al exterior.

## Premisas honestas (idea que también se muestra en las pantallas)

- En la imagen de la cámara del teléfono inteligente ya está aplicado el balance de blancos automático del propio teléfono. Por eso, no se puede medir directamente la temperatura de color absoluta de la fuente de luz a partir de la imagen.
- La medición de esta herramienta es un método de corrección relativa. Mide cuánto se ve desviado, hacia amarillo / azul y verde / magenta, el «lugar que debería ser blanco» dentro de la pantalla en ese momento, y presenta, como valor a ajustar en la cámara, un valor en la dirección que cancela esa desviación.
- Los valores presentados no son una medición absoluta, sino un «punto de partida para afinar». Esta premisa llega a la persona usuaria en la sección «Advertencia honesta» de la ayuda de operación y en una línea al final del panel de presentación.

## Composición de las pantallas

### Forma general

- En la parte más alta de la pantalla no aparecen título ni texto explicativo (el nombre aparece en el lado del marco de la pantalla). El primer elemento es la fila de pestañas.
- Hay 5 pestañas: **Medición en vivo / Medición desde una foto / Registros y aprendizaje / Ajustes / Ayuda de operación**.
- Los botones de las 5 pestañas se unifican en amarillo. La pestaña seleccionada es amarillo intenso + negrita + contorno oscuro interior, y las no seleccionadas son el mismo amarillo aclarado.
- En la parte más baja de la pantalla se asegura un margen que no se solape con la navegación del sistema del teléfono inteligente (el mayor entre el margen inferior del área segura y 2.5rem).
- **En las pantallas de medición (Medición en vivo / Medición desde una foto) no aparecen textos explicativos.** La guía la asumen los nombres de los botones y las etiquetas de lectura que se les asignan. Los textos explicativos se reúnen en la «Ayuda de operación». Las excepciones son solo las advertencias en las que es necesario impulsar una acción (el aviso cuando la fiabilidad de la lectura es baja) y las notas breves que acompañan a la presentación.
- Los registros y los ajustes se guardan en el lugar de almacenamiento del lado del servidor de la propia pantalla (espacio). No es una construcción que dependa solo del almacenamiento local del navegador, y al cerrar y volver a abrir, permanecen los registros, los ajustes y el aprendizaje.

### Pregunta sobre la cámara al iniciar por primera vez

- En el primer inicio, cuando todavía no se han guardado ajustes, antes de la pantalla principal aparece una pantalla que pregunta por la cámara. No aparece a quienes ya tienen ajustes guardados. También cuando se elige «Otro / General» se trata como ya respondido.
- Composición: encabezado «Cuéntanos qué cámara usas» / 1 línea de explicación (según el fabricante elegido, cambian la forma de mostrar los valores presentados y la terminología de la ayuda. Puede cambiarse después en la pantalla de ajustes) / botones de fabricante (8, en 2 columnas) / campo de entrada del nombre del modelo (opcional) / botón «Empezar con esta cámara».
- Esta pantalla aparece antes que el ajuste de idioma, por lo que se muestra en japonés.
- La pantalla de referencia es `docs/reference/onboarding.jpg`.

### Medición en vivo

- Antes de iniciar: el lugar de la imagen tiene un fondo oscuro y solo aparecen una frase, «Toca el lugar que quieres usar como referencia de blanco.», y el botón «Iniciar la cámara». El elemento de imagen permanece oculto hasta que la imagen empieza a fluir (porque, si se muestra un elemento de imagen vacío, ocurre el accidente de que la marca de reproducción estándar del navegador se muestra estirada).
- Durante el funcionamiento: al tocar la imagen, se mide ese lugar. En el lugar tocado aparece un marcador circular. Durante el funcionamiento, la medición se repite aproximadamente cada 350 milisegundos y la presentación se actualiza cada vez. La posición inicial del punto de medición es el centro de la pantalla, un poco hacia arriba.
- **El botón para detener aparece superpuesto en la parte superior derecha de la imagen.** Si aparece en el borde inferior de la pantalla, se solapa con la navegación del sistema de Android (botón de vista de tareas) y no se puede pulsar.
- Fila de vista previa y captura simultánea: debajo de la imagen se alinean en la misma fila el botón «Mantén pulsado para la vista previa» y, a su derecha, un botón circular de captura (48 píxeles de diámetro).
  - Vista previa al mantener pulsado: solo mientras se pulsa, el aspecto después de la corrección se muestra superpuesto sobre la imagen, acompañado de una insignia con el valor en kelvin que se está presentando. El acercamiento del color de la vista previa también se acerca en la dirección del modo de expresión seleccionado (si es tono cálido, cálido; si es tono frío, frío). No será una forma que ignore el modo y acerque siempre al blanco. El cálculo detallado está en «Cálculo de la vista previa».
  - Captura simultánea: al pulsar el botón de captura, se toman 2 imágenes de la imagen de ese instante. Una tal cual, sin corrección, y otra con la misma corrección que la vista previa. Cuando todavía no hay medición, está en un estado en el que no se puede pulsar, y el motivo aparece debajo del botón. Las 2 imágenes tomadas se muestran una al lado de la otra, cada una puede guardarse en el dispositivo y también hay un botón para borrarlas juntas. Los encabezados son «Sin corrección» y «Con corrección (valor en kelvin)». El procesamiento de la toma tiene como límite un ancho de hasta 1280 píxeles y una calidad JPEG de 0.85. Los detalles están en «Captura simultánea».
- La pantalla de referencia es `docs/reference/live.jpg` (estado antes de iniciar).

### Medición desde una foto

- El texto del lugar para elegir el archivo es «Elige una foto».
- La foto se muestra y el lugar tocado se mide con el mismo método que en la medición en vivo. La presentación aparece en un panel común con la medición en vivo (descrito más adelante). La vista previa al mantener pulsado también funciona igual sobre la foto. La captura simultánea es una función solo de la medición en vivo.
- La pantalla de referencia es `docs/reference/photo.jpg`.

### Panel de presentación (común a Medición en vivo y Medición desde una foto)

Desde antes de la medición, solo se muestra el cambio de modo de expresión (cuando no hay medición, se acompaña de una tarjeta que dice «Todavía no hay medición»). Después de la medición, aparece en el siguiente orden.

1. **Forma de acercar el color (modo de expresión)**: encabezado «Forma de acercar el color (modo de expresión)» y 3 botones: «Blanco como blanco / Tono cálido / Tono frío». Al cambiar, se vuelve a presentar a partir de la misma medición.
2. **Orientación de exposición (para fotografía manual)**: los 3 valores de apertura (valor F) / obturador / sensibilidad ISO aparecen en letra grande. Se acompaña de una nota sobre la construcción. También aparece en pequeño el brillo de la escena (valor de medición de EV).
3. **Grado de desenfoque del fondo**: cambio en 5 niveles (Mostrar hasta el fondo / Cerrar un poco / Estándar / Hacer que el desenfoque funcione / Desenfocar al máximo). El valor inicial se decide a partir de la preferencia de desenfoque de los ajustes. Al cambiarlo, la apertura de la exposición se mueve en consonancia.
4. **Orientación del color**: el valor en kelvin aparece en letra grande (la etiqueta es la denominación de la temperatura de color del fabricante). Se acompaña de una orientación con palabras sobre la región de la luz (ejemplo: cerca de la luz diurna, región entre nublado y sombra). Aparecen una barra de desviación azulado ⇔ amarillento y una frase que expresa con palabras la desviación del punto de medición. Cuando hay tendencia al verde o al magenta, ese hecho también se incluye en una frase. Cuando la fiabilidad de la lectura es baja (la fiabilidad descrita más adelante es inferior a 0.35), aparece una advertencia que impulsa a volver a tocar una parte blanca de brillo tranquilo. Cuando está actuando la corrección por aprendizaje, aparece una línea que lo indica.
5. **Corrección del color y creación de imagen**: la corrección en 2 ejes aparece con la denominación y la notación del fabricante (ejemplo: B4 / G6). Al lado de la corrección hay un botón «Ver cómo ajustarlo en la cámara», con el que puedes moverte a la ayuda de operación. La orientación de creación de imagen aparece con el nombre de la función de creación de imagen del fabricante. También se acompaña de una frase con el motivo de la creación de imagen. Cuando es necesaria una conversión según el fabricante, la nota de conversión aparece cerca de aquí (véase «Notación y conversión por fabricante»).
6. **Botón de registro**: «Cuando lo hayas afinado y te guste, introduce los ajustes». Al pulsarlo, se abre el campo de entrada del registro (descrito más adelante).
7. Debajo del panel aparece, en solo 1 línea, la advertencia honesta: «Los valores presentados son una orientación. Al final, termínalo con la pantalla LCD trasera y con tus ojos.»

## Cálculo de la medición

La medición es un cálculo determinista que se completa dentro del dispositivo. Las entradas son los píxeles de una región circular centrada en el lugar tocado (el radio es el 9 % del lado corto de la imagen) y el brillo medio de toda la pantalla. En la medición en vivo, la imagen se reduce hasta un ancho de 480 píxeles para medir. En la medición desde una foto, la foto se reduce hasta un ancho de 1280 píxeles para medir.

### Desviación del color

- Los valores sRGB de los píxeles se convierten a RGB lineal: `線形 = s/12.92（s ≦ 0.04045 のとき）`, en los demás casos `線形 = ((s + 0.055) / 1.055) ^ 2.4`. Aquí `s` es el valor normalizado de 0 a 1.
- El color medio de la región de medición (RGB lineal) es lr / lg / lb (cada componente se limita con un mínimo de 0.0008).
- Desviación en la dirección amarillenta: `warmBias = clamp(log2(lr / lb) × 0.55, -1, 1)`. + es amarillento.
- Desviación en la dirección verde: `greenBias = clamp(log2(lg / √(lr × lb)) × 0.9, -1, 1)`. + es verde, − es magenta.
- Brillo del punto de medición: `pointLuma = clamp((0.2126×lr + 0.7152×lg + 0.0722×lb) ^ 0.45, 0, 1)`. Se usa para juzgar la orientación de creación de imagen.

### Valor en kelvin

- La base es 5200K (equivalente al ajuste preestablecido de luz diurna). Cuanto más se acerca el punto de medición al amarillo, más baja el kelvin presentado, y cuanto más se acerca al azul, más sube.
- Valor en kelvin de la medición en sí (sin aprendizaje ni modo): `rawKelvin = clamp(100単位に丸めた (5200 − warmBias × 4200), 2500, 10000)`.
- Valor en kelvin presentado: `kelvin = clamp(100単位に丸めた (5200 − warmBias × 4200 + 学習のケルビン補正 + 表現モードの寄せ幅), 2500, 10000)`.
- La orientación con palabras del valor en kelvin aparece en las siguientes franjas.
  - 2800 o menos: región de luz cálida profunda de velas y lámparas incandescentes
  - 3300 o menos: luz cálida cerca del tungsteno (3200K)
  - 4200 o menos: región de luz interior de fluorescentes y LED
  - 4900 o menos: luz cercana a la mañana y la tarde con cielo nublado
  - 5600 o menos: cerca de la luz diurna (5200K) y la luz solar (5500K)
  - 6800 o menos: región entre nublado (6000K) y sombra (7000K)
  - Más que eso: región de luz fría cercana a la sombra y al cielo azul

### Corrección del color (2 ejes)

- Primer eje (azul ⇔ ámbar, + es el lado B): `shiftBA = clamp(丸めた (warmBias × 4) + 学習の第1軸補正, -9, 9)`.
- Segundo eje (verde ⇔ magenta, + es el lado G): `shiftMG = clamp(丸めた (−greenBias × 26 × 0.35) + 学習の第2軸補正, -9, 9)`. En una medición con tendencia al verde sale hacia el lado M, y en una medición con tendencia al magenta sale hacia el lado G.
- Diferenciación de las palabras de la desviación: cuando `|warmBias| < 0.08`, una frase de que no hay desviación; cuando `warmBias > 0`, una frase de tono amarillento; cuando `warmBias < 0`, una frase de tono azulado. Cuando `|greenBias| ≧ 0.12`, el hecho de la tendencia al verde / al magenta se añade a la misma frase.

### Brillo (EV) y fiabilidad

- El brillo medio de toda la pantalla se obtiene muestreando groseramente el conjunto (el paso es el lado corto ÷ 60) y promediando la luminancia del RGB lineal `0.2126×lr + 0.7152×lg + 0.0722×lb`.
- `EV100 = clamp(9 + log2(max(平均輝度, 0.004) / 0.35), 1, 16)`. Es una conversión en la que un brillo medio cerca de 0.35 es EV 9, y como la exposición de la imagen del teléfono inteligente se normaliza, no es un EV absoluto, sino una orientación.
- La fiabilidad es la proporción de «píxeles utilizables» dentro de la región de medición. Un píxel utilizable es un píxel cuyo canal máximo es inferior a 254 y cuyo canal mínimo es mayor que 6 (baja cuando hay muchos blancos quemados y negros aplastados). Cuando la fiabilidad es inferior a 0.35, en el panel de presentación aparece una advertencia que impulsa a volver a tocar.

## Construcción de la exposición

La apertura se decide a partir del grado de desenfoque, y la velocidad de obturación y la sensibilidad ISO se deciden a partir del brillo de la escena (EV100) y de la forma de pensar sobre el ruido.

### Apertura (correspondencia con el grado de desenfoque)

| Grado de desenfoque | Apertura objetivo |
|---|---|
| Mostrar hasta el fondo | F11 |
| Cerrar un poco | F8 |
| Estándar | F5.6 |
| Hacer que el desenfoque funcione | F2.8 |
| Desenfocar al máximo | F1.8 |

Los pasos de apertura que pueden elegirse en la entrada del registro son F1.4／1.8／2.0／2.8／3.5／4.0／5.6／8／11／16／22.

### Obturador e ISO

- Cuando la forma de pensar sobre el ruido es «subir activamente el ISO, partiendo de que se procesará el ruido en el revelado»: el obturador base es 1/125 y el límite superior del ISO es 32000.
- Cuando es «mantener el ruido bajo (ISO con moderación)»: el obturador base es 1/60 y el límite superior del ISO es 6400.
- La construcción sigue este orden. `必要EV = log2(絞り² / 基準シャッター)`, `感度上昇段数 = 必要EV − EV100`.
  1. Cuando el número de pasos de subida de sensibilidad es 0 o menos (sobra luz): el ISO permanece en 100 y el obturador se pone en el paso estándar más cercano a `絞り² / 2^EV100`. La nota tiene el sentido de: «Sobra luz. Con el ISO en el mínimo de 100, puedes conservar con mayor limpieza la gradación del blanco.»
  2. Cuando el ISO necesario (`100 × 2^感度上昇段数`) es igual o inferior al límite superior: el obturador se fija en el obturador base y el ISO se redondea hacia arriba al primer paso estándar que supera el valor necesario. La nota, en el modo activo, tiene el sentido de: «El obturador se ha fijado en el límite de trepidación y la luz que falta se ha ganado con el ISO. Es una construcción que parte de que el ruido puede procesarse en el revelado.»; en el modo de mantenerlo bajo, tiene el sentido de: «El obturador se ha bajado hasta (la base) para mantener el ISO bajo. Si se hace más lento que esto, es fácil que haya trepidación, así que solo se sube el ISO en la parte que falta.»
  3. Cuando ni con el límite superior del ISO basta: el ISO se pone en el límite superior y el obturador se baja hasta el paso estándar más cercano a `絞り² / (2^EV100 × (上限 / 100))`. La nota tiene el sentido de: «El ISO se ha subido hasta el límite superior. Solo en la parte que aun así falta se ha bajado el obturador. Cuidado con la trepidación; con un trípode estarás más tranquilo.»
- Los pasos estándar del ISO son 100／125／160／200／250／320／400／500／640／800／1000／1250／1600／2000／2500／3200／4000／5000／6400／8000／10000／12800／16000／20000／25600／32000.
- Los pasos estándar del obturador son los pasos generales desde 1/8000 hasta 30 segundos (notación fraccionaria como 1/125 y 1/60, y notación en segundos para 1 segundo o más). «El más cercano» es el paso cuya diferencia en logaritmo (log2) es mínima.

### Orientación de creación de imagen (concepto)

La creación de imagen presentada se decide primero por concepto y se convierte al nombre del fabricante mediante la correspondencia de «Notación y conversión por fabricante».

- Cuando el brillo del punto de medición (pointLuma) es mayor que 0.82: tipo fiel. El motivo tiene el sentido de: «Es una escena en la que el punto de medición es bastante brillante. Si quieres contener los blancos quemados y conservar la textura del blanco, el tipo fiel es seguro.»
- Cuando EV100 es inferior a 6.5: tipo neutro. El motivo tiene el sentido de: «En una escena oscura, si subes demasiado el contraste, el blanco se aplasta. Conserva la gradación con el tipo neutro y termina en el revelado.»
- En los demás casos: tipo estándar. El motivo tiene el sentido de: «Si dudas, el tipo estándar. Se equilibra el brillo del blanco y la firmeza del conjunto.»

## Cálculo de la vista previa

- La vista previa es una visualización que aplica a toda la imagen la ganancia de canal que hace que el punto de medición se vea como un blanco / gris neutro. La ganancia se fija con la medición del momento en que empieza la vista previa, y mientras se pulsa, la imagen no tiembla con las actualizaciones de la medición. El redibujado se limita a aproximadamente 11 fotogramas por segundo y el procesamiento se hace hasta un ancho de 480 píxeles.
- Cálculo de la ganancia (el RGB lineal del color medio del punto de medición es lr / lg / lb, y su media es avg):
  - Ganancia bruta: `rawR = avg / lr`, `rawG = avg / lg`, `rawB = avg / lb`. Se normaliza con base en el verde (cada ganancia se divide por rawG).
  - Añadido de la corrección del color: `ba = shiftBA × 0.022`, `mg = shiftMG × 0.02`. Acercamiento del modo de expresión: `tint = モードの寄せ幅 × 0.00012`.
  - `r = clamp(rawR × (1 − ba × 0.6) × (1 + tint), 0.55, 1.9)`
  - `g = clamp(rawG × (1 + mg), 0.55, 1.9)`
  - `b = clamp(rawB × (1 + ba) × (1 − tint), 0.55, 1.9)`
- Las ganancias extremas provocan recortes y ruptura del color, por lo que se mantienen entre 0.55 y 1.9.

## Captura simultánea

- La captura simultánea es una función de la medición en vivo. A partir del fotograma de imagen de ese instante se toman 2 imágenes: una sin corrección y otra corregida con la misma ganancia que la vista previa (hasta un ancho de 1280 píxeles, calidad JPEG 0.85).
- Las 2 imágenes se muestran en ese lugar una al lado de la otra y cada una puede guardarse en el dispositivo. El par permanece solo dentro de la pantalla hasta que se adjunta a un registro y se guarda, y cuando se adjunta y se guarda, se consume (desaparece de la pantalla).
- Las 2 imágenes adjuntas a un registro se guardan en el lado del servidor junto con el registro y también se muestran una al lado de la otra en la lista de registros. A la imagen con corrección se le añade, cada vez que se muestra, la advertencia «Aproximación del lado del teléfono inteligente». Cuando se elimina un registro, las imágenes adjuntas también se eliminan con él.

## Modos de expresión (forma de acercar el color)

- Los 3 modos de expresión están siempre activos y al inicio es «Blanco como blanco». El cambio de modo se muestra desde antes de la medición.
- La amplitud de acercamiento estándar es: Blanco como blanco = 0K, Tono cálido = +400K, Tono frío = −400K. La amplitud de acercamiento se suma al kelvin presentado y también se refleja, en la misma dirección, en el acercamiento del color de la vista previa.
- La amplitud de acercamiento se ajusta con el aprendizaje (véase «Cálculo del aprendizaje»). Cuando el aprendizaje está actuando, se usa la amplitud de acercamiento ajustada.

## Notación y conversión por fabricante

Los valores presentados en sí (kelvin, corrección en 2 ejes, exposición) son comunes a todos los fabricantes. Lo único que difiere es «cómo se llama ese valor en el lado de la cámara y dónde se ajusta». Mientras no se ha seleccionado fabricante (Otro / General), aparece con términos generales (temperatura de color, corrección del tono de color) y no se afirma la denominación de un fabricante concreto.

| Fabricante | Denominación de la temperatura de color | Denominación de la corrección | Denominación de la creación de imagen | Nombres de creación de imagen (tipo fiel / tipo neutro / tipo estándar) |
|---|---|---|---|---|
| Canon | Balance de blancos (especificación K) | Desplazamiento WB | Estilo de imagen | Ajuste fiel / Neutral / Estándar |
| Nikon | Balance de blancos (especificación de temperatura de color) | Ajuste fino del balance de blancos | Picture Control | Plano / Neutral / Estándar |
| Sony | Balance de blancos (especificación de temperatura de color) | Corrección del tono de color | Aspecto creativo | FL (similar a película) / NT (neutral) / ST (estándar) |
| Fujifilm | Balance de blancos (ajuste de temperatura de color) | Desplazamiento WB | Simulación de película | ETERNA / Cine (o PRO Neg. Std) / PRO Neg. Std / PROVIA / Estándar |
| OM System | Balance de blancos (CWB) | Corrección del balance de blancos | Modo de imagen | Muted / Natural (acabado débil) / Natural |
| Panasonic | Balance de blancos (especificación de temperatura de color) | Ajuste fino del balance de blancos | Estilo de foto | Plano / Natural / Estándar |
| Leica | Ajuste de temperatura de color | Corrección del color (sin entrada numérica) | Modo de película | Natural / Natural / Estándar |
| Otro / General | Temperatura de color | Corrección del tono de color | Ajuste de creación de imagen | Tipo fiel / Tipo neutro (bajo contraste) / Tipo estándar |

La visualización de la corrección es: en el primer eje, el lado B es positivo (ejemplo: B4) y el lado A es negativo (ejemplo: A2); en el segundo eje, el lado G es positivo (ejemplo: G6) y el lado M es negativo (ejemplo: M1); cuando ambos son 0, es «±0».

### Fabricantes que pueden convertirse tal cual

- En Canon, Nikon y Panasonic, tanto el nombre del eje como su dirección son iguales a los de la presentación de la herramienta, por lo que pueden convertirse tal cual. La temperatura de color de Canon es de 2500 a 10000K, en pasos de 100K.
- En las pantallas de corrección de Nikon y Panasonic, arriba se muestra G y abajo M, y el hecho de que arriba y abajo están invertidos respecto a la visualización M/G de la herramienta se advierte en la ayuda.

### OM System (redondeo al límite superior)

- La denominación de la especificación de temperatura de color es CWB y el rango de ajuste es de 2000 a 14000K. La presentación de la herramienta está dentro de este rango.
- La corrección es hasta ±7 en cada eje. Cuando la presentación supera ±7, el valor redondeado (el valor contenido en ±7) se anota cerca de la presentación en la pantalla de medición.

### Sony (límite superior de la temperatura de color)

- El rango de ajuste de la temperatura de color es de 2500 a 9900K. Cuando la presentación de la herramienta supera 9900K, en la pantalla de medición aparece un aviso de que debe ajustarse a 9900K.
- Los pasos del valor de corrección (filtro de color) son más finos que el número de pasos de la herramienta, y como orientación, primero se introduce el mismo número. El máximo de cada eje es 7. No está confirmado si el número de pasos de la herramienta y el valor de Sony coinciden por completo en su efecto, y ese hecho se indica expresamente en la ayuda.

### Fujifilm (conversión a R/B)

- La pantalla de corrección tiene 2 ejes, R (rojo ⇔ cian) y B (azul ⇔ amarillo), y los ejes difieren de la presentación de la herramienta (azul ⇔ ámbar, magenta ⇔ verde). Los valores R / B convertidos se anotan cerca de la presentación en la pantalla de medición.
- La conversión es la idea de girar los 2 ejes 45 grados y trasladarlos a las coordenadas R/B. Con la cantidad B = cantidad del lado B del primer eje, la cantidad A = cantidad del lado A, la cantidad G = cantidad del lado G del segundo eje y la cantidad M = cantidad del lado M:
  - `R ＝ (A量 − B量) ＋ (M量 − G量)`
  - `B ＝ (B量 − A量) ＋ (M量 − G量)`
  - R y B se contienen, cada uno, entre −9 y +9.
- Ejemplos de cálculo:
  - Presentación «B4» → R −4, B +4
  - Presentación «G6» → R −6, B −6
  - Presentación «B4, G6» → R −9 (en el cálculo es −10, pero se contiene en el límite inferior de −9), B −2
  - Presentación «A2, M1» → R +3, B −1
- Sobre esta conversión, no se ha confirmado una tabla de conversión oficial de Fujifilm, y en la ayuda se indica expresamente que debe tratarse como una orientación y ajustarse mientras se mira el acabado.

### Leica (acercamiento a la temperatura de color)

- En los modelos principales no hay un apartado para introducir numéricamente la cantidad de corrección. La dirección azul ⇔ ámbar es la propia dirección de la temperatura de color, por lo que se acerca moviendo el valor del ajuste de temperatura de color. La temperatura de color después del acercamiento se anota cerca de la presentación en la pantalla de medición.
- El cálculo del acercamiento suma y resta en mired, con 1 paso = aproximadamente 5 mired: `寄せた色温度 ＝ 100単位に丸めた (1,000,000 / (1,000,000 / 提示ケルビン ＋ 第1軸の段階 × 5))`, y el rango se contiene entre 2000 y 11500K.
  - Ejemplo: 5100K, B4 → aproximadamente 4600K.
- La dirección magenta ⇔ verde no puede acercarse con la temperatura de color. En la pantalla de medición y en la ayuda aparece que se acerca solo la parte que puede acercarse con la temperatura de color y que el resto se ajusta en el ajuste posterior a la fotografía.
- El rango del ajuste de temperatura de color es de 2000 a 11500K, y la presentación de la herramienta está dentro de este rango.

### Tratamiento de los modelos en los que no puede especificarse directamente el valor en kelvin

- No se persigue una delimitación por modelo. El procedimiento alternativo se unifica con esta redacción: «Si en el menú hay [temperatura de color], úsala. Si no la hay, sigue el procedimiento de ajuste preestablecido + corrección». Es una forma en la que quien lo usa mira el menú de su propia cámara y juzga.
- El esqueleto del procedimiento alternativo es elegir como base el ajuste preestablecido más cercano a la presentación y acercar la diferencia restante con la corrección. La orientación sobre la temperatura de color de los ajustes preestablecidos está, por fabricante, en los borradores de ayuda (`docs/help/`).

## Registros y aprendizaje

### Entrada de registros

- El campo de entrada del registro se abre con los valores presentados ya introducidos. Es una forma en la que la persona propietaria los corrige a los valores que realmente ajustó y le gustaron, y los guarda.
- Apartados: escena (cadena de texto obligatoria, ejemplo: un edificio blanco por la tarde) / temperatura de color (valor en kelvin) / sensibilidad ISO / primer eje y segundo eje de la corrección del color (con la notación del fabricante, de −9 a +9) / apertura (elegir entre los pasos de valor F estándar) / velocidad de obturación (elegir entre los pasos estándar) / ajuste de creación de imagen (elegir entre los nombres de creación de imagen de ese fabricante) / nota (opcional).
- Cuando hay 2 imágenes de captura simultánea, aparece una casilla «Adjuntar las 2 imágenes de la captura simultánea a este registro» (el estado inicial es el lado de adjuntar). Si se adjuntan, las 2 imágenes se guardan junto con el registro.
- En el registro también se guardan valores que no aparecen en la superficie: el modo de expresión de ese momento, el valor en kelvin presentado (con aprendizaje y modo) y el valor en kelvin de la medición en sí (sin aprendizaje ni modo). Serán el material del aprendizaje.

### Lista de registros

- Se ordenan del más nuevo al más antiguo. En cada registro aparecen: nombre de la escena / fecha / modo de expresión / una línea con los valores de ajuste (apertura, obturador, sensibilidad ISO, valor en kelvin, corrección en 2 ejes, nombre de creación de imagen) / diferencia entre lo presentado y lo adoptado (cuando hay un valor en kelvin presentado) / las 2 imágenes adjuntas (una al lado de la otra) / nota / botón de eliminar. Al eliminar, las imágenes adjuntas también se eliminan con él.

### Estado del aprendizaje

- Al principio de la pantalla de Registros y aprendizaje aparece una tarjeta del estado del aprendizaje. Su contenido es: número de registros / número de registros que pueden compararse con los valores presentados / hábito de kelvin (cuántos kelvin conviene acercar respecto a lo presentado para que guste la tendencia) / hábito de corrección del color (mediana de los 2 ejes) / amplitud de acercamiento de los modos de expresión (tono cálido y tono frío, y si ha sido ajustada por el aprendizaje, ese hecho) / ajuste de creación de imagen que se usa a menudo.
- Cuando el aprendizaje está desactivado en los ajustes, se indica expresamente que los registros permanecen, pero las correcciones no se reflejan.

### Cálculo del aprendizaje (en el lado del servidor, agregado a partir de todos los registros guardados)

- Hábito de kelvin: para los registros de «Blanco como blanco», es la mediana de «valor en kelvin adoptado − valor en kelvin presentado». Cuando no hay registros de «Blanco como blanco», se sustituye por la mediana, para todos los registros, de «valor en kelvin adoptado − (valor en kelvin de la medición en sí + amplitud de acercamiento estándar de ese modo)». Se redondea a unidades de 50 kelvin.
- Hábito de corrección del color: es la mediana, tal cual, de los valores de corrección adoptados en todos los registros (por separado para los 2 ejes). Se suma a la corrección presentada redondeada a un número entero.
- Amplitud de acercamiento de los modos de expresión: para cada modo, la mediana de «valor en kelvin adoptado − (valor en kelvin de la medición en sí + hábito de kelvin + amplitud de acercamiento estándar)» se suma a la amplitud de acercamiento estándar. Se redondea a unidades de 50 kelvin, y la propia amplitud de acercamiento se contiene en el rango de ±800 kelvin desde el neutro. La amplitud de acercamiento de «Blanco como blanco» permanece en 0.
- Creación de imagen que se usa a menudo: es el ajuste de creación de imagen elegido más veces entre los registros.
- Solo cuando el aprendizaje está activado, estas correcciones se reflejan automáticamente en la presentación. Cuando el aprendizaje está desactivado, las correcciones son 0 y en la amplitud de acercamiento de los modos se usa el valor estándar (la propia amplitud de acercamiento actúa incluso desactivada).

### Forma de los datos

- Registro (1 unidad): escena / modo de expresión / valor en kelvin adoptado / 2 ejes de corrección / apertura / obturador / sensibilidad ISO / nombre de creación de imagen / valor en kelvin presentado (puede no haber) / valor en kelvin de la medición en sí (puede no haber) / lugar de almacenamiento de las 2 imágenes de captura simultánea (solo en los registros adjuntos) / nota / fecha y hora de registro.
- Ajustes (se conserva solo 1 unidad): fabricante / nombre del modelo / forma de pensar sobre el ruido / preferencia de desenfoque / presencia o ausencia de aprendizaje / idioma de visualización / fecha y hora de actualización. Si los ajustes están guardados o no será el criterio para mostrar o no la pregunta al iniciar por primera vez.

## Ajustes

Los apartados son los siguientes 6. Al guardar, se registran en el lado del servidor y permanecen aunque se vuelva a abrir.

- Fabricante (8 opciones)
- Nombre del modelo (opcional)
- Forma de pensar sobre el ruido (2 opciones: subir activamente el ISO, partiendo de que se procesará el ruido en el revelado / mantener el ruido bajo (ISO con moderación))
- Preferencia de desenfoque (desenfocar mucho / normal / enfocar todo)
- Aprendizaje (cambio entre usar / no usar)
- Idioma de visualización (japonés / inglés)

Valores iniciales (cuando todavía no se ha guardado nada): el fabricante es Otro / General, el nombre del modelo está vacío, la forma de pensar sobre el ruido es «Subir activamente el ISO», la preferencia de desenfoque es «Normal», el aprendizaje se usa y el idioma de visualización es japonés.

Al cambiar el fabricante, la notación de los valores presentados y la guía de la ayuda se redactarán siguiendo las denominaciones y los menús de ese fabricante. Mientras sea Otro / General, se redactará con términos generales. La preferencia de desenfoque corresponde al valor inicial del grado de desenfoque del panel de medición (desenfocar mucho → Hacer que el desenfoque funcione, normal → Estándar, enfocar todo → Mostrar hasta el fondo).

## Ayuda de operación

Todos los textos explicativos se reúnen aquí. La composición es la siguiente.

- Al principio aparece la explicación de esta herramienta (el mismo contenido que la explicación que estaba en la parte superior de la pantalla).
- Continúa la guía del fabricante y el nombre del modelo seleccionados.
- Tarjeta de «Orden para introducir los ajustes»: 1. Ajustar la apertura, la velocidad de obturación y la sensibilidad ISO (modo M) / 2. Ajustar la temperatura de color (denominación del fabricante) / 3. Ajustar con precisión con la corrección (denominación del fabricante) / 4. Elegir la creación de imagen (denominación del fabricante) / 5. Hacer una foto de prueba, comprobar el blanco en la pantalla LCD trasera y, si gusta, registrarlo en esta herramienta.
- Texto por fabricante: cómo ajustar la temperatura de color / cómo ajustar la corrección del color / ajuste de creación de imagen / cómo ajustar la exposición / procedimiento alternativo cuando no puede especificarse directamente. El texto correcto es el borrador de `docs/help/`, y el borrador del fabricante seleccionado entra tal cual (la sección «Fuentes» del borrador es un registro de verificación y no aparece en la pantalla). Cuando es Otro / General, aparece un procedimiento redactado con terminología común a los fabricantes (exposición / temperatura de color / con ilustración de los 2 ejes de corrección / creación de imagen / procedimiento alternativo).
- Al final aparecen la sección de explicación de EV y la sección de advertencia honesta (la premisa del balance de blancos automático del lado del teléfono inteligente, que los valores presentados son un punto de partida y que el juicio final corresponde a los ojos de la persona propietaria).
- Por último, aparece una sección titulada «Si la cámara no se inicia». Su texto es el siguiente. «Si pulsas “Iniciar cámara” y la cámara no se inicia, comprueba en los Ajustes de tu teléfono → Aplicaciones → Muse que la cámara esté activada. Una vez que el acceso se ha denegado, la pantalla no puede volver a pedírtelo, así que hay que cambiarlo en los ajustes. Después de activarla, vuelve a abrir la aplicación Muse e inténtalo de nuevo. En Android, selecciona “Permitir solo mientras se usa la aplicación” para el permiso de cámara.»
- La pantalla de referencia es `docs/reference/help-canon.jpg` (en el caso de Canon).

## Idioma

- El idioma de las pantallas es japonés e inglés. Cambia con el idioma de visualización de los ajustes, se guarda y permanece aunque se vuelva a abrir. Solo la pantalla de la pregunta sobre la cámara al iniciar por primera vez es en japonés, porque aparece antes que el ajuste de idioma.
- Las denominaciones del fabricante y los nombres de creación de imagen cambian, también en inglés, a las denominaciones de cada fabricante. El borrador del texto de ayuda tiene como máster el japonés, y en las pantallas en inglés, para Canon y para General aparecen textos de procedimiento en inglés (la traducción de los borradores de los demás fabricantes es un ámbito que asume el Muse que lo construye, según el idioma de su persona usuaria).

## Comparación con las pantallas de referencia

Los detalles del aspecto que no pueden escribirse por completo con palabras tienen su respuesta correcta en las pantallas de referencia incluidas. Después de construirlo y después de reflejar una actualización, existe como acabado un proceso de comparar cada pantalla con la pantalla de referencia y corregir lo que se desvíe.

| Pantalla de referencia | Pantalla |
|---|---|
| reference/onboarding.jpg | Pregunta sobre la cámara al iniciar por primera vez |
| reference/live.jpg | Medición en vivo (antes de iniciar) |
| reference/photo.jpg | Medición desde una foto |
| reference/records.jpg | Registros y aprendizaje |
| reference/settings.jpg | Ajustes |
| reference/help-canon.jpg | Ayuda de operación (Canon) |
