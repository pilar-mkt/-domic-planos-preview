# DOMIC Experiences · Landing para subir planos

Landing minimalista para que los clientes de DOMIC envíen sus planos. Cada envío llega por email a **hello@domicexp.com** y **sales@domicexp.com** (en copia), con los datos del formulario y los planos como adjuntos. Sigue el estilo de domicexperiences.com: tipografía Inter, paleta oscura y crema, botón bronce.

## Archivos

| Archivo | Para qué es |
|---|---|
| `web/domic-plans-en.html` | **Versión final en inglés** para subir al sitio de DOMIC. |
| `web/domic-plans-es.html` | **Versión final en español** para subir al sitio de DOMIC. |
| `index.html` | Vista previa con selector English / Español (GitHub Pages). También envía de verdad a hello@domicexp.com. |
| `ghl/` | Versiones anteriores para GoHighLevel. Ya no hacen falta si se usan las de `web/`. |

## Cómo llegan los planos

El formulario envía a [FormSubmit](https://formsubmit.co), un servicio gratuito sin cuenta que reenvía cada envío por email:

- **Para:** hello@domicexp.com, con copia a sales@domicexp.com
- **Asunto:** "New plans received · DOMIC landing (EN)" o "Nuevos planos recibidos · Landing DOMIC (ES)"
- **Contenido:** nombre, email, teléfono, ubicación, tipo de proyecto, arquitecto, comentarios e idioma, en una tabla. Cada plano va como adjunto (Plan 1, Plan 2…).
- **Responder:** el mail se puede contestar directo al cliente.
- **Límite:** 10 MB en total por envío. La página avisa si se supera.

Después de enviar, el cliente vuelve a la misma página y ve el mensaje de gracias.

## Activación (una sola vez)

El **primer envío** no llega como formulario: FormSubmit manda a hello@domicexp.com un email de confirmación. Alguien con acceso a esa casilla tiene que hacer clic en **Activate Form**. Desde ese momento todos los envíos llegan normalmente.

Recomendado después de activar: FormSubmit envía un código alias (cadena aleatoria). Reemplazar `hello@domicexp.com` en el `action` del formulario por ese código para que el email no quede visible en el código de la página.

## Subirlo al sitio (Astro)

Las páginas son HTML completos e independientes. Opciones:

1. **Más simple:** copiarlas a `public/` del proyecto Astro (por ejemplo `public/en/plans/index.html` y `public/planos/index.html`).
2. **Integrado:** crear `src/pages/en/plans.astro` y `src/pages/planos.astro` y pegar el contenido del HTML (el `<style>` y los `<script>` funcionan igual; agregar `is:inline` a los `<script>` para que Astro no los procese).
