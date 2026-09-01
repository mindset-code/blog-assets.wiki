# Decisiones de diseño

Un repositorio de imágenes parece que no tiene decisiones. Tiene cinco, y cada una
se tomó contra una alternativa que parecía más cómoda.

---

## 1. Un repositorio de GitHub como almacén, no el propio Blogger

Blogger sube imágenes, pero les da una ruta que no controlas, que cambia si
reeditas el artículo y que no sirve con caché de larga duración. Además, una imagen
subida al editor solo existe dentro de ese artículo: no se puede reutilizar ni
inventariar.

Aquí la imagen es un fichero versionado con una ruta estable. Si mañana el blog se
migra a otro sitio, las URLs siguen sirviendo.

**El coste.** Hay un paso más antes de publicar: subir la imagen y copiar la URL.

---

## 2. jsDelivr con `@main`, no `raw.githubusercontent.com`

Las dos rutas devuelven el mismo fichero, y `raw` es más corta.

**Por qué jsDelivr.** `raw` no está pensado para tráfico de producción: no promete
caché, no tiene red de distribución y GitHub puede limitarlo. jsDelivr es un CDN
con caché permanente y capaz de redimensionar la imagen al vuelo.

**Por qué `@main` y no la URL sin referencia.** Sin referencia, jsDelivr resuelve a
la última versión y puede reservarse cuándo refrescarla. Con `@main` la rama queda
fijada de forma explícita, que es lo que se quiere en un artículo publicado.

---

## 3. El nombre del fichero lleva el titular dentro

Sería más limpio nombrarlas `001.jpg`, `002.jpg`. Y sería peor.

**Por qué.** Porque una imagen suelta —en una descarga, en una carpeta, en un
listado del CDN— se puede devolver a su artículo sin consultar nada. El nombre no
es decorativo: es el único metadato que sobrevive a salir del repositorio.

Los seis dígitos finales no son un contador: evitan que dos artículos de titular
parecido, una vez recortados a 50 caracteres, colisionen en el mismo fichero.

**El coste.** Nombres largos, con acentos que hay que codificar en la URL, y
cortados a media palabra. Los tres son aceptables; la colisión silenciosa de dos
portadas no lo es.

---

## 4. 1200 × 624, la medida de la tarjeta social

No es un tamaño elegido por estética. Es la medida de las tarjetas de enlace de
redes sociales y buscadores, así que **la misma imagen sirve de portada del
artículo y de miniatura al compartirlo**, sin recortes ni una segunda versión que
mantener.

Mantener dos tamaños significa que tarde o temprano uno de los dos se queda viejo.

---

## 5. Generadas con FLUX, no de un banco de imágenes

**Por qué.** Un banco de imágenes arrastra la licencia de un tercero a cada
artículo, y esa licencia hay que poder demostrarla años después. Generarlas evita
esa cadena: la imagen no tiene un dueño anterior.

Además, generar a partir del titular da una portada que corresponde al artículo
concreto, y no la foto de archivo que ya han usado otros veinte blogs.

---

## Sobre la licencia

El repositorio lleva un fichero `LICENSE` con la **licencia MIT**, igual que el
resto de repositorios de la casa. Para cualquier duda sobre el uso de las imágenes,
[contacto@mindset-code.com](mailto:contacto@mindset-code.com).
