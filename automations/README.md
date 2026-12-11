# Automatizaciones

Acá se versionan los flujos de n8n de NomadJano: los que usa la propia web (por ejemplo, captar los leads del configurador "Tu pack") y los que sirven de plantilla para clientes.

## Cómo guardar un flujo

1. En n8n, abrí el flujo y usá **Download** (o seleccioná todos los nodos y copiá) para obtener el JSON.
2. Guardalo en `automations/n8n/<nombre-del-flujo>.json`, con un nombre corto en minúsculas y guiones.
3. Antes de commitear, revisá que el JSON no tenga credenciales: n8n guarda solo el nombre y el id de la credencial, pero conviene revisar parámetros como headers, tokens o API keys escritas a mano.
4. Agregá una fila a la tabla de abajo.

## Cómo importar un flujo

En n8n: **Workflows → Import from File**, elegí el JSON y volvé a asignar las credenciales en cada nodo que las pida (Google Sheets, Gmail, WhatsApp, etc.).

## Flujos

| Archivo | Qué hace | Dispara | Usado por |
|---|---|---|---|
| _(todavía ninguno)_ | | | |
