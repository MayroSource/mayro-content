# mayro-content

Cola de publicaciones de Mayro Source para Facebook, Instagram y TikTok. Claude la lee cada día y programa en Metricool lo que toca.

Este repo es **público** para que Metricool pueda bajar los archivos. Aquí solo va contenido listo para publicar: nada de precios internos, datos de clientes ni borradores.

## Cómo agregar una publicación

Crea una carpeta en `cola/` con la fecha y hora de salida (hora de Lima):

```
cola/2026-12-18_1900/
  video.mp4        (o foto.jpg, o 1.jpg 2.jpg 3.jpg para carrusel)
  texto.md
```

`texto.md` sigue la plantilla de `plantilla/texto.md`.

## Qué pasa después

1. La tarea diaria revisa `cola/` y programa en Metricool lo de las próximas 48 h.
2. Mueve la carpeta a `publicado/`.
3. Metricool publica a la hora indicada.

## Medidas

| Formato | Tamaño | Notas |
|---|---|---|
| Reel / TikTok | 1080x1920, MP4, hasta 90 s | Menos de 100 MB (límite de GitHub) |
| Post | 1080x1350 (4:5) | JPG o PNG |
| Carrusel | 1080x1350, hasta 10 | Nombrar 1.jpg, 2.jpg... |

`brand/` tiene el logo y la paleta.
