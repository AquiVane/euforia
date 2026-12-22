# HANDOFF — euforia (euforia.cosmart.com.ar)

## 21/12 (noche) — Panel: listas desplegables de filtros
- `/panel`: bloque «Filtros» (desplegable, abierto) con una lista por dato (género, país, provincia, industria, seguidores IG/TT, presupuesto, mes de alta y todos los de `FILT`), cada opción con su conteo. Se combinan y quedan sincronizadas con las barras (que siguen filtrando al tocarlas). Antes solo se podía filtrar tocando las barras y Vaneh no lo veía.

## 21/12 (noche) — Género en el formulario (rama `claude/euforia-genero`)
- `unirme`: «Género *» obligatorio con Femenino, Masculino, No binario, X y Prefiero no informar (antes: Femenino/Masculino/No binario/Otro, sin opción vacía: quien no lo tocaba quedaba como Femenino sin querer). La ficha de la marca no muestra «Prefiero no informar». Las creadoras anteriores pueden tener «Femenino» por defecto y «Otro»: no se tocó el dato.

## 21/12 (noche) — Provincia y localidad (rama `claude/euforia-provincia-localidad`)
- `unirme`: campos «Provincia / estado» (con lista de provincias argentinas y texto libre para otros países) y «Ciudad o localidad donde vivís», obligatorios; se envían `provincia` y `localidad` (antes la localidad iba en un solo campo y el servidor la descartaba, ver HANDOFF de `cosmart-workers`).
- `base`: la ficha de la marca muestra «País · Localidad, Provincia · Género» (por traslados). `panel`: filtro «Provincia» y sección «Ubicación» en la ficha.
- `completar-perfil.html` (noindex): landing con link firmado `?id=&t=` donde las ya registradas completan provincia, localidad y edad. **Pendiente:** el mail que las invita (texto a aprobar por Vaneh; se manda en tandas por el tope diario de Brevo).

## 21/12 (noche) — Video de ejemplo y «Por qué elegirla» sin links (rama `claude/euforia-video-y-texto`, apilada sobre `claude/euforia-panel-todos-los-filtros`)
- `unirme`: bloque «Video de ejemplo (opcional)» (MP4/MOV/WEBM, máx. 30 s y 25 MB, controlados en el navegador; se sube a `/api/upload-video` y viaja como `video_key`; si falla, el alta sigue sin video) con aviso de que lo ven las marcas suscriptas; «Por qué elegirla» rechaza links (`textoConLink`) y dice «Sin links». `subir-foto`: mismo campo opcional de video (`/api/subir-video-perfil`).
- `base`: si la creadora tiene video, botón «▶ Ver video» en la ficha: baja el video con el token de la marca (`Authorization`, sin token en la URL) y lo reproduce adentro.
- `panel`: la ficha muestra el video (con «Quitar video») y el texto «Por qué elegirla» editable con «Guardar texto»; filtros nuevos «Video de ejemplo» y «Por qué elegirla con link» para encontrar los textos con link.
- Costo/espacio: ver HANDOFF de `cosmart-workers` (tope 4 GB de videos; R2 gratis hasta 10 GB en TODA la cuenta).


## 21/12 (noche) — Panel: todos los filtros y Instagram/portfolio en el listado (rama `claude/euforia-panel-todos-los-filtros`)
- `panel.html`: filtros nuevos (canjes, estilo de vida, redes cargadas, edita videos, alimentación, engagement, salir en la home, verificación, foto de cuerpo, pedido de foto por mail) sobre los que ya había (género, país, industrias, seguidores IG/TikTok, presupuesto, alta, estado, foto); el listado muestra Instagram y portfolio con link (clic en el link no abre la ficha) y el buscador también busca por TikTok y portfolio. Requiere `creadoras-resumen` ampliado (worker, rama del mismo nombre en `cosmart-workers`).

