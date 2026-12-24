# datitles

Títulos para DaVinci Resolve: créditos que suben, tarjetas de inicio, cintillos, un efecto de
película con halo, grano, viñeta y gate weave, un zoom in o zoom out con curvas y punto ancla, un
crash zoom, barras de cine con las relaciones de aspecto de película y un marco negro.
Escribes el texto, sueltas el título en la línea de tiempo y la animación dura lo que dure el clip.

![Un cuadro de créditos hecho con datitles](docs/preview.png)

## qué trae

| En Resolve | Qué hace |
|---|---|
| Titles > Datitles > datitles creditos | créditos que suben de abajo hacia arriba |
| Titles > Datitles > datitles inicio | tarjetas centradas que entran y salen con fade |
| Titles > Datitles > datitles clasico | los créditos en blanco sobre negro, a una columna |
| Titles > Datitles > datitles papel | los créditos en tinta sobre papel crema |
| Titles > Datitles > datitles cintillo | nombre y cargo en el tercio inferior |
| Effects > Datitles > datitles pelicula | halo por canal, grano, viñeta y gate weave |
| Effects > Datitles > datitles zoom | zoom in o zoom out con curva y punto ancla |
| Effects > Datitles > datitles crash zoom | zoom out rápido con motion blur |
| Effects > Datitles > datitles barras | barras de cine arriba y abajo o a los lados |
| Effects > Datitles > datitles marco | marco negro por los cuatro lados |

Los títulos son dos Fuses de Lua (`Fuses/`) envueltos en plantillas de Fusion. La película, los
zooms, las barras y el marco usan solo nodos de Fusion. Todo es Lua y nodos nativos (sin DCTL ni OFX), así que corre en
Resolve gratis y en Studio.

## instalar

macOS o Linux:

```sh
git clone https://github.com/donutinit/datitles
cd datitles
./install.sh
```

En Windows copia a mano, dentro de
`%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\`:

- los dos archivos de `Fuses\` a `Fuses\`
- la carpeta `Templates\Edit\Titles\Datitles` a `Templates\Edit\Titles\`
- la carpeta `Templates\Edit\Effects\Datitles` a `Templates\Edit\Effects\`

Reinicia Resolve. Los títulos quedan en Effects > Toolbox > Titles > Datitles, y los efectos en
Effects > Toolbox > Effects > Datitles. Si tenías la versión 0.1, borra el
`Templates\Edit\Titles\datitles.setting` suelto (`install.sh` lo hace solo).

Las fuentes son todas de Google Fonts, con licencia OFL:

- créditos, inicio y cintillo: League Gothic, Newsreader e IBM Plex Mono
- clásico: Cormorant y Courier Prime
- papel: Bebas Neue, Lora e IBM Plex Mono

Si no las tienes instaladas, cámbialas en Tipografía.

No va en `.drfx` porque ese paquete solo instala plantillas: los Fuses viven en otra carpeta y no
hay forma documentada de que Resolve los saque del paquete.

## cómo se escriben los créditos

Créditos, inicio, clásico y papel usan el mismo texto, una línea por cosa:

| Escribes | Sale |
|---|---|
| `# Título` | título grande en el color del título; varias líneas `#` seguidas forman un solo título |
| `## Fin` | cierre en display mediano |
| `Dirección \| Nombre Apellido` | fila con el rol y el nombre |
| `\| Nombre Apellido` | solo el nombre, en la columna del nombre |
| `Fotografía e iluminación` | línea centrada en mono, para departamentos y notas |
| `> Gracias a todos` | comentario en la fuente de texto, tal como lo escribes; varias líneas `>` seguidas forman un párrafo |
| línea vacía | separa bloques |

```
# Título
# de la película

Dirección | Nombre Apellido
Guion | Nombre Apellido

> Gracias a todas las personas
> que hicieron posible esta película.

Fotografía e iluminación
Dirección de fotografía | Nombre Apellido
Data manager | Nombre Apellido

## Fin

Ciudad, País
```

Los roles y nombres largos parten línea dentro de su columna. En inicio, cada bloque es una
tarjeta. `ejemplos/ejemplo.txt` trae unos créditos completos para copiar y adaptar.

## créditos

