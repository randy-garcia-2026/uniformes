# Progreso: Diseño y Confecciones Emmanuel

Última actualización: 26-nov-2026 (foto de bordado y frase de portada).

## Etapas terminadas
Los archivos no numeran los mensajes de la ruta ni las rondas, así que se listan por etapa (cada una tiene su punto de restauración en Git).

1. **Reglas y brief:** `CLAUDE.md`, `BRIEF.md` con la dirección "Hilo y marfil" (paleta marfil, café, verde y teja; Fraunces e Inter), estructura y textos aprobados, y la ficha del negocio con datos [EJEMPLO].
2. **Primera versión del sitio:** `index.html`, `css/estilos.css`, `js/main.js` e `img/logo.svg` provisional. Portada, Servicios, Prendas para cada rubro, Cómo cotizar, Nuestro oficio, Cotizar y pie. Menú: Servicios · Prendas · Cotizar. Barra de contacto fija. Datos que se repiten en el bloque CONFIG de `js/main.js`.
3. **Ajustes del dueño:** portada con titular más pequeño y capa marfil suave; quitado el origen personal del dueño; sección renombrada a "Nuestro oficio"; Cómo cotizar rediseñado (pasos unidos por una puntada y recuadro de condiciones); Prendas en cuadrícula compacta con filtro por rubro y ventana de detalle.
4. **Revisión visual en Chrome (escritorio y celular simulado):** sin desbordes, sin errores de consola del sitio, sin sombras ni degradados.
5. **Correcciones de la revisión visual:** formulario reducido a 3 campos; filtros de rubro en una fila deslizable en celular; nombres de prendas más legibles; ventana de detalle sin imagen vacía; Servicios con borde cosido y numeración 01 a 05; Nuestro oficio más compacto; imagen de portada renombrada a `img/portada.jpg`; sello de bordado redibujado (rombo con aguja e hilo).
6. **Control de calidad (auditoría):** colores sueltos pasados a variables CSS; cantidad del formulario solo con números enteros; borde rojo de errores (estaba tapado por otra regla); orden correcto en "Antes de pedir"; testimonios inventados quitados del brief. Ortografía revisada a mano (el corrector del equipo no trae español): sin errores.

## Cambio de diseño del 19-nov-2026
7. **Estilo "verde bosque":** el dueño aprobó reemplazar `DESIGN.md` por la guía de Tomorro y aplicarla al sitio (barra, portada, "Nuestro oficio" y pie en verde bosque; bandas blancas y crema verdoso; botones en cápsula; neón solo en el botón principal y una frase; letra Lilita One + Inter). Se actualizaron las reglas que chocaban: regla 2 de `CLAUDE.md` y las secciones de colores, letra y prohibiciones de `BRIEF.md`. Pendiente: revisar el nuevo diseño en celular y escritorio con Chrome.
8. **Revisión visual del estilo verde bosque (19-nov-2026):** hecha en Chrome (escritorio y marco de 390×844 px). Arreglado en el pie: logo en blanco y días del horario en salvia (no se leían). Mapa de Cotizar: ahora apunta a Villa Nueva (antes salía la Zona 5 de la capital). Sin desbordes ni errores de consola. Falta probar en un celular real.

## Desplegables en celular (19-nov-2026)
En celular, las secciones **Servicios**, **Cómo cotizar** y **Nuestro oficio** arrancan cerradas y se abren con una flecha (▾). En computadora se ven abiertas, sin flecha. Funciona con un desplegable estándar (`<details class="desplegable">`) y una función en `js/main.js`. Falta ver cómo se ve en un celular real. Si la flecha sola no se entiende, se puede agregar un texto junto a ella.

## Portada en celular (19-nov-2026)
En celular, el recuadro del titular ya no tiene fondo ni borde: el texto va directo sobre el verde bosque, debajo de la imagen completa. En computadora, la portada va en dos columnas: texto a la izquierda sobre el verde e imagen completa a la derecha, sin recuadro encima. Aprobado por el dueño.

