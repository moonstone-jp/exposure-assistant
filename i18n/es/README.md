# Asistente de exposición

Es una herramienta de medición en el teléfono inteligente para quienes deciden por sí mismos los ajustes de su cámara. Al tocar el lugar que quieres usar como referencia de blanco, en la imagen de la cámara del teléfono inteligente o en una foto que ya tienes, aparece una orientación sobre los valores que debes ajustar en tu propia cámara.

La protagonista es la exposición. Los tres valores de apertura, velocidad de obturación y sensibilidad ISO aparecen en el tamaño más grande. La temperatura de color y la corrección del color aparecen detrás, como un toque de expresión.

- La presentación aparece con la terminología del fabricante de tu cámara. Los fabricantes compatibles son los 7 siguientes: Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica. Cuando el eje de corrección difiere según el fabricante, también se presenta el valor convertido.
- Hay 3 formas de acercar el color (modos de expresión): «Blanco como blanco», «Tono cálido» y «Tono frío».
- Los ajustes que hayas afinado en el lugar y te hayan gustado quedan como registros, y cuando se acumulan registros, aprende tus hábitos y los refleja en la siguiente presentación.
- No controla a distancia el cuerpo de la cámara. Solo puede presentar una orientación sobre los valores de ajuste. Como en el teléfono inteligente también actúa el balance de blancos automático, los valores presentados no son una medición absoluta, sino un «punto de partida para afinar», y es una herramienta en la que el juicio final lo haces con tus propios ojos.

Tu pantalla se crea como un espacio de Muse. Es una forma en la que, dentro de tu Muse habitual, se añade una herramienta solo para ti. No necesitas instalar otra aplicación. La medición se completa dentro del dispositivo y las imágenes no se envían al exterior.

Gestión: moonstone (gestión personal)
Licencia: Apache License 2.0 (`LICENSE` incluido)

> Muse es un servicio de Meta. El Asistente de exposición es una herramienta no oficial que moonstone crea a título personal y no tiene relación con Meta.

## Para instalarlo

Primero, lee la guía para quienes lo instalan.

- **Guía de instalación: [SKILL.md](SKILL.md)**
- Los detalles de cómo se construye están en la especificación [docs/RECIPE.md](docs/RECIPE.md).

La instalación comienza cuando la propia persona usuaria le dice a su Muse, con sus propias palabras, que quiere instalarlo. Tu Muse creará la pantalla como tu espacio, confirmando paso a paso.

## Cómo incorporarlo

Este lugar se distribuye en el formato de Agent Skills (un conjunto cuyo punto de entrada es `SKILL.md`).

Coloca la carpeta completa que contiene `SKILL.md` en el lugar de habilidades de tu agente. El nombre del lugar difiere según el agente (por ejemplo, en Claude Code sería un lugar como `~/.claude/skills/exposure-assistant/`). Coloca también el `docs/` incluido, sin cambiar la disposición de las carpetas.

## Contenido

| Lugar | Contenido |
|---|---|
| `SKILL.md` | Punto de entrada. Guía y normas de la herramienta |
| `docs/RECIPE.md` | Especificación (requisitos de las pantallas, cálculos de medición, exposición y aprendizaje, notación y conversión por fabricante, proceso de comparar y corregir) |
| `docs/help/` | Borradores de ayuda por fabricante (para 7 fabricantes e índice). Texto de la pantalla de ayuda |
| `docs/reference/` | Pantallas de referencia (6 capturas de pantalla del dispositivo real de la persona que propuso la idea) |
| `docs/updates/` | Documentos de actualización por versión (forma completa actual de las partes que cambiaron) |
| `version.json` | Versión actual |
| `CHANGELOG.md` | Registro de cambios |

## Acerca de las versiones

La versión se publica en `version.json` y el registro de cambios se coloca en `CHANGELOG.md`.

El trato de las actualizaciones se decide una sola vez en los ajustes iniciales. Si se decide que puede ser automático, en adelante las actualizaciones se reflejarán sin preguntar y se avisará cada vez que terminen. Si no, cuando haya una versión nueva, el Muse que lo instaló lo propondrá a la persona usuaria y lo reflejará después de obtener su aceptación. Al actualizar, se leen los documentos de actualización por versión (`docs/updates/`) y se llega hasta comparar la pantalla con la especificación y las pantallas de referencia y corregir lo necesario.

## Gestión

Gestión: moonstone (gestión personal)