- **Animación.** Con "Todo el clip", el rollo entra por abajo en el primer cuadro y sale por
  arriba en el último: para ir más lento, alarga el clip. Con "Manual" manda el slider Progreso
  (0 a 1), que puedes animar con keyframes.
- **Rollo.**
  - Bordes difuminados: las líneas se desvanecen al entrar y al salir, a lo largo del porcentaje
    del alto que pidas (0 lo apaga).
  - Detener el cierre: el último bloque sube hasta el centro, se queda la pausa que pidas y se va
    con fade. Si quieres que se detengan juntos "Fin" y la ciudad, escríbelos sin línea vacía
    entre ellos.
  - Píxeles enteros: el rollo avanza un número entero de píxeles por cuadro, así cada cuadro es el
    anterior movido y los trazos finos no titilan. La consola dice cuánto debe durar el clip para
    que cuadre.
- **Tipografía.** Las tres fuentes, cada una con su estilo, y Mayúsculas: prendido, los títulos,
  el cierre y los departamentos van en mayúsculas; apagado, salen como los escribes (útil para
  marcas como "iPhone"). Roles, nombres y comentarios nunca se cambian.
- **Medidas.** Filas a dos columnas (rol a la izquierda, nombre a la derecha) o a una (el rol
  chico arriba y el nombre abajo, centrados). El texto se mide en porcentaje del alto del cuadro
  y todo lo demás en múltiplos del texto, así que al cambiar el tamaño se escala todo junto.
- **Colores.** Fondo, título, nombres y cierre, roles y mono. Apaga "Fondo sólido" para usar los
  créditos encima de otro clip.

Para un ritmo de lectura cómodo (unas dos filas por segundo), el Fuse escribe en la consola
(Workspace > Console) cuántos segundos debería durar el clip.

## inicio

Las tarjetas van una tras otra en el mismo clip. Cada una entra con fade, se queda y sale con
fade, encima del clip de abajo (el fondo sólido viene apagado). Fade es la duración de cada fade
en segundos. Con el reparto "Según texto", cada tarjeta dura según lo que tarda en leerse; con
"Igual", todas duran lo mismo. La consola dice cuánto conviene que dure el clip.

Las filas vienen a una columna. `ejemplos/inicio.txt` trae unas tarjetas de ejemplo.

## clásico y papel

Son los créditos con otro look; todos los controles son los mismos. El clásico va en blanco sobre
negro, con Cormorant, Courier Prime y a una columna. El de papel va en tinta sobre crema, con
Bebas Neue, Lora e IBM Plex Mono.

## cintillo

Nombre y cargo en el tercio inferior. El nombre va en display y el cargo en mono, como los
títulos y los departamentos de los créditos. Entra al principio del clip y sale al final: con
"Fade" solo aparece, con "Sube" además sube un poco. En Posición eliges la alineación, el margen
lateral y la altura. Con Mayúsculas apagado, nombre y cargo salen como los escribes.

## película

Un efecto para que los títulos (o todo el cuadro) se vean filmados. Está hecho solo con nodos de
Fusion:

- **Suavidad.** Un desenfoque leve de toda la imagen, para que el texto no se vea tan nítido
  como un gráfico de computadora.
- **Halo.** Las partes que pasan el umbral se difuminan por canal y se suman encima. En película,
  la luz rebota en la base y vuelve a exponer primero la capa roja, por eso el rojo viene más
  fuerte que el verde y el azul casi apagado. Cada canal tiene su tamaño y su fuerza.
- **Grano.** El Film Grain de Fusion, después del halo para que el halo también tenga grano.
  Fuerza, tamaño, aspereza y saturación: en 0 el grano es monocromo y en 1, a color.
- **Viñeta.** Las orillas hacia negro, fuera de una elipse suave. Intensidad, tamaño y suavidad.
- **Gate weave.** El cuadro entero se mueve muy poco, al azar y despacio, como en el proyector.
  La amplitud es en porcentaje del ancho; el zoom justo para que no se vean los bordes sale solo.

Para que todo comparta el mismo grano y el mismo halo, ponlo en un clip de ajuste encima del
metraje y de los títulos. Sobre un título solo funciona mejor con el fondo sólido prendido.

## zoom

Un zoom in o zoom out sobre el clip. Es un solo nodo Transform de Fusion, así que pesa poco. El
zoom va del primer cuadro al último: sueltas el efecto en un clip o en un clip de ajuste y, para
que el zoom sea más lento o más rápido, alargas o acortas el clip.

