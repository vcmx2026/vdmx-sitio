# vdmxbaja.com

Sitio público de VDMX · Victoria Chavez (chef privada y concierge en Todos Santos y Los Cabos).

- `public/` contiene el sitio listo para publicar (`index.html`, imágenes en `public/img/`, `sitemap.xml`, `robots.txt`).
- Cloudflare Workers publica `public/` en vdmxbaja.com cada vez que hay un cambio en la rama `main`.

Última publicación: 3 de diciembre de 2026 (calendarios, agenda comunitaria y portal de colaboradores).

## Calendarios

Los dos calendarios del sitio se actualizan editando `public/calendario.json`:

- **Agenda comunitaria** (`#eventos`): agrega eventos en `eventos` (copia el bloque `_ejemplo_evento`). Cada evento tiene botón para confirmar asistencia por WhatsApp y para agregarlo a Google Calendar.
- **Apartar fecha** (`#contacto`): en `reservas` defines las horas que pueden elegir los clientes, días que no trabajas, fechas u horas ya ocupadas, días mínimos de anticipación y meses hacia adelante.

Ningún calendario guarda datos personales: igual que el formulario, preparan un mensaje de WhatsApp.
