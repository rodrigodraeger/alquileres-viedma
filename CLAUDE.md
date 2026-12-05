# Alquileres Viedma

Mapa de alquileres de monoambientes, 1 y 2 dormitorios en Viedma (y Carmen de Patagones cuando aparece), armado con lo que publican las inmobiliarias en Instagram, en sus webs y en los portales. La página es `alquileres.html`; se arma con `node datos/armar.js`. Es el mismo sistema que `../alquileres-santa-rosa`, con la misma identidad visual.

## Relevamiento

Cada vez que se actualiza el mapa se revisan todas las fuentes de cada inmobiliaria de `datos/inmobiliarias.json`:

1. Posteos, historias y destacadas de Instagram, nuevos y ya cargados (pie editado con "ALQUILADO", "RESERVADO", comentarios donde contestan "ya se alquiló").
2. Web propia, si tiene. Para cada aviso disponible: si figura en el listado de alquileres, `"web":"figura"`; si no figura y la web tiene otros alquileres publicados y `cruce` es `sí`, `"web":"no_figura"` (armar.js lo pasa a `retirado` y sale del mapa). Si la web no tiene alquileres o está caída, no se pone `web`.
3. Portales (Zonaprop, MercadoLibre, Argenprop y los que aparezcan): `fuente` con el nombre del portal, `id` con prefijo (`zp-`, `ml-`, `ap-`) y `url` al aviso.

4. Clasificados de diarios y Facebook Marketplace: entran solo si se publicaron hasta 10 días antes del relevamiento, y quedan en el mapa 10 días más desde la última vez que se los vio. Llevan `"clasificado":true`, `anunciante` (no necesitan ficha en inmobiliarias.json), `fecha` y `ultima_vez`. Si en el relevamiento siguiente siguen publicados, se actualiza `ultima_vez`. Pasado el plazo, la página los esconde sola y armar.js los pasa a `vencido` en alquilados.csv. Marketplace solo se puede listar por ciudad con una sesión de Facebook iniciada.

En el mapa entran avisos publicados desde el 1 de septiembre de 2026. Los posteos fijados más viejos o sin fecha de publicación no se cargan (o van con `"excluir":true`), aunque sirvan de prueba de que la inmobiliaria alquila.

Solo entra una inmobiliaria a `inmobiliarias.json` si tiene al menos un alquiler de vivienda probado con una URL (`prueba`). Si un aviso aparece en varias fuentes, va una sola fila; si dos inmobiliarias publican la misma unidad, la segunda va en `DUPLICADOS` de armar.js.

Sin web propia, un aviso con más de dos meses desde la publicación o desde `visto` lleva la etiqueta "Sospecha de alquilado" pero sigue en el mapa.

## Datos

- `datos/avisos-AAAA-MM-DD.jsonl`: un aviso por línea. Campos: `cuenta` (clave en inmobiliarias.json), `fuente` (`Instagram`, `Web`, `Zonaprop`, `MercadoLibre`, ...), `sc` (código del posteo, solo Instagram) o `id`, `url` (obligatoria fuera de Instagram), `fecha` (de publicación; null si no se ve), `tipo` (`depto`, `casa`, `duplex`), `dorm` (0 = monoambiente, 1, 2), `precio` (pesos, entero), `precio_nota`, `direccion`, `localidad` (`Viedma` o `Carmen de Patagones`), `estado` (`disponible`, `reservado`, `alquilado`), `detalle`, `contacto`; opcionales `origen`, `web`, `visto`, `excluir`.
- `datos/inmobiliarias.json`: ficha de cada inmobiliaria (`nombre`, `instagram`, `web`, `listado_alquiler`, `facebook`, `telefono`, `direccion_local`, `cruce`, `prueba`, `nota`).
- `datos/alquilados.csv`: registro de lo que salió del mapa. Lo mantiene armar.js; no se edita a mano.
- Fotos en `fotos/alq_<cuenta>_<id>.jpg`.
- Direcciones nuevas: cargar la consulta en `geo-consultas.json` (`a` dirección, `x` esquina, `p` barrio; para Patagones incluir "Carmen de Patagones" en el texto) y correr `node datos/geocodificar.js` antes de armar. Correcciones a mano en `geo-correcciones.json`.
- Al cambiar de fecha de relevamiento, actualizar `FECHA` y `AVISOS` en armar.js.
- No inventar datos: lo que no se lee en la fuente va como `null` o `[FALTA DATO]`.
