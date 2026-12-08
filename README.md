# asistente-filtros-n8n
Proyecto de automatizacion con agente de IA para consultas de stock y precios de filtros
Asistente de Filtros - n8n

Descripción del proyecto

Este proyecto consiste en el desarrollo de un asistente comercial basado en Inteligencia Artificial, diseñado para responder consultas de clientes sobre disponibilidad, códigos, tipos y precios de filtros.

El asistente permite automatizar consultas frecuentes y brindar información actualizada a partir de un inventario almacenado en Google Sheets.

Objetivo

Facilitar la atención al cliente, reducir el tiempo destinado a consultas repetitivas y mejorar el acceso a la información comercial del negocio.

Tecnologías utilizadas

* n8n: plataforma de automatización utilizada para construir el workflow.
* Google Gemini: modelo de Inteligencia Artificial utilizado por el agente.
* Google Sheets: fuente de información para consultar el inventario de filtros.
* Gmail: herramienta utilizada para registrar y enviar los resultados de las ejecuciones.

Funcionamiento

1. El cliente realiza una consulta mediante el chat.
2. El agente de IA interpreta la solicitud.
3. Cuando la consulta está relacionada con filtros, utiliza Google Sheets para buscar información en el inventario.
4. Recupera los datos disponibles: código, tipo de filtro, precio y cantidad en stock.
5. Genera una respuesta clara y cordial para el cliente.
6. Gmail recibe un reporte con el resultado de la ejecución y la fecha correspondiente.

Alcance y limitaciones

* El asistente informa únicamente datos registrados en el inventario.
* No inventa códigos, precios ni cantidades.
* No confirma compras, pagos ni reservas.
* Si no encuentra un producto o no puede consultar el inventario, informa la situación al cliente.

Archivos del proyecto

* checkpoint1_nahuel_wendel.json: workflow exportado desde n8n correspondiente a la primera preentrega.
