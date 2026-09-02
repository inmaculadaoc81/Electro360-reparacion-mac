ELECTRO 360 ONE PAGE

Dominio:
https://laboratoriodeelectronica.com.es/

Teléfono SOLO en caja de información:
+34 919 29 80 50

Teléfono en todos los botones telefónicos:
+34 914 46 85 03

Diagnóstico:
GRATUITO

Servicio:
Servicio técnico independiente especializado en:
- MacBook Air
- MacBook Pro
- iMac
- Mac mini
- Mac Studio
- Mac Pro

Incluye:
- Logo e isotipo suministrados
- H1 centrado en tiempo sin equipo + información/datos
- WhatsApp 24/365
- Recogida
- Atención telefónica
- Google Business
- YouTube
- Cal.com
- Formulario SMTP
- Chatbot n8n corregido
- Mapa
- SEO One Page
- Sección específica sobre qué ocurre con los datos si el Mac no enciende
- Aviso de servicio técnico independiente

Variables SMTP compartidas en Vercel:
SMTP_HOST=cp7124.webempresa.eu
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=soporte@kelatos.com
SMTP_PASS=[configurada únicamente en Vercel]
CONTACT_EMAIL=soporte@kelatos.com

El correo no aparece visible en la web; solo se utiliza en /api/contacto.

Google Analytics:
G-PZQR516LKV