- **Sentido.** Zoom in va de 100% a la escala que pidas; zoom out, de esa escala a 100%.
- **Escala (%).** Qué tanto se acerca. No baja de 100%, así que nunca se ven bordes.
- **Curva.** Lineal va a la misma velocidad de principio a fin. Seno, cuadrática, cúbica,
  cuártica, quíntica, exponencial y circular van más despacio en las puntas, de la más suave a la
  más marcada. Suavizar dice dónde: al empezar, al terminar o en los dos; con Lineal no hace nada.
  La escala avanza por proporción y no por porcentaje (de 100% a 141% tarda lo mismo que de 141%
  a 200%), por eso un zoom lineal se ve parejo y no parece frenar al final.
- **Ancla.** El punto que se queda quieto mientras todo crece o se encoge a su alrededor. Lo
  arrastras en el visor (con Fusion Overlay en el menú de controles de abajo a la izquierda del
  visor) o escribes X y Y en el Inspector, de 0 a 1: X de izquierda a derecha y Y de abajo hacia
  arriba, así que 0.5, 0.5 es el centro y 0, 1 la esquina de arriba a la izquierda. Con keyframes
  el ancla se mueve a lo largo del clip.
- **Motion blur.** Viene apagado. Prendido, el Transform desenfoca el movimiento del zoom; vale la
  pena en zooms rápidos. Calidad es cuántas muestras toma por cuadro: más se ve mejor y tarda más
  en renderizar.

## crash zoom

Un zoom out rápido con motion blur. Es el mismo nodo Transform del zoom, pero solo va hacia
afuera: se queda quieto en el zoom que pidas, luego sale disparado y termina en 100%. También dura
lo que dure el clip: para un crash de 8 cuadros, corta el clip o el clip de ajuste a 8 cuadros.

- **Zoom (%).** De dónde arranca. Viene en 145% y no baja de 100%.
- **Espera (cuadros).** Cuántos cuadros se queda quieto en ese zoom antes de salir. Viene en 1: el
  primer cuadro sale nítido, sin blur, y el zoom entra desde el segundo. En 0 se mueve desde el
  primer cuadro.
- **Curva.** Las mismas que en el zoom. Viene en circular, suavizada al terminar: sale disparado y
  frena al llegar a 100%.
- **Ancla.** Igual que en el zoom.
- **Motion blur.** Viene prendido, con calidad 7 y obturador de 190°. Si la reproducción se traba
  mientras editas, baja la calidad y súbela antes de renderizar.

## barras

Barras negras para que el cuadro quede en una relación de aspecto de cine. Están pensadas para un
clip de ajuste encima del tramo que quieras, así tapan por igual el metraje y los títulos. Para
ponerlas en todo el timeline, Resolve ya trae Timeline > Output Blanking.

- **Relación.** Las de película, de la más angosta a la más ancha: 1.33 (cine mudo y 4:3), 1.37
  (Academy), 1.43 (IMAX 70 mm), 1.66 (panorámica europea), 1.85 (panorámica, flat), 1.90 (IMAX
  digital), 2.00 (Univisium), 2.20 (70 mm, Todd-AO), 2.35 (CinemaScope hasta 1970), 2.39
  (anamórfico o scope, la de hoy), 2.55 (el primer CinemaScope) y 2.76 (Ultra Panavision 70). Viene
  en 2.39. Si la relación es más ancha que el cuadro, las barras van arriba y abajo; si es más
  angosta, a los lados. En un timeline 16:9, de 1.33 a 1.66 salen a los lados y de 1.85 en
  adelante, arriba y abajo.
- **Personalizada (:1).** Cualquier otra relación, por ejemplo 0.5625 para una ventana vertical
  9:16. Solo cuenta con Relación en Personalizada.
- **Opacidad.** En 1 las barras son negras; más abajo dejan ver el cuadro.
- **Animación.** Entrada y Salida son los cuadros que tardan las barras en entrar al principio del
  clip y en salir al final. En 0 están puestas del primer cuadro al último. Curva es la misma lista
  del zoom, siempre suavizada al empezar y al terminar; viene en cúbica.

Las barras salen del tamaño del timeline y miden píxeles enteros, las dos iguales (138 px en 1080p
con 2.39), así que el borde queda nítido.

