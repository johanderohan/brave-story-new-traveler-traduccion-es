# Brave Story: New Traveler — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)
Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/psp/brave-story-new-traveler)**.

Traducción al **castellano de España** de *Brave Story: New Traveler* para PSP, a partir de la edición estadounidense en inglés. Tatsuya emprende un viaje por Visión para cambiar el destino de su amiga Miki.

**[Descargar el parche v1.0](../../releases/download/v1.0/Brave.Story.New.Traveler.ES.v1.0.xdelta)** · [Todas las descargas](../../releases/tag/v1.0)

## Cómo jugar

1. Prepara una copia limpia de la ISO estadounidense **ULUS-10279, versión 1.01**. Si la tienes comprimida como CSO, conviértela primero en ISO.
2. Comprueba el tamaño y el MD5 de la tabla. Si no coinciden, no apliques el parche.
3. Descarga únicamente **Brave.Story.New.Traveler.ES.v1.0.xdelta** para traducir el juego principal.
4. Abre [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases), selecciona la ISO y el parche y guarda el resultado en otro archivo. Conserva el original.
5. Comprueba el MD5 del resultado y abre la nueva ISO en PPSSPP.

| ISO | Bytes | MD5 |
|---|---:|---|
| Original USA 1.01 | 193.331.200 | `0b69495ad8303f51dba079cfc9b97cc8` |
| Castellano v1.0 | 193.331.200 | `c6672c0751e1cddf477a9d05260fd416` |

También puedes usar xdelta3 desde una terminal.

```sh
xdelta3 -d -s "Brave Story - New Traveler (USA).iso" Brave.Story.New.Traveler.ES.v1.0.xdelta "Brave Story - New Traveler (ES).iso"
```

SHA-256 del parche principal · `a6b08336b550d99aaa9ee1d1ff5df1afa4b81c8b165150e9d4084f3b70ed57aa`

## Qué incluye la versión 1.0

- Historia, conversaciones opcionales, respuestas, acertijos, pistas de viaje y subtítulos de las escenas.
- Menús, combate, equipo, técnicas, bestiario, misiones, tiendas, mapa y textos de la Red de pinzones.
- Tildes, diéresis, eñes, signos de apertura y comillas españolas en la fuente del juego. Se mantienen los colores y el sombreado originales.
- Cartelas de los capítulos, rótulos de combate, indicadores de PS y PV, mapamundis y créditos.

Se conservan las voces, los logotipos, los nombres propios y los letreros ambientales que forman parte del decorado. Los cuadros del sistema de PSP dependen del idioma de la consola o del emulador.

## Estado y pruebas

**En revisión.** Traducción y revisión asistidas por IA, sin revisión humana independiente. Se han comprobado las referencias, los controles de texto, las capacidades de los recursos y los cambios gráficos en la ISO reconstruida. El parche se ha vuelto a aplicar al original y se ha comparado el resultado byte a byte.

Se ha probado en PPSSPP 1.20.4 para Linux con renderizado por software. Las pruebas incluyen dos ciclos de la presentación, partida nueva, nombres, opciones del prólogo, mapa, inventario, guardado y carga tras reiniciar, combate completo, experiencia, botín y regreso al mapa. Durante el desarrollo se ha jugado hasta la villa de Lanka y se han probado compras y ventas. En la imagen publicada también se han comprobado las transacciones mediante una prueba dirigida. Se ha accedido al epílogo y los créditos mediante saltos de depuración en una candidata previa. Sus textos, gráficos y rutinas de reproducción coinciden con los de la versión publicada.

Quedan pendientes una partida completa de principio a fin, la verificación en PSP física y la comunicación entre dos consolas. No se han recorrido todas las misiones, combinaciones de equipo ni variantes de diálogo. Si ves una errata o un fallo, [abre una incidencia](../../issues) indicando la zona, los pasos y, si puedes, una captura.

## Extra opcional · Caza de aves

«Enviar juego» envía la aplicación independiente original en inglés. Para jugar a esa aplicación en castellano en PPSSPP, puedes crear un **EBOOT.PBP** aparte desde tu propia ISO. Estos pasos son independientes de la traducción del RPG.

1. Aplica `Pinzones.Preparar.xdelta` a **otra copia de la ISO USA limpia**. Guarda el resultado como `extraccion.iso`. Su MD5 es `ad776fbe560fd05731e0fad65fc3c587`.
2. En las herramientas de desarrollador de PPSSPP 1.20.4, activa el volcado del EBOOT.BIN descifrado al iniciar el juego. Conserva cualquier volcado anterior que quieras guardar. Inicia `extraccion.iso`, cierra el emulador y desactiva el volcado.
3. Busca `ULUS10279_EBOOT.BIN` en la carpeta `PSP/SYSTEM/DUMP` de la tarjeta emulada. Comprueba que mide 4.833.936 bytes y tiene MD5 `7e66b42476740a77ff7f0b68ac6b846f`.
4. Aplica `Pinzones.ES.v1.0.xdelta` a ese archivo y guarda el resultado como `EBOOT.PBP` en una carpeta nueva. Su MD5 es `8f8160e6dc82e7a7d518db69f54d10cf`. Ábrelo en PPSSPP.

La aplicación independiente conserva la misma identificación del juego. Haz una copia de seguridad de las partidas antes de probarla. Se han probado la ayuda, la captura de un pinzón, los resultados y la jaula. La función inalámbrica queda sin comprobar.

## Aviso

Proyecto de aficionados, sin ánimo de lucro y sin relación con Game Republic, XSEED ni los titulares de los derechos. Solo se distribuyen parches diferenciales. Necesitas tu propia copia del juego. Los derechos de la obra original pertenecen a sus titulares. Para solicitar la retirada, puedes abrir una incidencia en este repositorio.