HISTORIAL: el repositorio era multipágina (12 páginas /servicios/ de
averías Mac) y se convirtió a one-page; esas páginas fueron
eliminadas en commits anteriores. Como ya no existen en el sitemap
actual, se ha añadido middleware.mjs para redirigir (301) cualquier
URL antigua a la home, evitando 404 en enlaces indexados o backlinks
antiguos. Excluye /api/* y cualquier ruta con extensión de archivo.
Se añadió "@vercel/functions": "^2.0.3" a package.json como
dependencia de esta función.

REVISIÓN ADICIONAL (esta pasada):
- Ya estaba bien: banner de cookies, schema.org (ya usaba
  correctamente el teléfono de la caja de información,
  +34 919 29 80 50, no el de los botones), sección SEO "Guía Mac",
  menú móvil, borde blanco del chat, api/contacto.js con SMTP +
  nodemailer. No se ha modificado ninguno de estos, ni ningún número
  de teléfono.
- Google Analytics: no existía. Añadido G-PZQR516LKV.
- Meta robots: no existía. Añadido.
- .navcall: ya tenía white-space:nowrap en CSS, pero el texto seguía
  siendo largo ("Atención Telefónica 24 horas 365 días") y deformaba
  la píldora. Acortado a solo el número (mismo número de los botones,
  +34 914 46 85 03).
- H1 de portada reescrito, corto, directo y totalmente afirmativo
  (sin interrogación ni condicionales), incluye la marca: "Tu Mac no
  funciona. Aquí lo revisamos con garantías." Tamaño del H1 aumentado:
  clamp(38-56px) → clamp(46-74px) en escritorio, 40px → 48px en
  móvil.

REVISIÓN (fixes estándar aplicados):
- Menú móvil: no existía botón de menú en móvil (.links se ocultaba a
  partir de 920px sin ninguna alternativa). Añadido botón .menu-btn +
  desplegable #mobileMenu con los mismos enlaces.
- Chatbot: el selector [class*="chat-window"] (tanto en CSS como en el
  script JS de reposicionamiento) coincidía también con
  chat-window-toggle, pisando su posición. Corregido añadiendo
  :not([class*="toggle"]) en ambos sitios (CSS y JS).
- Añadido borde blanco (border:1px solid #fff!important) al botón del
  chat, en CSS y en el script JS.
- Añadida sección de contenido SEO propio (#guia "Guía Mac"), enlazada en
  el menú de escritorio y en el menú móvil.
- Ya incluía datos schema.org LocalBusiness; no se ha tocado.

DOMINIO CONFIRMADO POR EL CLIENTE:
- El dominio original (https://informaticoschamberi.com.es/) coincidía con
  el usado en el repositorio ToshibaWEB2 (otra marca distinta). El cliente
  confirmó que el dominio real de Electro 360 es
  https://laboratoriodeelectronica.com.es/, así que se ha actualizado en
  canonical, og:url, robots.txt, sitemap.xml y el JSON-LD.

REVISIÓN ADICIONAL (a petición del cliente, regla general de la familia):
- Quitada la pestaña/etiqueta rotada del hero (.hero-chip o
  .hero-tag) que sobresalía y se solapaba visualmente con la caja de
  información en anchos de tablet/escritorio medio (detectado con
  captura en vivo en AcerTech). Regla para toda la familia: no volver
  a añadir este tipo de elemento decorativo. (La regla CSS .hero-chip
  se deja intacta, sin uso, según práctica habitual de la familia.)

REVISIÓN ADICIONAL (checklist unificado de la familia, a petición del cliente):
- H1 repetía la plantilla "no funciona" ("Tu Mac no funciona. Aquí lo
  revisamos con garantías."). Reescrito, incluye la marca: "Repara tu
  Mac con diagnóstico gratis y garantía." (8 palabras).
- BUG REAL — dos textos decorativos gigantes sin ninguna reducción de
  tamaño en tablet/móvil: ".models::after" ("ELECTRO 360", 145px) y
  ".data-art::before" ("TUS DATOS", 84px). Añadida reducción en
  tablet (90px/58px) y móvil (50px/38px). El badge legible
  ".data-art::after" ("ARCHIVOS · FOTOS · TRABAJO · COPIAS") no es un
  watermark, no se ha tocado.
- BUG REAL — el botón CTA de teléfono no tenía icono, a diferencia del
  de WhatsApp. Añadido (verificado con cuidado el cierre de las
  etiquetas </a>: 27 aperturas / 27 cierres).
- BUG REAL — la casilla de política de privacidad existía pero el
  texto no enlazaba a ningún sitio. Añadido el enlace estándar de la
  familia a https://kelatos.com/privacy-policy/, resaltado en azul.
- BUG REAL — a pesar de que el README original decía "Aviso de
  servicio técnico independiente" como funcionalidad incluida, en el
  HTML solo existía un texto de independencia dentro del hero
  (.independent), no la franja prominente y estandarizada debajo del
  menú que usa el resto de la familia. Añadida esa franja
  (.disclaimer-bar) sin quitar el texto del hero, que sigue aportando
  contexto ahí. Verificado antes que .header no usa display:flex
  directamente.
- Añadido "Sábados, domingos y días festivos estamos cerrados" debajo
  del horario.
- Verificado sin bugs: no hay ninguna etiqueta rotada tipo hero-chip
  en el HTML (ya eliminada en el barrido anterior); Cal.com ya estaba
  presente; schema.org ya usaba correctamente el teléfono de la caja
  de información; formulario correctamente conectado a
  /api/contacto.

REVISIÓN ADICIONAL (checklist unificado de la familia, a petición del cliente — repo 28/48):
- BUG REAL — enlace de Cal.com desactualizado. Actualizado a
  https://cal.com/kelatos/30min?embed=true&theme=light&attendeePhoneNumber=%2B34&overlayCalendar=true.
- Verificado: el correo soporte@kelatos.com no aparece visible.
- BUG REAL — el mensaje prellenado de WhatsApp decía "¡Hola Kelatos!".
  Corregido a "¡Hola Electro360!".
- BUG REAL — el menú móvil (#mobileMenu, estilo atributo hidden) no
  tenía ningún listener que lo cerrara al pulsar un enlace. Añadido el
  script estándar de la familia.
- Verificado: sin iconos ni imágenes con proporciones fijas
  incorrectas.
- Verificado: el H1 en móvil ya está en 48px.
- BUG REAL — botones del hero (.cta) con border-radius de 16px y sin
  estado hover. Aumentado a border-radius:999px; añadido
  filter:brightness(.88) en wa/pickup (colores sólidos) y relleno
  sólido con var(--dark) + texto blanco en el botón de teléfono
  (estilo contorno) al pasar el ratón.
- Verificado: .hero-badge es un único elemento decorativo, no el
  patrón de franja de insignias de 4 elementos de la familia Dyson; no
  aplica la reubicación.

REVISIÓN ADICIONAL (nueva regla de menú móvil, a petición del cliente):
- BUG REAL — la franja de aviso de independencia estaba dentro de
  <header>. Movida fuera de <header>, como hermana justo después de
  él y antes del hero: sigue siendo la misma franja amarilla de ancho
  completo.
- Verificado: el header (.header{position:sticky;top:0}) ya se
  mantenía fijo/pegado arriba al hacer scroll; no requería cambios.
- Verificado de nuevo: el checklist de 7 puntos ya estaba aplicado de
  una pasada anterior; no requería cambios.