## marco

Un marco negro alrededor del clip, de esquinas rectas. Suéltalo en el clip que quieras. Va por
dentro: tapa la orilla de la imagen, no la encoge.

- **Izquierda, Derecha, Arriba y Abajo.** El grosor de cada borde. Vienen en 40; en 0 ese borde no
  lleva marco.
- **Enlazar.** Une izquierda con derecha y arriba con abajo; vienen prendidos. Enlazados, mover uno
  mueve al otro. Al prenderlo, manda el de la izquierda o el de arriba. Si animas un par enlazado,
  pon los keyframes en ese mismo.
- **Opacidad.** En 1 el marco es negro; más abajo deja ver el clip.

Sigue solo la orilla visible del clip: crop, posición, zoom y rotación del Inspector, también con
keyframes. Resolve aplica todo eso antes que el efecto, así que el marco se dibuja donde termina la
imagen o, si el clip se sale del cuadro, en la orilla del cuadro. En un clip con transparencia, como
un logo en PNG, sigue la forma del logo.

El grosor va en píxeles de un timeline de 1080 y se escala con él, así que en 4K se ve igual.

## probar sin Resolve

`dev/preview` simula la parte de la API de Fusion que usan los Fuses. Revisa que los Fuses estén
armados desde `src/` y que todas las plantillas cuadren con su Fuse; luego corre una plantilla con
LuaJIT y dibuja algunos cuadros en PNG con las fuentes instaladas. Necesita `luajit`, Python con
Pillow y numpy, y `fc-match`.

```sh
dev/preview -t ejemplos/ejemplo.txt -s 45
dev/preview -p inicio -t ejemplos/inicio.txt -s 36
dev/preview -p cintillo -s 5 -v "Name=Nombre Apellido" -v Role=Dirección 60
dev/preview -p pelicula -t ejemplos/inicio.txt -s 36 160
dev/preview -p zoom -t ejemplos/inicio.txt -s 36 -e Escala=200 -e Punto=0,1
dev/preview -p "crash zoom" -t ejemplos/inicio.txt -s 36 -e Punto=0,1 60 120 400
dev/preview -p barras -b papel -s 10 -e Relacion=1 -e Entrada=24 0 12 24 120
dev/preview -p marco -b papel -s 10 -e EnlaceX=0 -e Grosor=80 120
```

`-p` elige la plantilla (por omisión, creditos) y `-v ID=VALOR` cambia una entrada, por ejemplo
`-v Rows=1`. Los efectos se prueban encima de los cuadros de otra plantilla sobre negro (`-b`, por
omisión inicio), con una aproximación en numpy: sirve para ver la intención, no para calibrarla, y
no hace motion blur. `-e ID=VALOR` cambia una entrada del efecto, por ejemplo `-e Sentido=1` o
`-e Punto=0.2,0.8`. Las barras y el marco son negros: pruébalos sobre papel (`-b papel`), que tiene fondo
sólido.
Si cambias el código, edita `src/` y corre `dev/build`, que arma los archivos de `Fuses/`.

El simulador no reemplaza a Resolve: confirma la maqueta y que las llamadas sigan los ejemplos
del Fuse SDK, no cómo se comporta Fusion de verdad.

## estado

Versión 0.2. Probada con el simulador; falta probarla a fondo en Resolve. Si algo no se ve bien,
abre un issue con tu versión de Resolve y una captura.

## in English

datitles is a family of DaVinci Resolve titles: a rolling end-credits crawl, centered opening
title cards with fades, two alternative credit looks, a lower third, a film-look effect with
per-channel halation, grain, vignette and gate weave, and a lightweight zoom in/zoom out effect
(a single Transform node) with easing curves and an anchor point, plus a zoom-out-only crash zoom
with motion blur on by default, and letterbox or pillarbox bars with classic film aspect ratios
for an adjustment clip, and a
plain black frame that follows the clip's crop, position and zoom. Credits are written as plain text (`Role | Name`, `# Title`,
`## Closing`, plain lines for departments). It ships as two Lua Fuses plus Edit page templates
in a `Datitles` folder; run `./install.sh` on macOS or Linux, or copy the files into your Fusion
folder on Windows. Works on the free version.

## licencia

[AGPL-3.0-only](LICENSE). Copyright (C) 2026 Von Diego.
