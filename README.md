# Nicolas Barber boy

App de gestión para un barbero que atiende en su casa y a domicilio. Funciona en el navegador del iPhone y se puede agregar a la pantalla de inicio como una app.

## Qué hace

- **Hoy:** próxima cita, avisos por enviar, clientes a los que les toca volver o que dejaron de venir, e insumos por reponer.
- **Agenda:** citas en casa o a domicilio, con el tiempo de traslado bloqueado, aviso de choques y sugerencia de la próxima hora libre.
- **Clientes:** ficha con foto (con permiso del cliente), historial, frecuencia de corte calculada sola y consentimiento de datos.
- **Foto del corte:** al marcar un corte como realizado, la app pide la foto y la deja como foto de perfil.
- **Avisos por WhatsApp:** botones que abren WhatsApp con el mensaje ya escrito. No usa servicios pagados.
- **Stock y ventas:** insumos que se descuentan solos por corte; venta de productos opcional (apagada por defecto).
- **Números:** ingresos, clientes nuevos y recurrentes, ocupación de la agenda y ganancia por hora en casa y a domicilio.
- **Ajustes:** servicios y tarifas editables, mensajes de WhatsApp editables con vista previa, imagen de portada, horario, respaldo y exportación a Excel.

## Datos

Todo se guarda solo en el teléfono (almacenamiento local del navegador). No hay servidor ni base de datos en internet. Para no perder información, usa **Ajustes → Copiar respaldo** o **Exportar a Excel** de forma periódica.

La app trae datos de ejemplo ficticios. En la pestaña Hoy, el botón **Empezar en limpio** los borra. Antes de borrar, la app avisa, ofrece exportar o copiar un respaldo y pide escribir BORRAR para confirmar.

## Instalar en el iPhone

1. Publica el repositorio con GitHub Pages (ver abajo).
2. Abre la dirección en **Safari**.
3. Toca **Compartir** y luego **Agregar a inicio**.

## Publicar con GitHub Pages

GitHub Pages en un repositorio privado requiere un plan pagado de GitHub. Con el plan gratuito, el repositorio debe ser público:

1. **Settings → General → Danger Zone → Change visibility → Public.**
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La app queda en `https://leonardochile-apps.github.io/nicolas-barber-boy/`.

El código no contiene datos de clientes reales; esos viven solo en el teléfono de cada usuario.

## Créditos

Proyecto realizado por Leonardo Rebolledo. Soporte: leonardo.recast@gmail.com. Fotos: ver [NOTICE.md](NOTICE.md).
