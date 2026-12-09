# `.github` — Configuración global y donaciones (Borrador inerte)

> **Estado actual: INERTE (repositorio privado + enlaces comentados)**
>
> En GitHub, los archivos comunitarios por defecto dentro de un repositorio `.github` **solo aplican a tus repositorios públicos cuando este repo es público**. Mientras siga **privado**, no tiene ningún efecto sobre tus publicaciones.

---

## Estructura del repositorio

| Ruta | Propósito |
| --- | --- |
| [`FUNDING.yml`](./FUNDING.yml) | Configura el botón nativo **Sponsor** en todos tus repos públicos (actualmente todo comentado). |
| [`templates/DONATE_SNIPPET.md`](./templates/DONATE_SNIPPET.md) | Bloques Markdown listos para pegar en tu README de perfil (`nm-cash/nm-cash`) o en cada repo (versión español e inglés). |
| [`assets/`](./assets/) | Carpeta pensada para guardar tu imagen de QR de MercadoPago (`mp-qr.png`) y reutilizarla desde cualquier repo. |

---

## Checklist para activarlo cuando abras tus cuentas

### 1. Abrir y configurar las cuentas
- [ ] **Cafecito (ARS / MercadoPago):** crear cuenta en [cafecito.app](https://cafecito.app) y vincular MercadoPago.
- [ ] **MercadoPago QR / Alias (opcional):** descargar tu QR desde la app de MercadoPago y guardarlo en `assets/mp-qr.png`. *(Recordá que un QR/Alias personal muestra tu nombre completo y CUIL/CUIT al transferir).*
- [ ] **Ko-fi (USD / Internacional):** crear cuenta en [ko-fi.com](https://ko-fi.com) y vincular tu cuenta de PayPal.
- [ ] **PayPal (USD / Internacional):** configurar tu link en [paypal.me](https://www.paypal.com/paypalme/).
- [ ] **GitHub Sponsors (USD / Internacional, opcional):** solicitar alta en [github.com/sponsors](https://github.com/sponsors) (requiere formulario W-8BEN y cuenta bancaria mediante Stripe Connect).
- [ ] **Cripto (opcional):** definir dirección(es) pública(s) si querés aceptar USDC/USDT/BTC.

### 2. Reemplazar los placeholders
- [ ] Editar [`FUNDING.yml`](./FUNDING.yml): descomentar las plataformas elegidas y reemplazar `TU_USUARIO_*`.
- [ ] Editar [`templates/DONATE_SNIPPET.md`](./templates/DONATE_SNIPPET.md): reemplazar `TU_USUARIO_*`, `TU.ALIAS.MP` y quitar los medios que no uses.
- [ ] Subir `assets/mp-qr.png` (si decidís mostrar el QR de MercadoPago).

### 3. Publicar (pasar de inerte a activo)
- [ ] Hacer `git commit` y `git push` a `main`.
- [ ] En GitHub, ir a **Settings → General → Danger Zone → Change repository visibility → Make public**.
- [ ] En los repositorios donde quieras mostrar el botón **Sponsor**, confirmar que esté tildado **Settings → Features → Sponsorships**.
- [ ] Pegar el bloque deseado de `templates/DONATE_SNIPPET.md` en tu perfil (`nm-cash/nm-cash`) y/o en los `README.md` de tus proyectos.

> **Tip:** Si algún repositorio puntual necesita configuraciones de donación distintas (o no mostrar el botón Sponsor), podés agregar un archivo `.github/FUNDING.yml` propio dentro de ese repo para sobreescribir el global.
