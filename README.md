# web-folio

Landing page estática de Café & Pilates (`cafe-pilates-landing-page/src/index.html`).

## Planes

Los botones "Elegir Plan" de cada sede enlazan directo al formulario de pago de Webpay:

| Sede | Plan | Precio | Link de pago |
|---|---|---|---|
| Egaña | 4 clases | $41.141 | https://www.webpay.cl/form-pay/401549 |
| Egaña | 8 clases | $72.004 | https://www.webpay.cl/form-pay/401550 |
| Egaña | 12 clases | $99.781 | https://www.webpay.cl/form-pay/401553 |
| Infante | 4 clases | $41.141 | https://www.webpay.cl/form-pay/401543 |
| Infante | 8 clases | $67.889 | https://www.webpay.cl/form-pay/401544 |
| Infante | 12 clases | $92.580 | https://www.webpay.cl/form-pay/401547 |

Al cambiar precios, actualizar también: el `value` del evento `fbq('track', 'Lead')` de cada botón, las `Offer` del JSON-LD, la pregunta de precios del FAQ (HTML y JSON-LD) y `src/llms.txt`.

## Banner de comprobante

Bajo las tarjetas de cada sede hay un banner (`.comprobante-banner`, con `data-sede`) que pide enviar el comprobante por WhatsApp (`https://wa.me/56933419907`). Por defecto el mensaje es "Hola! He comprado un plan en Sede X"; al hacer clic en "Elegir Plan", `js/main.js` reescribe el link a "Hola! He comprado un plan de N Clases en Sede X" (toma el plan del `<h3>` de la tarjeta). El plan elegido se guarda en `localStorage` por sede (`planElegido:<sede>`), así el link lo sigue incluyendo si se recarga la página o se vuelve desde Webpay en la misma pestaña. Texto del banner en 1.25rem y negrita.

## Sección "Reserva en la App" (BoxMagic)

Sección `#app` debajo de Contáctanos, con enlace en el menú principal ("Reserva en la App", último ítem a la derecha). Contiene, en horizontal:

- App Store: https://apps.apple.com/cl/app/members-boxmagic/id6479632550
- Google Play: https://play.google.com/store/apps/details?id=app.boxmagic.members
- Botón "Accede en tu navegador": https://members.boxmagic.app

Los badges se descargaron de https://cualesmi.boxmagic.app/members y están en `src/assets/img/boxmagic/`. Estilos en `.app-section` / `.app-links` al final de `src/css/style.css`.

## Planes en actualización y reservas BoxMagic

- Al abrir los planes de una sede (overlay de "Nuestros Planes"), las tarjetas se muestran con una capa blur (`.wip-wrapper` / `.wip-blur` en `style.css`) y el mensaje "Plataforma en actualización". Los botones Webpay quedan deshabilitados mientras tanto. Para quitarlo: eliminar el `<div class="wip-blur">…</div>` y el wrapper `.wip-wrapper` en ambos overlays.
- Los botones de "Nuestras Sedes" (y las URLs de reserva del JSON-LD) apuntan a `https://members.boxmagic.app/a/g?o=pi-e` (antes Bewe) y abren en pestaña nueva.
- En el menú, "Reserva en la App" se muestra como pill/botón (clase `.nav-pill` en `style.css`).
- Sección `#app`: en iPhone/iPad solo se muestra App Store y en Android solo Google Play (detección por user agent en `main.js`, clases `is-ios`/`is-android` en `<html>`); en escritorio se ven ambos. Badges con tamaño fijo (160×54 / 182×54).
- **Caché:** al cambiar CSS/JS, subir la versión en `index.html` (`style.css?v=…`, `main.js?v=…`; actual 1.15) para que el hosting/navegador tome los cambios.
