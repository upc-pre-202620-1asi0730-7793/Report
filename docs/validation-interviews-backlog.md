# Seguimiento de sugerencias de las entrevistas de validación

Este backlog documental complementa la [matriz de 5.3.2](../README.md#matriz-de-hallazgos-decisiones-estado-y-evidencia). Los identificadores H1–H6 son locales a esta revisión: no sustituyen las User Stories ni su numeración en el Product Backlog de 3.3. La fuente son los resúmenes de las seis entrevistas; los videos y sus minutos exactos todavía deben verificarse.

Todas las entradas están **pendientes de evaluación y priorización por el equipo**, sin responsable, sprint, estimación o fecha de entrega asignados. Los criterios siguientes son propuestas para una futura validación, no pruebas ejecutadas ni cambios de producto autorizados por esta revisión.

| ID | Pendiente derivado del hallazgo | Alcance a evaluar | Criterios propuestos y evidencia que falta |
| :--- | :--- | :--- | :--- |
| H1 | Rutas habituales — Luis Mendoza Miranda. | Frontend y backend: guardado por usuario y reutilización al iniciar, considerando la restricción de un trayecto activo. | Guardar una ruta, recuperarla tras recargar e iniciar sin reescribir sus datos; conservar el cálculo de horarios y validar datos y aislamiento entre usuarios. Adjuntar evidencia del flujo y persistencia si se implementa. |
| H2 | Fotografía en aviso comunitario — Drago Duarte. | Frontend y backend: selección, carga, almacenamiento y consulta de adjuntos; acordar límites de formato/tamaño y tratamiento de imágenes antes de implementar. | Publicar texto, ubicación y foto; comprobar recuperación de la imagen tras recargar y manejo de una carga fallida o archivo no permitido, conforme a los límites acordados. |
| H3 | Confirmación automática por WhatsApp — Marco Antonio Quispe. | Verificación de integración existente: proveedor, destinatario, canal habilitado y despacho automático; evaluar ajustes únicamente si la comprobación revela una brecha. | Con contacto de prueba autorizado y vínculo activo, iniciar un trayecto y comprobar recepción sin intervención en el portal del contacto. Correlacionar evento, cola y proveedor; verificar también el caso sin configuración, que no debe acreditarse como entrega. Un estado interno `DELIVERED` o un HTTP 2xx no bastan para demostrar recepción. |
| H4 | Sonido distintivo de llegada — Juan Gutiérrez. | Frontend: detección de llegada nueva y audio distinguible; acordar activación/silencio y comportamiento ante restricciones de reproducción del navegador. | Con audio habilitado, una llegada nueva genera el sonido acordado una sola vez; recargar alertas antiguas no repite el aviso. Registrar resultado real en navegador, incluido el comportamiento con audio deshabilitado. |
| H5 | Sonido de inicio y demora — Ronald Ramírez. | Frontend: recepción o consulta de alertas nuevas con pestaña abierta, reproducción y prevención de duplicados; considerar infraestructura común con H4. | Con pestaña abierta y audio habilitado, un inicio y una demora nuevos producen el aviso breve sin actualización manual. Alertas antiguas no vuelven a sonar. Acordar y probar la frecuencia/mecanismo de actualización sin darla por existente. |
| H6 | Mapa desplegable en tarjeta — Roberto Carlos Fernández. | Frontend: expansión dentro de la tarjeta y uso de `latestPing`; revisar por separado el botón actual, cuyos parámetros no consume `MapView`. | Expandir/contraer sin salir del monitoreo; mostrar las coordenadas del ping del trabajador seleccionado y su antigüedad; manejar ausencia de ping y varios trabajadores sin mezclar posiciones. No afirmar precisión o seguimiento continuo sin evidencia. |

## Evidencia pendiente de las entrevistas

Para cada H1–H6: comprobar acceso al enlace original, localizar la sugerencia en la grabación y registrar su minuto real. Los tiempos de inicio y duración de las fichas no deben reutilizarse como timestamps del hallazgo. No se requiere inventar datos ni declarar nuevas sesiones de validación.

## Condición de cierre

Una entrada solo podrá declararse resuelta cuando el equipo acuerde la decisión (implementar, verificar lo existente o descartar justificadamente), enlace el cambio correspondiente si lo hay y registre resultados reproducibles de los criterios que haya aprobado. Hasta entonces, la evidencia estática y las limitaciones se mantienen en la matriz de 5.3.2.