## Pie más corto (19-nov-2026)
El pie ya no repite todo el contacto: queda el logo con su frase, WhatsApp y teléfono en una sola línea, y el horario. La zona y el mapa están solo en la sección Cotizar. Pendiente: verlo en pantalla en celular y escritorio.

## Revisión completa en Chrome (19-nov-2026)
Se revisó todo de nuevo en computadora y en celular simulado (menú, desplegables, ventana de prenda, formulario). Único fallo: el borde rojo de los campos con error no se veía, porque una regla del estilo verde bosque lo pintaba gris. Arreglado en `css/estilos.css` y probado. Falta verlo en un celular real.

## Decisión del dueño (19-nov-2026)
Le gusta cómo quedó la interfaz verde bosque y se mantiene tal cual. No se cambia el diseño sin que él lo pida. `DESIGN.md` (guía de Tomorro) queda en la carpeta como referencia del estilo; `BRIEF.md` manda si algo choca.

## Decisiones del 18-nov-2026
Están detalladas en `BRIEF.md`, sección "Decisiones de diseño del 18-nov-2026". En resumen: formulario de 3 campos, Servicios con borde cosido y números, Nuestro oficio compacto, sello de bordado propio (rombo con aguja), `portada.jpg`, variables de color nuevas y testimonios fuera.

## Pendiente o a medias
- **Por decidir (el dueño dijo "por el momento no hagamos nada"):**
  1. Sacar `DESIGN.md` e `image.png` de la carpeta del sitio antes de publicar (son referencia de otra empresa y una captura de VS Code).
  2. Ocultar los íconos de Facebook e Instagram hasta tener las cuentas, o dejarlos apagados.
  3. Cuadrícula de prendas: 3 miniaturas por fila en celular, ¿se deja o pasa a 2 columnas?
  4. Barra lateral fija de contacto además de la barra superior.
- **Datos reales (al final, como pidió el dueño):** teléfono y WhatsApp, tallas y colores, logo real, enlaces de Facebook e Instagram (CONFIG en `js/main.js`).
- **Antes de publicar:** cambiar todos los datos [EJEMPLO], incluido el bloque de datos estructurados del `<head>` de `index.html` (se edita a mano), y revisar el sitio en un celular real.
- **Limpieza menor:** quitar del brief la sección "Raíz del dueño" y borrar `img/articulos-promocionales.svg` (no se usa), si el dueño lo aprueba.

## Siguiente paso
Mientras el dueño no responda, las 4 decisiones se quedan como están (nada cambia). Cuando responda, las 4 decisiones de "Por decidir" (basta con "sí" o "no" a cada una). Con eso se aplican los cambios, se vuelve a probar en Chrome y se guarda un punto de restauración. Después queda probar la página en un celular real y, al final, cambiar los datos [EJEMPLO] por los reales.

## Prendas con textura de tela (21-nov-2026)
Se rediseñaron 3 ilustraciones con tejido, costuras con puntadas y pliegues en tonos planos (sin sombras ni degradados): `camisa-formal-hombre.svg`, `pantalon.svg` y `uniforme-escolar.svg`. El dueño las aprobó y pidió dejarlas así. Las otras 11 prendas quedan como estaban; se pueden rediseñar con el mismo estilo si el dueño lo pide.

## Filtro "Otros", filtros en filas y fotos realistas (24-nov-2026)
- **Filtro "Otros":** nuevo botón al final de los filtros. Oculta la cuadrícula y muestra un recuadro "¿Necesitas otro tipo de uniforme?" con botón a WhatsApp (mensaje propio). No agrega prendas ni secciones.
- **Filtros en celular:** ya no se deslizan; se acomodan en varias filas, más compactos y estirados para llenar el ancho (reemplaza la fila deslizable del 18-nov).
- **Fotos realistas:** las 14 prendas de la cuadrícula y las 4 de Servicios (restaurante, camisa universitaria, polo y pantalón) usan fotos `.jpg` cuadradas de 600 px con fondo blanco, recortadas de las imágenes que entregó el dueño. Los dibujos `.svg` viejos siguen en `img/` por si se quiere volver atrás. Aprobado por el dueño.
- **Pendiente:** confirmar que las fotos son del dueño o con permiso de uso; revisar en un celular real.

