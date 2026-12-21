# HANDOFF — euforia (euforia.cosmart.com.ar)

## 21/12 — Fix botón de tarjeta de PayPal (rama `claude/keen-heisenberg-spvebr`)
- `suscripcion.html`: con el email vacío, `createSubscription` devolvía `undefined`, PayPal tiraba `onError` y el cartel genérico "Error en el pago con PayPal" tapaba el mensaje real. Ahora la validación (privacidad + email) va en `onClick` con `actions.reject()/resolve()`, antes de abrir PayPal; `createSubscription` solo crea la suscripción. Cubre el botón amarillo y el azul/negro de tarjeta.
- Mismo arreglo en el Brick de Mercado Pago (`onSubmit`): si falta el email muestra el aviso y devuelve `Promise.reject()` (antes `undefined`, el botón quedaba colgado).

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
