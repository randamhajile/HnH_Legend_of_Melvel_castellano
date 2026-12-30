# Traducción al castellano de *Hadou no hyouteki - Legend of the Melvel (El objetivo del aura - La leyenda de Melvel)* (MSX2)

> [!NOTE]
> **Aviso de contenido**
> El juego original *Hadou no hyouteki - Legend of the Melvel* contiene escenas puntuales con desnudos. Esta traducción respeta el guion original y puede incluir referencias o diálogos relacionados con dichas escenas.

Traducción completa no oficial al castellano del juego *Hadou no Hyouteki: Legend of the Melvel* (Soft Studio WING, 1989) para MSX2, que salió en formato de 4 disquetes de 3,5 pulgadas de doble densidad (720 KB). Dicho juego es un *Chōhen Adventure Game* (aventura gráfica completa), tal como queda indicado en la portada del juego.

El repositorio **no incluye el juego**: solo los parches IPS que convierten el juego al idioma castellano, con instrucciones para aplicarlo. Se ha probado su funcionamiento en el emulador openMSX con un Sony HB-F1XD (MSX2 japonés).

En Japón salieron dos versiones de este juego para MSX2: una que requería tener Kanji-ROM (un chip de memoria integrado en algunos modelos MSX que permitía mostrar kanjis en pantalla) para leer los textos, y otra versión que no requería de Kanji-ROM, pero que tenía ciertas carencias respecto a la primera. En este caso se ha usado como base la versión con Kanji-ROM, pero **esta traducción no necesita Kanji-ROM, los textos se pueden leer en cualquier MSX2.**

## Portadas
| | |
|---|---|
| ![Portada](images/cover.jpg) | ![Portada](images/cover2.jpg) |
| Portada del juego en la versión con Kanji-ROM | Portada del juego en la versión sin Kanji-ROM | 

## Capturas
| | |
|---|---|
| ![Pantalla de título](images/titulo.png) | ![La torre negra](images/torre.png) |
| Pantalla de título | La torre negra |
| ![Matanza de la secta Mesías](images/secta.png) | ![Esqueleto viviente](images/esqueleto.png) |
| Matanza de la secta Mesías | Esqueleto viviente |

## Qué necesitas

Como ya se ha indicado más arriba, se necesita la versión que requiere Kanji-ROM en formato DSK:

| Nombre habitual | Tamaño | CRC32 | MD5 | SHA-1 |
| --- | --- | --- | --- | --- |
| `Hadou no Hyouteki - Legend of The Melvel (1988)(Soft Studio WING) (Main Disk).dsk` | 737 280 bytes | `d5b0b144` | `bfdbe48ca4ffff18cf7a4bd82876a84e` | `df447391cc7bd3d1d5eac7b974a2b3884ed403ed` |
| `Hadou no Hyouteki - Legend of The Melvel (1988)(Soft Studio WING) (Graphic no.1).dsk` | 737 280 bytes | `acffd783` | `fb998bb8e125a3fac31b2dd1c0d02960` | `bf87b3936224d43d972306e6615d23c0785aa232` |
| `Hadou no Hyouteki - Legend of The Melvel (1988)(Soft Studio WING) (Graphic no.2).dsk` | 737 280 bytes | `ed81923c` | `3242ee81f403841c152ae957bee8cdaf` | `13740e597a98975b203c60034d119e436af4d15c` |
| `Hadou no Hyouteki - Legend of The Melvel (1988)(Soft Studio WING) (Graphic no.3).dsk` | 737 280 bytes | `156afbec` | `d1847f6cbaa33549d9de7807e9fc1fb4` | `82eaf1f4cf548ea0b4e12d43801de0d5e011eecd` |

El parche es [`releases/HnH_Legend_of_Melvel_ES_v1.0.zip`](releases/HnH_Legend_of_Melvel_ES_v1.0.zip), también disponible en la página de la release v1.0.

## Cómo aplicar el parche

Elige una de estas formas:


**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK correspondiente en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| Nombre del disco | Tamaño | CRC32 | MD5 | SHA-1 |
| --- | --- | --- | --- | --- |
| `HnH_Legend_of_Melvel_ES_Main_Disk.dsk` | 737 280 bytes | `bb85f698` | `65fafdcbf98b798937fbb8bc91727366` | `8f70fce76efa99e8bf8569b9515f345f16bbfcc4` |
| `HnH_Legend_of_Melvel_ES_Graphic_Disk_1.dsk` | 737 280 bytes | `d5943195` | `a871d66d5912c521920c4070c8d814f4` | `23db80304f335d02a948b23e5610a5abb2616511` |
| `HnH_Legend_of_Melvel_ES_Graphic_Disk_2.dsk` | 737 280 bytes | `be3c770e` | `8087fa97c6f115d6691fa908bfbf4cba` | `53798a7fba12457f6be930175705d87ed1f190ad` |
| `HnH_Legend_of_Melvel_ES_Graphic_Disk_3.dsk` | 737 280 bytes | `bffde901` | `1341c3e2cef193047c186980880d2bbc` | `bef86778efdaa84d38e9a2f94c58857ed36000de` |

## Qué hay en el repositorio

- `releases/HnH_Legend_of_Melvel_ES_v1.0.zip`: archivo comprimido que contiene cuatro ficheros para los parches en los cuatro discos.
- `docs/`: solución, notas técnicas y otros datos.

**No se incluyen ni los disquetes originales en japonés ni los traducidos.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F1XD (emulador openMSX), aplicando la solución que se encuentra en el fichero de [solución](docs/solucion.pdf).

## Créditos

* **Juego original:** 波動の標的 Legend of the Melvel (Hadou no hyouteki: Legend of the Melvel), Soft Studio Wing, 1988.
* **Traducción inicial, ingeniería inversa y corrección de bugs:** Claude.
* **Traducción final, revisión y edición:** randamhajile.
* **Imágenes de carátula:** Escaneos obtenidos con fines informativos y de preservación cultural a través de [Game Preservation Society (gamepres.org)](https://gamepres.org) y [Generation MSX (generation-msx.nl)]([https://gamepres.org](https://generation-msx.nl/)).
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