## Pendientes guardados (24-nov-2026)
Resumen de todo lo que falta, para retomarlo en la próxima sesión.

**Guardado (24-nov-2026):**
- Servicios en computadora: ahora van en 2 columnas con la imagen siempre a la izquierda (el quinto ocupa el ancho completo), en lugar de filas desplazadas que alternan de lado. Guardado con punto de restauración en Git a pedido del dueño.

**Decisiones del dueño (sigue "por el momento no hagamos nada"):**
1. Sacar `DESIGN.md` e `image.png` de la carpeta antes de publicar.
2. Ocultar los íconos de Facebook e Instagram hasta tener las cuentas.
3. Prendas en celular: ¿3 miniaturas por fila o 2 columnas?
4. Barra lateral fija de contacto además de la superior.

**Antes de publicar:**
- Confirmar que las fotos de las prendas son del dueño o tienen permiso de uso.
- Cambiar todos los datos [EJEMPLO]: teléfono, WhatsApp, tallas, colores, logo real, Facebook e Instagram (bloque CONFIG de `js/main.js`) y los datos estructurados del `<head>` de `index.html`.
- Probar el sitio en un celular real (desplegables, filtros, formulario, pie).

**Limpieza menor (si el dueño aprueba):**
- Quitar del brief la sección "Raíz del dueño".
- Borrar `img/articulos-promocionales.svg` (no se usa) y, si ya no se necesitan, los `.svg` viejos de prendas.
- Las otras 11 prendas en dibujo (sin foto) se pueden rediseñar solo si el dueño lo pide.

## Línea de bordado más elaborada (24-nov-2026)
La línea que separa secciones (`.tejido` en `css/estilos.css`) pasó de rombos simples a un rombo doble con cruces pequeñas y puntadas, solo en tonos de verde (hoja, profundo y claro), sin degradados ni sombras. Ahora llega de lado a lado de la página (ya no tiene márgenes). Se probó y descartó una versión de colores (arcoíris); el dueño prefirió quedarse en verde. Aprobado por el dueño.

## Bordado en todos los cambios de sección (24-nov-2026)
La línea de bordado `.tejido` ahora separa todas las secciones (6 en total): portada → Lo que hacemos → Prendas → Cómo cotizar → Nuestro oficio → Cotizar → pie. Se agregaron 4 en `index.html`. Aprobado por el dueño tras verlo en su navegador.
- **Hecho:** se redujo el espacio en blanco entre secciones en escritorio (relleno de 112 px a 64 px, espacio bajo el título de 64 px a 40 px y "Nuestro oficio" de 72 px a 56 px). Solo escritorio; el celular no cambió. Aprobado por el dueño.

## Nuestro oficio unido a Lo que hacemos (24-nov-2026)
Se quitó la sección "Nuestro oficio" (con su ilustración y su banda verde bosque). Su frase ("En Diseño y Confecciones Emmanuel creemos en el trabajo bien hecho…", marcada [EJEMPLO]) ahora es la introducción de "Lo que hacemos". La página queda con 5 secciones: portada, Lo que hacemos, Prendas, Cómo cotizar y Cotiza tu uniforme, con una línea de bordado entre cada una. Se borraron los estilos que solo usaba esa sección.
- **Decisión del dueño:** los 5 servicios se quedan como están, sin servicio 6 ni recuadro de relleno. Si algún día ofrece otro servicio real, se agrega.
- **Pendiente:** actualizar `BRIEF.md` (todavía describe "Nuestro oficio", "Cómo cotizar" como sección aparte y el mapa) y revisar en celular cómo se ve el desplegable de "Lo que hacemos" con la frase nueva.

