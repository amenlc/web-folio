# web-folio

Landing page estática de Café & Pilates (`cafe-pilates-landing-page/src/index.html`).

## Planes

Los botones "Elegir Plan" de cada sede enlazan directo al plan en BoxMagic Market:

| Sede | Plan | Precio | Link de pago |
|---|---|---|---|
| Egaña | 4 clases | $41.300 | https://boxmagic.cl/market/plan/XY0lwxw4kV |
| Egaña | 8 clases | $72.300 | https://boxmagic.cl/market/plan/y30EORxLb9 |
| Egaña | 12 clases | $98.100 | https://boxmagic.cl/market/plan/7XLbYWvDV5 |
| Infante | 4 clases | $41.300 | https://boxmagic.cl/market/plan/oV4doOQLr2 |
| Infante | 8 clases | $68.200 | https://boxmagic.cl/market/plan/6XD9Y6jD2W |
| Infante | 12 clases | $92.990 | https://boxmagic.cl/market/plan/wvLYpqMD7E |

Al cambiar precios, actualizar también: el `value` del evento `fbq('track', 'Lead')` de cada botón, las `Offer` del JSON-LD, la pregunta de precios del FAQ (HTML y JSON-LD) y `src/llms.txt`.

## Sección "Reserva en la App" (BoxMagic)

Sección `#app` debajo de Contáctanos, con enlace en el menú principal ("Reserva en la App", último ítem a la derecha). Contiene, en horizontal:

- App Store: https://apps.apple.com/cl/app/members-boxmagic/id6479632550
- Google Play: https://play.google.com/store/apps/details?id=app.boxmagic.members
- Botón "Accede en tu navegador": https://members.boxmagic.app

Los badges se descargaron de https://cualesmi.boxmagic.app/members y están en `src/assets/img/boxmagic/`. Estilos en `.app-section` / `.app-links` al final de `src/css/style.css`.

## Planes en actualización y reservas BoxMagic

- Los overlays de "Nuestros Planes" muestran las tarjetas y botones BoxMagic Market habilitados (la capa blur "en actualización" `.wip-wrapper`/`.wip-blur` fue removida).
- Los botones de "Nuestras Sedes" (y las URLs de reserva del JSON-LD) apuntan a `https://members.boxmagic.app/a/g?o=pi-e` (antes Bewe) y abren en pestaña nueva.
- En el menú, "Reserva en la App" se muestra como pill/botón (clase `.nav-pill` en `style.css`).
- Sección `#app`: en iPhone/iPad solo se muestra App Store y en Android solo Google Play (detección por user agent en `main.js`, clases `is-ios`/`is-android` en `<html>`); en escritorio se ven ambos. Badges con tamaño fijo (160×54 / 182×54).
- **Caché:** al cambiar CSS/JS, subir la versión en `index.html` (`style.css?v=…`, `main.js?v=…`; actual 1.15) para que el hosting/navegador tome los cambios.
