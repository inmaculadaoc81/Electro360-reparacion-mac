ELECTRO 360 ONE PAGE

Dominio:
https://informaticoschamberi.com.es/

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
No se proporcionó código para esta web; no se ha añadido ninguno.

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

PENDIENTE DE REVISAR:
- El dominio (https://informaticoschamberi.com.es/, en canonical, og:url,
  robots.txt, sitemap.xml y JSON-LD) es el MISMO que el usado en el
  repositorio ToshibaWEB2 (otra marca, ToshibaTech/Dynabook). Dos negocios
  distintos no pueden compartir la misma home de dominio; no se ha
  modificado nada hasta confirmar cuál de los dos debe tener este dominio
  o si Electro 360 necesita uno propio.