## Cotiza tu uniforme: una sola sección (24-nov-2026)
Todo aprobado por el dueño.
- **Unión:** "Cómo cotizar" y "Cotiza tu uniforme" son ahora una sola sección. La página queda con 4 secciones: portada, Lo que hacemos, Prendas y Cotiza tu uniforme, con una línea de bordado entre cada una y antes del pie.
- **Distribución (escritorio):** pasos a la izquierda y formulario a la derecha (el formulario acompaña al bajar, `position: sticky`). Se quitó el mapa de Google Maps (el taller va hasta el cliente), la dirección visible, la caja "Antes de pedir" y la caja "Contáctanos" (WhatsApp, teléfono y horario están en el pie y en la barra lateral).
- **5 pasos:** Escríbenos o llámanos; Envía tu logo y las cantidades (pedido mínimo); Recibe tu cotización; Tomamos las medidas en tu empresa; Recibe tus uniformes (entrega de 10 a 15 días hábiles [EJEMPLO]). Los pasos 4 y 5 salen de lo que contó el dueño: el taller toma las medidas y entrega en la empresa del cliente.
- **Pedido mínimo:** el valor vive en `pedidoMinimo` de `js/main.js` (12 [EJEMPLO]) y alimenta la portada, el paso 2 y el formulario. El campo "¿Cuántas piezas por modelo?" arranca en 12; si se escribe menos, el campo se pone rojo al instante con aviso y no deja enviar (probado con 1, 11, 12, 25, letras y vacío). El mensaje de WhatsApp dice "piezas por modelo".
- **Espacio en escritorio:** relleno de secciones de 112 a 64 px, ya anotado arriba.
- **Error corregido:** una limpieza de estilos borró sin querer la regla del texto "¿No ves tu prenda o tu rubro?" (se veía en verde neón); ya se restauró como estaba.
- **Pendiente:** probar todo en un celular real; actualizar `BRIEF.md` (ver arriba).

## Cotiza tu uniforme más corto y con flecha en celular (24-nov-2026)
Aprobado por el dueño.
- **Textos más cortos:** se quitó "Cinco pasos para tener tus uniformes". Cada paso tiene título y una línea; los pasos 2 y 5 solo muestran su dato ("Mínimo 12 piezas por modelo [EJEMPLO]" y "Entrega en 10 a 15 días hábiles [EJEMPLO]"). El paso 4 ahora es "Llegamos a tu empresa / Tomamos las medidas ahí."
- **Flecha en celular:** los 5 pasos van en un desplegable (arrancan cerrados en celular, siempre abiertos en escritorio). El formulario queda fuera del desplegable, siempre visible, porque es lo principal de la sección.
- **Formulario:** se quitó la frase de los asteriscos y los asteriscos (los 3 campos son obligatorios).
- **Celular:** el espacio arriba y abajo de cada sección bajó de 72 a 40 px y bajo el título de 40 a 24 px. Escritorio no cambió.
- **Decisión:** el texto se queda alineado a la izquierda (no justificado).
- **Pendiente (opcional):** ponerle texto al botón de los pasos en celular ("Ver los 5 pasos" / "Ocultar los pasos"); hoy solo tiene la flecha. Probar todo en un celular real y actualizar `BRIEF.md`.

## Portada con la imagen de fondo (24-nov-2026)
Aprobado por el dueño en escritorio; el celular se revisa a continuación.
- **Se probó y descartó:** poner la ilustración en tono verde con marco de puntadas y etiqueta "Hecho en Guatemala" (se veía mal y la imagen perdía sus colores). Se devolvió todo a como estaba.
- **Escritorio:** la ilustración es ahora el fondo de toda la portada, con una capa verde bosque lisa y pareja encima (85 %; el valor está en la regla `.portada::before` de `css/estilos.css`). El texto va centrado, el título en dos líneas parejas (`text-wrap: balance`), los datos pequeños en una línea separados por un punto (en pantallas angostas pasan a dos líneas) y la portada baja de unos 600 px a unos 380 px.
- **Celular:** la imagen va de borde a borde arriba y el texto debajo, sobre el verde; por revisar.
- **Pendiente:** confirmar que la ilustración se puede usar y que es de Villa Nueva (parece generada con inteligencia artificial); revisar la portada en celular.

