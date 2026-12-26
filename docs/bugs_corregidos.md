# Fallos corregidos

Traducción al castellano de **Hadou no Hyouteki – Legend of the Melvel** (MSX2, Soft Studio WING, 1988), versión con Kanji ROM, en 4 discos: *Main Disk* y *Graphic Disk No. 1, 2 y 3*.

Además de traducir los textos, la traducción corrige varios fallos del juego original y mejora la legibilidad en algunos puntos.

## Fallos del juego original

| # | Capítulo | Programa | Fallo | Corrección |
|---|----------|----------|-------|------------|
| 1 | 3 | `NO3-5` | El juego se cuelga al usar el lanzallamas contra los hombres tigre. | La línea 6090 tenía dos erratas: un `;` en lugar de `:` y la orden `IPL PLAY0,0` escrita sin espacio, que el motor no reconoce. Las dos daban un error de sintaxis, y como el programa trata los errores repitiendo la orden que falla (`ON ERROR ... RESUME`), se quedaba en bucle. Corregidas las dos. |
| 2 | 10 | `NO6-4` | El jugador puede quedarse bloqueado para siempre si llega al piso de Kusanagi después del polvorín y de la torre y examina antes de hablar con todos. Es el mismo fallo de la versión de PC-8801. | Corregida la condición de la línea 824. |
| 3 | 10 | `NO6-3` | El menú de teletransporte muestra 4 destinos, pero si se pulsa 5 el juego lleva a Shinjuku antes de tiempo. | Quitado el quinto destino oculto (línea 1071). |
| 4 | 3 y 4 | `NO3-4`, `NO3-5`, `NO3-6`, `NO4-1` | Al disparar el M16 aparece una raya en la última línea de la pantalla. | La animación prepara sus fotogramas fuera de la pantalla, y luego el juego sombreaba el recuadro de la imagen anterior con esas coordenadas, así que el borde del sombreado asomaba por abajo. Se desactiva el sombreado antes de cargar la imagen del M16. |
| 5 | 3 a 9 | `NO3-4`, `NO3-5`, `NO3-6`, `NO4-1`, `NO5-1`, `NO6-1` | Aparecen bloques de colores sobre los gráficos (visto en el final malo de Sayahime). | Eran sprites con basura. Se desactivan los sprites (`VDP(9)=VDP(9) OR 2`) en todos estos programas, de forma preventiva en los demás. |
| 6 | 3, 4 y 10 | `NO3-1`, `NO4-2`, `NO6-1` | Al cambiar de disco, la música se queda colgada unos segundos mientras el disco arranca. | La música se para antes del aviso «Inserta ahora el disco…». |
| 7 | 9 | `NO6-1` | En el menú de objetos sale «1Pistola», sin punto. | La opción no tenía el punto que llevan las demás. Ahora sale «1.Pistola». |
| 8 | 11 | `NO7-1` | En un final malo del templo, el texto «El poder que desataron los dos…» sale dos veces seguidas. | Eliminada la repetición (línea 1161). |
| 9 | 10 | `NO6-2` | Un menú especial dejaba el juego atascado. | Sustituido por un menú normal (línea 1093). |

## Mejoras de legibilidad

Se ha añadido una pausa («PULSA ESPACIO») en varios textos que pasaban demasiado rápido para leerlos:

- Tras «¡Se oyó un rugido…» (capítulo 2).
- Tras «…se marcharon del terreno ganado al mar» (capítulo 7).
- Tras «Vuelvo a la redacción a revelar las fotos…».
- Tras «Sayahime se aferraba al kimono de Kamo…» (final).
- En otros puntos de los capítulos 2, 3, 5 y 12 (`NO2-2`, `NO3-6`, `NO5-2`, `NO7-4`).

## Cambios técnicos de la traducción

Para que el texto en castellano cupiera en la memoria del MSX, algunos programas se han partido en dos. La parte que se usa una sola vez (un final malo, la presentación de un capítulo) pasa a un programa nuevo que se carga desde el disco cuando hace falta:

| Programa original | Programa nuevo | Qué contiene |
|-------------------|----------------|--------------|
| `NO3-1` | `NO3-1B` | Encuentro con el estafador en la plaza |
| `NO4-1` | `NO4-1B` | Rótulo y presentación del capítulo 4 |
| `NO5-2` | `NO5-2B` | Parte del capítulo 5 |
| `NO6-1` | `NO6-1B` | Final del capítulo 9 y paso al 10 |
| `NO6-4` | `NO6-4B` | Polvorín |
| `NO7-1` | `NO7-1B` | Finales malos del templo y salida hacia el patio |
| `NO7-2` | `NO7-2B` | Finales malos del patio |

En el juego solo se nota una carga de disco breve antes de esas escenas.
