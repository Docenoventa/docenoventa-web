# Cómo publicar un artículo en el blog de Doce Noventa

## Opción rápida: pídeselo a Claude
Dile a Claude el tema (o pásale tus notas) y él escribe el artículo, lo publica y te avisa cuando ya está en línea.

## Opción manual: desde GitHub
1. Entra a la carpeta `_posts` del repositorio.
2. Da clic en **Add file › Create new file**.
3. Ponle de nombre `AAAA-MM-DD-titulo-corto.md`. Ejemplo: `2026-12-02-como-preparar-a-un-vocero.md`
4. Pega esta plantilla y llénala:

```
---
title: "El título de tu artículo"
description: "Un resumen de una o dos líneas. Es lo que aparece en Google."
date: 2026-12-02 10:00:00 -0600
category: Consejos
image: /assets/img/blog/nombre-de-la-foto.jpg
---

Aquí va el texto del artículo.

## Un subtítulo

Más texto. **Negritas** con dos asteriscos.

- Una viñeta
- Otra viñeta

[Un enlace](/#contacto)
```

5. Da clic en **Commit changes**. En uno o dos minutos aparece en www.docenoventa.com/blog/

## Reglas
- `category` debe ser exactamente una de estas: **Tendencias**, **Consejos** o **Casos de éxito**.
- `image` es opcional. Si la usas, sube la foto antes a la carpeta `assets/img/blog/`.
- Si pones una fecha futura, el artículo no aparece hasta que llega ese día y vuelves a publicar algo.