## Portada, Lo que hacemos y prendas ampliadas (24-nov-2026)
Todo aprobado por el dueño en escritorio.
- **Portada:** la frase de apoyo ya no repite "Villa Nueva" (queda solo en el pie); ahora dice "Vamos hasta donde estás: tomamos las medidas y te entregamos los uniformes. Trabajamos con empresas y con particulares." Se quitó el "Pedido mínimo" de la portada (ya está en el paso 2 y en el formulario); queda "12 años cosiendo y bordando [EJEMPLO]". "Villa Nueva" sigue en el título de la pestaña, la descripción para buscadores y los datos estructurados; el dueño puede decidir si lo quiere quitar.
- **Lo que hacemos (escritorio):** título y párrafo centrados; el párrafo con hasta 900 px de ancho. Se probó el título a la izquierda y el párrafo a la derecha y se descartó (el título se partía en dos líneas).
- **Prendas:** en la ventana de detalle, la imagen de la prenda se toca para verla en grande (ventana `#ampliada`, con lupa, botón Cerrar, Esc y clic fuera). Las imágenes miden 600 × 600 px.
- **Pendiente:** revisar el celular (portada, Lo que hacemos, ampliación); texto del botón de los pasos en celular ("Ver los 5 pasos").

## Portada en celular igual que en escritorio (24-nov-2026)
Aprobado por el dueño.
- La portada en celular ahora usa la ilustración como fondo de toda la portada, con la misma capa verde bosque lisa (85 %) y el texto centrado encima (título, frase de apoyo, botón, teléfono y "12 años cosiendo y bordando"). Antes la imagen iba aparte, arriba. Los estilos están al final de `css/estilos.css`.

**Pendientes para la próxima sesión:**
1. Revisar en celular: "Lo que hacemos", "Prendas" (incluida la imagen ampliada) y "Cotiza tu uniforme" (el espacio entre secciones).
2. Decidir si el botón de los pasos en celular lleva texto ("Ver los 5 pasos" / "Ocultar los pasos").
3. Confirmar que la ilustración de la portada se puede usar y que es de Villa Nueva (parece generada con inteligencia artificial). Decidir si "Villa Nueva" se queda en el título de la pestaña, la descripción para buscadores y los datos estructurados.
4. Actualizar `BRIEF.md` (todavía describe "Nuestro oficio", "Cómo cotizar" como sección aparte y el mapa) y las decisiones abiertas de arriba (sacar `DESIGN.md` e `image.png`, íconos de Facebook e Instagram, etc.).
5. Antes de publicar: cambiar todos los datos [EJEMPLO] y probar en un celular real.

## Foto de bordado y frase de portada (26-nov-2026)
Todo aprobado por el dueño y guardado en Git.
- **Foto de bordado:** el servicio 02 (Bordado de logos y escudos) usa ahora `img/bordado-detalle.jpg`, una foto realista de un bordado en rombo (hilo naranja y crema sobre tela azul), recortada a 600 × 600 px. El dibujo `bordado-detalle.svg` sigue en `img/` por si se quiere volver atrás. Ya no hay ningún uso del dibujo en la página.
- **Frase de portada más corta:** "Uniformes hechos a tu medida, con tu nombre y logo bordados" (antes "tu nombre y tu logo"). Cambiada en `index.html` y en `BRIEF.md`.

**Pendientes para la próxima sesión (se suman a los de arriba):**
1. Confirmar que la foto del bordado, la ilustración de la portada y las fotos de las prendas son del dueño o tienen permiso de uso.
2. Revisar en celular: "Lo que hacemos" (con la foto nueva), "Prendas" (con la imagen ampliada), "Cotiza tu uniforme" y la portada con la frase nueva.
3. Decidir si el botón de los pasos en celular lleva texto ("Ver los 5 pasos" / "Ocultar los pasos").
4. Decidir si "Villa Nueva" se queda en el título de la pestaña, la descripción para buscadores y los datos estructurados.
5. Actualizar `BRIEF.md` (todavía describe "Nuestro oficio", "Cómo cotizar" como sección aparte, el mapa y el uso del dibujo de bordado).
6. Las 4 decisiones abiertas: sacar `DESIGN.md` e `image.png`, íconos de Facebook e Instagram, prendas en celular (3 o 2 columnas) y barra lateral fija de contacto.
7. Antes de publicar: cambiar todos los datos [EJEMPLO] por los reales y probar en un celular real.
