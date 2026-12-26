# *El objetivo del aura - La leyenda de Melvel* en castellano (MSX)
Traducción completa no oficial al castellano del juego *Hadou no Hyouteki: legend of the Melvel* (Soft Studio WING, 1989) para MSX2, que salió formato de 4 disquetes de 3,5 de doble densidad (720 KB). Dicho juego es un *Adventure Game*, tal como se definía en la época.

El repositorio **no incluye el juego**: solo el parche IPS que convierte el juego al idioma castellano, con instrucciones para aplicarlo. Se ha probado su funcionamiento en el emulador openMSX con un Sony HB-F1XD (MSX2 japonés).

En Japón salieron dos versiones de este juego para MSX2: una que requería tener Kanji-ROM para leer los textos, un chip de memoria integrado en algunos ordenadores MSX2 japoneses (no todos), y otra versión que no requería de Kanji-ROM, pero que tenía ciertas carencias respecto a la primera. En este caso se ha usado como base la versión con Kanji-ROM, pero **esta traducción no necesita Kanji-ROM, los textos se pueden leer en cualquier MSX2.**

## Portadas
| | |
|---|---|
| ![Pantalla de título](capturas/cf_raw20190930-0008.webp) | ![Portada de la edición recopilatoria en formato disquete](capturas/shiro_soshu.png) |
| Portada del juego en la edición en cinta de cassete | Portada de la edición recopilatoria en formato disquete |

## Capturas
| | |
|---|---|
| ![Pantalla de título](capturas/captura_1.png) | ![Primera aparición de Hyakki](capturas/captura_2.png) |
| Pantalla de título | Primera aparición de Hyakki |
| ![Espacio en rojo](capturas/captura_3.png) | ![Belgarder](capturas/captura_4.png) |
| Espacio en rojo | Belgarder |

## Qué necesitas

Como ya se ha indicado más arriba, se necesita la versión que requiere Kanji-ROM en formato DSK:

| Nombre habitual | Tamaño | CRC32 | MD5 | SHA-1 |
| --- | --- | --- | --- | --- |
| `Hadou no Hyouteki - Legend of The Melvel (1988)(Soft Studio WING) (Main Disk).dsk` | 737 280 bytes | `d5b0b144` | `bfdbe48ca4ffff18cf7a4bd82876a84e` | `df447391cc7bd3d1d5eac7b974a2b3884ed403ed` |
| `Hadou no Hyouteki - Legend of The Melvel (1988)(Soft Studio WING) (Graphic no.1).dsk` | 737 280 bytes | `acffd783` | `fb998bb8e125a3fac31b2dd1c0d02960` | `bf87b3936224d43d972306e6615d23c0785aa232` |

El parche es [`releases/SKD_Hyakki_ES_v1.0.ips`](releases/SKD_Hyakki_ES_v1.0.ips), también disponible en la página de la release v1.0.

## Cómo aplicar el parche

Elige una de estas formas:


**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| | Valor |
| --- | --- |
| Tamaño | 737 280 bytes |
| CRC32 | `7142002c` |
| MD5 | `617e8ff81543642f2f9f0a15177b8366` |
| SHA-1 | `152c013a8cbb4efaa21c25f4621356bb71568ee2` |

## Qué hay en el repositorio

- `releases/HnH_Legend_of_Melvel_ES_v1.0.zip`: archivo comprimido que contiene cuatro ficheros para los parches en los cuatro discos.
- `docs/`: solución, notas técnicas y otros datos.

**No se incluyen ni el disquete original ni el traducido.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F1XD (emulador openMSX), aplicando la solución que se encuentra en el fichero de [solución](docs/solucion.pdf).

## Créditos

* **Juego original:** 波動の標的 Legend of the Melvel (Hadou no hyouteki: Legend of the Melvel), Soft Studio Wing, 1988.
* **Traducción inicial y corrección de bugs:** Claude.
* **Traducción final, revisión y edición:** randamhajile.
* **Imágenes de carátula:** Escaneos obtenidos con fines informativos y de preservación cultural a través de [Generation MSX (generation-msx.nl)]([https://gamepres.org](https://generation-msx.nl/)).
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
