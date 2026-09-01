# blog-assets

Almacén de las imágenes de portada de la red de blogs de
**[Mindset & Code](https://mindset-code.com/es)**, servidas por CDN desde GitHub.

Un blog alojado en Blogger no puede guardar sus propias imágenes con una ruta
estable ni servirlas con caché de larga duración. Este repositorio hace de almacén:
las imágenes se versionan aquí y jsDelivr las publica desde GitHub, con caché
permanente y sin coste. El artículo solo lleva la URL.

El manual de uso —cómo se construye una URL, cómo se nombra un fichero— está en el
[README](https://github.com/mindset-code/blog-assets#readme). Esta wiki cuenta el
**porqué** de cada decisión: [[Decisiones de diseño|Decisiones-de-diseno]].

---

## Qué hay dentro, medido

| | |
|---|---|
| **Imágenes** | 124 |
| **Carpetas** | 11, una por blog |
| **Peso total** | 7,7 MB |
| **Formato** | JPEG, 1200 × 624 px en su mayoría; el resto 1200 × 630 |
| **Licencia** | MIT (fichero `LICENSE`) |

### Reparto por blog

| Carpeta | Imágenes |
|---|---|
| `autoflow-ia` | 17 |
| `derechos-laborales` | 15 |
| `economia-delacalle` | 13 |
| `licitar-chile` | 13 |
| `autoflow-es` | 12 |
| `ciberseguridad` | 12 |
| `marketing` | 12 |
| `finanza-personales` | 9 |
| `ecopyme` | 7 |
| `legaltech` | 7 |
| `saledetus-deuda` | 7 |

---

## Cómo se sirve una imagen

```
https://cdn.jsdelivr.net/gh/mindset-code/blog-assets@main/<carpeta>/<fichero>
```

La forma con `@main` es la buena: fija la rama y jsDelivr la sirve con caché e
imagen redimensionable. La misma ruta funciona sin `@main` y también desde
`raw.githubusercontent.com`, pero `raw` no está pensado para tráfico de producción.

Los acentos y la eñe se codifican en la URL (`ó` → `%C3%B3`); casi todos los
clientes lo hacen solos.

---

## Cómo se nombra un fichero

```
<carpeta-del-blog>/<titular-en-minúsculas-y-guiones>-<seis-dígitos>.jpg
```

El titular se recorta a **50 caracteres** —de ahí que muchos nombres queden
cortados a media palabra, que es lo esperado— y los seis dígitos finales evitan que
dos artículos de titular parecido pisen el mismo fichero.

---

## De dónde salen

Se generan con **FLUX** a partir del titular del artículo. No proceden de bancos de
imágenes de terceros, así que no arrastran licencias ajenas.
