# Integraciones

Suntropy ofrece diversas integraciones con servicios externos. Se configuran en **Configuracion > Integraciones**.

## Integraciones disponibles

### Datadis
Importa [[curvas-de-consumo|curvas de consumo]] reales del cliente directamente desde la base de datos de distribuidoras electricas. Requiere tener usuario y contrasena de Datadis configurados en la plataforma.

### SMTP personalizado
Configura tu proveedor de correo para que los emails enviados al cliente (estudios, presupuestos) lleven el **dominio de tu empresa** en lugar del de Suntropy. Util para dar imagen de marca profesional.

### HubSpot y Odoo (conexion nativa)
Suntropy se conecta directamente con **HubSpot** y con **Odoo**. La conexion se hace una sola vez en **Configuracion > Integraciones**, en la tarjeta de cada plataforma: HubSpot se autoriza con su ventana de acceso, y Odoo pide la URL de la instancia, la base de datos y una clave de API de Odoo. Las credenciales nunca se dan por el chat.

Con la conexion hecha:
- **Suntropy -> HubSpot/Odoo**: un webhook reacciona a un evento de Suntropy (estudio creado, estudio ganado, PDF generado, registro de la calculadora solar...) y crea o actualiza el contacto, el negocio o la oportunidad, o adjunta el PDF. El webhook usa la conexion guardada, sin poner claves en las cabeceras.
- **HubSpot/Odoo -> Suntropy**: flujos de entrada que crean un estudio solar cuando se crea un contacto en HubSpot, o un contacto o una oportunidad del CRM en Odoo. Lo que entra desde la plataforma se cobra como uso de la API.
- Cada estudio queda **vinculado** a su registro de la otra plataforma, para actualizar en vez de duplicar. Los estudios que vienen de HubSpot u Odoo muestran su icono y el «ID en origen».

Ejemplo: para que al crear un estudio se actualice el cliente en Odoo, conecta Odoo y crea un webhook con el evento «estudio creado» que busque el contacto (por email, NIF o referencia) y actualice su ficha. Alexandria lo puede configurar y probar desde el chat (skill `alexandria-integraciones`).

### Otros CRM (Zoho, Pipedrive, etc.)
Para otras plataformas se usan **webhooks** genericos hacia su API, configurados en **Configuracion > Automatizaciones**. Permiten enviar datos de estudios al CRM y automatizar flujos de trabajo.

### Firma digital
Envia presupuestos para ser firmados digitalmente por el cliente. Los documentos originales y firmados quedan almacenados en **Herramientas > [[gestion-documentos|Documentos]] > Firmas digitales**.

### Pontio (financiacion)
Integra con Pontio para ofrecer opciones de financiacion directamente desde el balance economico del estudio de [[autoconsumo-individual]].

### Suntropy Connect
Programa de escritorio que conecta el **PVsyst** o el **PV\*SOL** instalados en el ordenador
del usuario con Claude o ChatGPT. Se contrata aparte del plan. Los ordenadores vinculados se
ven y se desconectan en **Configuracion > Integraciones > Suntropy Connect**.

Mas informacion: [[que-es-suntropy-connect]], [[gestion-de-equipos-connect]]

### Calculadora Solar (Solar Form)
Si tienes contratada la calculadora solar embebible en tu web, configurala desde el apartado **"Mas"** en el menu principal. Es un micrositio whitelabel conectado con el backend de Suntropy.

## SMTP y Calculadora Solar

Cuando un cliente usa la calculadora solar y deja sus datos, se genera un pre-estudio que se envia a su correo. Si el SMTP esta configurado, ese correo llegara con el dominio de la empresa.

## Automatizaciones

Los webhooks y los flujos se configuran en **Configuracion > Automatizaciones**. La pestaña «Webhooks y API» tiene los webhooks y las claves de API; si HubSpot u Odoo estan conectados, cada uno tiene ademas su pestaña con sus flujos. Desde ahi se puede lanzar un webhook a mano para probarlo.

---

> **Para ampliar informacion, busca en los PDFs adjuntos:**
> - `Configuracion (2).pdf` - Video "Conoce todas las configuraciones de tu perfil de usuario" con detalle de como configurar Datadis (usuario/contrasena), SMTP personalizado (datos del proveedor web), estudios predeterminados (precios, perdidas, impuestos, ratio, margen, excedentes, distancia paneles, parametros optimizacion, panel/kit por defecto, subvenciones), tema (logo y colores), notificaciones (campanita y/o email), y automatizaciones (webhooks)