## 21/12 (noche) — Precios de los planes nuevos (rama `claude/euforia-precios-planes`)
- Aprobados por Vaneh: Conexión US$430, Euforia US$2.040 (cada 3 meses), Max US$5.940 (cada 6 meses; **sin** «1 mes gratis»); tachados al 75% off (US$1.720 / 8.160 / 23.760). Criterio: la creadora cobra US$100 / 85 / 70 por video según el plazo (rango US$70–100 que cobran) y COSMART se queda con el 30% (precio = costo de la creadora ÷ 0,70). Supuestos de contenido por mes: post/estático = 40% de un video, reel = video, 5 historias = 30% de un video. Margen real ~24% después de comisiones.
- Se actualizaron `base.html` (USD, tachados, pesos de respaldo al `tc` 1.655 y botones de PayPal) y `mp-productos-ganadores` (`EUFORIA_PLANES_USD`).

## 21/12 (noche) — Plan de creadora «por única vez» = formulario personalizado (rama `claude/euforia-solicitud-creadora`)
- Al elegir «Para publicar en las plataformas de la creadora» se oculta la grilla de planes y se despliega un formulario (rubro, producto/servicio, cantidad y duración de videos, tiempo de campaña, derechos de imagen, ADS, presupuesto OPCIONAL, Instagram, TikTok, qué comunicar, comentarios; suma la creadora que la marca estaba mirando). Envía `POST /api/solicitud-creadora` → mail «Solicitud de Creadora UGC — <marca>» a info@cosmart.com.ar (worker: cosmart-workers#75). Sin precio ni nombre de plan, a pedido de Vaneh.
- Corrección: el plan Euforia vuelve a decir «(mensuales)» (Vaneh aclaró que las cantidades son mensuales, no semanales).

## 21/12 (noche) — Planes, filtro de presupuesto y panel (rama `claude/euforia-planes-panel`)
- `base.html` planes: pesos = USD × `tc` de `/api/precio` (`aplicarTC`, mismo cálculo que el cobro en `mp-productos-ganadores`; ver HANDOFF de `cosmart-workers`, rama `claude/euforia-planes-dolar`); «Pago único trimestral» / «Pago único semestral · 1 mes gratis» (más grande y legible); sin «stories por día» (nota «Incluye historias en cantidades a considerar según la propia creadora» y «*Incluye derecho a uso de imagen por el tiempo que dura el plan, incluyendo ADS» en los 3 planes); plan Euforia «(semanales)»; Max «Hasta 4 reels» y «Hasta 5 historias»; con la modalidad «plataformas de la creadora» los planes se ocultan. **Pendiente:** plan de creadora «por única vez» (faltan nombre, precio y contenido de Vaneh).
- `base.html`: filtro «Presupuesto por video» (USD; los presupuestos en ARS se pasan con el dólar del día; sin presupuesto no entra cuando hay filtro).
- `panel.html`: filtros por seguidores de Instagram, de TikTok y presupuesto; los links de portfolio/YouTube/TikTok/Instagram se normalizan (portfolio sin `https://` abría `euforia.cosmart.com.ar/<link>`; un TikTok escrito como nombre con espacios abre la búsqueda de TikTok).
- TikTok: el formulario decía «TikTok *» pero no se validaba; desde el 21/12 es opcional.

## 21/12 (noche) — Panel: fichas completas
- `/panel` suma «Fichas completas»: listado (nombre, país, Instagram, seguidores, foto) que respeta los filtros y un buscador; al tocar una fila se abre la ficha entera (fotos, mail, WhatsApp, Instagram/TikTok/YouTube con link, seguidores, industrias, canjes, estilo de vida, presupuesto, por qué elegirla, experiencia, medidas) y el botón «Eliminar perfil». Usa `GET /api/admin/creadora?id=` (worker).

## 21/12 (noche) — `base`: filtros de país y redes (rama `claude/euforia-filtros-base`)
- El filtro de País nunca coincidía: `creators.pais` se guarda con bandera («🇦🇷 Argentina») y el chip valía «Argentina». Ahora se compara sin la bandera (`paisNombre`). El filtro de redes ignoraba Facebook y Twitch: agregados. Probado con 3 creadoras de ejemplo (país, Facebook, Twitch, rubro, canjes, limpiar).

## 21/12 (noche) — Landing `/subir-foto`
- Página noindex a la que lleva el mail «Falta tu foto para aprobar tu perfil»: link firmado `?id=&t=`; muestra solo los campos de foto que faltan (cara obligatoria, cuerpo opcional), reduce la foto antes de subir y confirma. Usa `GET /api/foto-pendiente` y `POST /api/subir-foto-perfil` (worker). El envío del mail es automático (cron diario del worker, ver HANDOFF de `cosmart-workers`).

## 21/12 (noche) — Panel de control de creadoras (`/panel`)
- Página `panel.html` (noindex): tarjetas (total, activas, con/sin foto, aceptan home) y gráficos de barras por género, país, industrias y altas por mes; cada barra y cada botón filtra y se combinan (el recuento de cada gráfico ignora su propio filtro). Usa la sesión de `/acceso-prueba` y `GET /api/admin/creadoras-resumen` (worker, PR cosmart-workers#71). `acceso-prueba` ahora ofrece «La base» o «El panel» en vez de redirigir solo a `/base`.

## 21/12 (noche) — `unirme`: fotos reducidas antes de subir
- `reducirFoto()` en `unirme.html`: lado mayor 1400 px, JPG calidad 0,85 (si falla o no pesa menos, sube la original). Solo afecta altas nuevas; las fotos ya subidas siguen pesadas (ver HANDOFF de cosmart-workers, rama `claude/euforia-rotacion-semanal`).

## 21/12 (noche) — `base`: botón «Eliminar perfil» solo para la cuenta de prueba admin
- Con la sesión de `/acceso-prueba` (marca `PRUEBA (admin)`), `/api/creators` devuelve `admin:true` y el modal de cada creadora muestra «Eliminar perfil» → `POST /api/admin/creator-eliminar {id}` (token de la cuenta de prueba): pone `activa=0` y `consiente_home=0` (no borra la fila; el mail sigue ocupado). Worker: cosmart-workers rama `claude/euforia-eliminar-creadora`.

## 21/12 (noche) — Acceso de prueba sin vencimiento (front)
- Textos de `acceso-prueba` y `admin-referidos` actualizados: la cuenta de prueba no vence (worker: cosmart-workers rama `claude/euforia-prueba-permanente`, PR #69).

## 21/12 (noche) — Página `acceso-prueba` (rama `claude/euforia-acceso-prueba-pagina`)
- `/acceso-prueba` (noindex): Vaneh pone la clave de prueba (`ADMIN_PRUEBA_KEY` del `euforia-worker`, ver HANDOFF de `cosmart-workers`), el worker devuelve un token de marca de prueba (7 días) y la manda a `/base`. Requiere que el worker de cosmart-workers#68 esté desplegado y el secret cargado.

## 21/12 (tarde) — Logos más chicos, PayPal sin corte y acceso de prueba (rama `claude/euforia-acceso-prueba-logos`)
- Logos: 26 px en escritorio y 20 px en móvil (`suscripcion`, `base`, y 24 px en las landings GEO); los de 38/27 px ocupaban demasiado.
- `suscripcion`: el iframe de PayPal se cortaba en celular (el botón de tarjeta quedaba a medias); se le fuerza `min-height:150px !important` al contenedor `.paypal-buttons` y al iframe. No se pudo probar con PayPal real desde el entorno de desarrollo: verificar en el celular.
- `admin-referidos`: card «Ver la base como marca (prueba, sin pagar)» → `POST /api/admin/acceso-prueba` (worker, PR cosmart-workers#67, SIN desplegar) → guarda el token en `localStorage.euforia_brand_token` y abre `/base`. No funciona hasta desplegar `euforia-worker`.

## 21/12 — Landings GEO (rama `claude/euforia-geo-landings`)
- Nuevas páginas de solo texto, textos aprobados por Vaneh: `/creadoras-ugc-para-marcas` y `/ser-creadora-ugc` (respuesta directa arriba, títulos en forma de pregunta, FAQ con JSON-LD `FAQPage` + `WebPage`, canonical, OG).
- `sitemap.xml` con las 2 páginas; `robots.txt` con rastreadores de IA permitidos (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended; `/base` sigue bloqueada); `llms.txt` nuevo.
- Se omitió la pregunta «¿tiene costo para creadoras?» (sin confirmar). El precio US$12 va en el texto de marcas: si cambia, actualizar la página, el JSON-LD y `llms.txt`.
- Pendiente: pedirle a Vaneh que valide en Rich Results Test, probar en ChatGPT/Perplexity/Claude («creadoras UGC Argentina») y sumar menciones externas; enlazar las páginas desde la home si lo aprueba.

## 21/12 — Ancho del pago igual al de las tarjetas
- `suscripcion` (≥900 px): el cuadro de pago mide lo mismo que las 2 tarjetas juntas (616 px), con columna del precio de 230 px.

## 21/12 — Logo, favicon y layout de suscripción (rama `claude/keen-heisenberg-spvebr`)
- Favicon: era el imán de COSMART; ahora es la E sola de Euforia (`images/favicon-*.png` + `.ico`, sacada del logo).
- Logo: archivo `images/logo-euforia.png` (recortado, E a color, letras azul marino) en vez del PNG base64 con `filter:brightness(0)` que lo dejaba negro y diminuto. Usado en `suscripcion` y `base` (en `base` móvil 24 px, sin probar logueada).
- `suscripcion`: las 4 tarjetas en 2×2; en escritorio (≥900 px) el cuadro de pago va en 2 columnas (precio a la izquierda, datos y pago a la derecha) para acortar el scroll; `#paypal-sub-btn` con alto mínimo para que no se corten los botones en celular; en móvil el logo ya no pisa "Ver base de creadoras".

## 21/12 — Arreglos marcas y creadoras (PR #3 mergeado y publicado el 21/12, workers desplegados antes)
Revisión pedida por Vaneh (21/12). Va junto con la rama del mismo nombre en `cosmart-workers` (euforia-worker + mp-productos-ganadores): **desplegar los workers ANTES de mergear este front**.
- `suscripcion`: si PayPal no carga, Mercado Pago igual se arma (antes el error de `paypal.Buttons` cortaba todo el script); validación de email/privacidad en `onClick` de PayPal; casillero de privacidad ya no viene tildado; textos chicos del recuadro azul con contraste legible; separador "o" oculto.
- `base`: botón del cartel → `/suscripcion` (antes `/#suscribirse`, ancla inexistente); foto de cara (`foto_perfil_url || foto_cara_url`); los ejemplos (MOCK) solo en local; filtros con los mismos valores que `unirme` (chip con varios valores separados por `|`; "Sin canjes" usa `acepta_canjes`); textos de creadoras escapados (`esc()`); planes: Mercado Pago por `mp-productos-ganadores /preference` (producto `euforia-conexion|plan|max`, monto fijo del servidor, botón a `init_point`, vuelve con `?pago=`), PayPal y MP avisan al CRM qué plan y qué creadora (`/api/plan-elegido`). Incluye el commit pendiente de `claude/ventas-servicios` (PayPal → `/ventas/paypal-servicio`).
- `unirme`: exige fotos de cara y cuerpo (máx 5 MB), privacidad y autorización de home (estaban con * pero no se validaban); si la subida de fotos falla, avisa y no guarda; TikTok pasa a opcional (sin *).

## 21/12 — Nota (sesión Correcciones en Euforia)
- Se detectó el mismo error de email vacío en el botón de tarjeta de PayPal y en el Brick de MP; ya estaba resuelto en `main` por la rama `claude/euforia-arreglos-marcas`, se conservó esa versión de `suscripcion.html`.

## 03/12 — SEO y copy público (rama `claude/seo-copy-euforia`, PR en borrador, sin mergear)
- Copy comercial sin menciones a si hay o no intermediarios: portada («Encontrá creadoras UGC alineadas con tu marca y explorá sus perfiles»), `suscripcion` (hero y «Contacto gestionado»). Proceso de contacto, contratos y pagos sin cambios.
- **Sin tocar a propósito:** el casillero legal `acepta_intermediario` de `unirme.html` (y su campo en el registro) es un término legal obligatorio; sacarlo requiere decisión de Vaneh y del backend (`euforia-worker`).
- hreflang eliminado de index, unirme y suscripcion: eran 21 países apuntando a la misma URL (no hay versiones localizadas reales).
- Euforia es subdominio propio: canonical/OG/sitemap ya estaban bien (sin www a propósito); no se tocaron.

## 26/10 — Alarma de clon (pedido de Vaneh)
- Todas las páginas HTML llevan, justo después del `<meta charset>` del `<head>`, un `<script data-anticlon>`: si la página se muestra desde un dominio que no es el oficial (ni uno de los `*.pages.dev` propios), corta la carga, reemplaza todo por un cartel "ATENCIÓN: esta NO es la página oficial de …" con botón a la oficial, y avisa pidiendo `<oficial>/_clon/<dominio-del-clon>` (aparece como 404 en Analíticas de Cloudflare → rutas más pedidas). **No sacarlo ni tocarlo; toda página HTML nueva tiene que llevarlo** (si hace falta, correr de nuevo el script que lo inserta o copiar el bloque de otra página del mismo repo).

## 22/10 — Hosting migrado de GitHub Pages a Cloudflare Pages
- **Motivo:** los términos de GitHub Pages no permiten usarlo como hosting de un negocio/e-commerce. Pedido de Vaneh.
- **Ahora:** proyecto **Cloudflare Pages `euforia`** (preview `euforia-9dl.pages.dev`) conectado a `AquiVane/euforia`, rama `main`, sin build, salida = raíz. Dominio personalizado: `euforia.cosmart.com.ar`. Cada push a `main` se publica solo. GitHub Pages **despublicado**; se borró `CNAME`.
- **Backend:** no cambió. Formulario UNIRME, pagos y referidos van contra `euforia-worker` (repo `cosmart-workers`), que acepta cualquier origen.
- **Comportamiento:** `/x.html` redirige (308) a `/x`; una URL inexistente devuelve el `index.html` con 200. Verificado en desktop y mobile: inicio, `/unirme`, `/suscripcion` (Mercado Pago + PayPal cargan) y `/base`.
- **Pendiente detectado, no tocado:** el sitio carga `www.cosmart.com.ar/hm.js` (mapa de calor) y esa dirección devuelve 404.

## 22/10 — Rediseño mobile de la home (index.html)
- Bloques CSS `MOBILE v2` y `MOBILE v3` al final del `<style>` (≤900px): header mínimo (53px, logo sin achicar: se recorta el PNG con padding transparente), sin tarjetas (todo en listas con líneas finas), secciones con fondo y espaciado uniformes.
- **Paleta (regla de Vaneh):** celeste = marcas, naranja de marca `#e87c5a` = creadoras (y acentos de viajes). Se unificaron los naranjas/rojos/vino/dorado en un solo naranja. Botones de acción de marca (incl. "Quiero cobertura turística") en celeste; "Soy creadora" y "Me interesa sumarme" en naranja.
- Solo se tocó `index.html`. `unirme`, `suscripcion` y `base` quedan sin retocar (pendiente si Vaneh quiere el mismo estilo).

## 23/10 — Creadoras destacadas en la home + consentimiento (rama `claude/euforia-destacadas`, SIN mergear)
- Idea de Vaneh: 3 creadoras por mes en la home, rotando hasta pasar por todas, para darles visibilidad (la ven todas las visitas, incluso marcas sin suscribirse). Solo entran las que dieron consentimiento.
- `index.html`: `#destacadasGrid` se llena desde `GET /api/destacadas` (euforia-worker). Si no hay ninguna con consentimiento o falla, quedan las 3 tarjetas de ejemplo. En la home no se muestran mail, teléfono ni medidas; solo nombre, inicial, país, categorías y foto de cara.
- `unirme.html`: casillero obligatorio `#consienteHome` (texto aprobado por Vaneh) → manda `consiente_home` en el registro.
- Las fotos se sirven por `/api/foto-destacada` del worker porque la URL pública de R2 incluye el mail de la creadora.
- Orden de salida a producción: (1) migración D1, (2) deploy de `euforia-worker`, (3) mail de autorización a las ya anotadas, (4) merge del front. Detalle en el HANDOFF de `cosmart-workers`.
