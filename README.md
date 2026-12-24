# mayro-content

Cola de publicaciones de Mayro Source para Facebook, Instagram y TikTok. Claude la lee cada día y programa en Metricool lo que toca.

Este repo es **público** para que Metricool pueda bajar los archivos. Aquí solo va contenido listo para publicar: nada de precios internos, datos de clientes ni borradores.

## Antes de subir algo aquí

1. **Por aprobar:** el contenido se guarda primero en el repositorio privado, donde el equipo lo revisa.
2. **Aprobado:** recién con el ok se copia a `cola/`. Lo que está en `cola/` se considera listo para publicar.

## Cómo agregar una publicación

Crea una carpeta en `cola/` con la fecha y hora de salida (hora de Lima):

```
cola/2026-12-26_1900/
  video.mp4        (o foto.jpg, o 1.jpg 2.jpg 3.jpg para carrusel)
  texto.md
```

`texto.md` sigue la plantilla de `plantilla/texto.md`:

- `fecha` y `hora` deben coincidir con el nombre de la carpeta.
- `aprobado_por` lleva el nombre de quien dio el ok. Si está vacío, no se publica.
- Cada red usa solo su sección: `## INSTAGRAM`, `## FACEBOOK` y `## TIKTOK`, cada una con su propio copy y sus hashtags.
- `redes` indica dónde sale. Si una red no va, se quita de la lista y se borra su sección.
- En una story el texto es opcional.

## Qué pasa después

1. La tarea diaria revisa `cola/` y programa en Metricool lo de las próximas 48 h que tenga `aprobado_por`.
2. Mueve la carpeta a `publicado/`.
3. Metricool publica a la hora indicada.

## Medidas

| Formato | Tamaño | Notas |
|---|---|---|
| Reel / TikTok | 1080x1920, MP4, hasta 90 s | Menos de 100 MB (límite de GitHub) |
| Post | 1080x1350 (4:5) | JPG o PNG |
| Carrusel | 1080x1350, hasta 10 | Nombrar 1.jpg, 2.jpg... |
| Story | 1080x1920, JPG, PNG o MP4 | Instagram y Facebook |

`brand/` tiene el logo y la paleta.
