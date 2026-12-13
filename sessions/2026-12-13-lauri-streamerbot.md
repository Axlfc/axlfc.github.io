# Sesión remota con Lauri · domingo 13 de diciembre de 2026

**Objetivo:** dejar las alertas revisadas y un ensayo privado de BoinaBot reproducible, sin que Lauri tenga que copiar y pegar scripts acción por acción. El motor de reproducción de voz quedó instalado en la sesión anterior; hoy comprobamos que funciona, no lo reinstalamos por defecto.

**Alcance de hoy:** fuera de directo. No activar mensajes públicos, locución ni alertas nuevas en Kick. No registrar cuentas, claves, ubicaciones privadas ni conversaciones en este repositorio.

## 1. Arrancar el remoto y guardar un punto de vuelta · 10 min

- [ ] Lauri confirma que está fuera de directo y da acceso al remoto. Comprobar si OBS y Streamer.bot están abiertos. No cambiar conexiones globales ni iniciar una emisión.
- [ ] Apuntar en privado la versión de Streamer.bot, el motor de voz realmente instalado, la voz configurada y qué alertas/scripts fallan. Distinguir script integrado en una acción de archivo externo.
- [ ] Localizar y conservar **en su PC** la [copia de seguridad de Streamer.bot](https://docs.streamer.bot/guide/core/backup). Hacer una copia de los scripts externos que se vayan a tocar. No subir el backup completo a Git.
- [ ] Abrir la escena de prueba en OBS. Probar una frase neutra por auriculares con el motor instalado. Si no suena, revisar salida y dispositivo antes de editar las alertas.

## 2. Un solo export para partir de la configuración real · 10 min

- [ ] En Streamer.bot, abrir **Export**. Añadir solo las alertas afectadas y las acciones con scripts que se actualizarán mediante **Add to Export**. Revisar la cola, los comandos y las acciones de las que dependan.
- [ ] Usar **Export to File** una sola vez. Si hay scripts o medios externos, reunir solo los necesarios en una carpeta aparte. No compartir credenciales, webhooks privados ni volcados de datos de usuarios. Revisar el export antes de compartirlo.
- [ ] Anotar el punto de partida: qué alerta falla, qué debería hacer y qué observamos en el historial de acciones.

## 3. Preparar e importar el paquete de ensayo · 20–30 min

- [ ] Preparar un grupo separado, `BoinaBot Ensayo`, a partir del export. Mantener las acciones antiguas intactas. El ensayo solo tendrá disparadores de prueba, sin envío a Kick ni locución en la mezcla del directo.
- [ ] Incluir el C# integrado en el export. Los archivos externos van juntos en una carpeta versionada; el objetivo es que Streamer.bot llame a una acción fija y que futuras revisiones del script o el repertorio se instalen actualizando esa carpeta. No dar por hecho que ya existe ese puente: si no está, aislar su preparación y no parar las pruebas de alertas.
- [ ] En **Import**, arrastrar el archivo de ensayo, revisar la lista y desmarcar **Overwrite** donde haya coincidencias. Streamer.bot puede sobrescribir por defecto; si hay dudas, importar primero en una instancia de prueba sin conectar la cuenta de producción. [Guía de importación y exportación](https://docs.streamer.bot/guide/core/import-export).
- [ ] Revisar una vez las rutas externas, el dispositivo de audio de prueba y las fuentes de OBS en ese equipo. Las fuentes que coinciden por nombre se pueden recuperar al importar, pero comprobarlas en la interfaz.

## 4. Pruebas a la vista de Lauri · 15–20 min

| Prueba | Cuenta como OK cuando… |
|---|---|
| Lanzar una alerta de ensayo manualmente | Se ve en la escena correcta y suena **una sola vez**. La acción aparece una vez en el historial. |
| Lanzar el script de voz actualizado | Se oye por auriculares con el motor ya instalado; si falla, queda un error visible y no hay salida pública. |
| «Dar paso» | Se prepara una intervención en el registro privado, sin publicar en Kick. |
| «Ahora no» o Lauri remata primero | Se descarta la intervención pendiente. No aparece luego un remate tardío. Si todavía no hay detección de voz, probar esta cancelación con el botón; no registrar la detección automática como aprobada. |
| Voz de Lauri con juego sonando, si ella da permiso | La voz se distingue y el juego no llega por el micrófono. Si se ensaya imagen, solo la ventana del juego, no el escritorio. Mi retorno no vuelve a mi propia entrada. |

Si no hay tiempo, la prioridad de hoy es **alerta sin duplicado + motor de voz probado + paquete importable**. La captura de juego en vivo, la detección automática de turnos y el envío público quedan para una segunda sesión si aún no están verificados.

## 5. Cierre y vuelta atrás · 10 min

- [ ] Registrar en privado qué se probó, qué pasó y qué quedó bloqueado. Guardar la revisión del paquete de ensayo junto a los archivos externos, sin secretos.
- [ ] Dejar el grupo de ensayo desactivado o aislado al acabar. Las acciones de producción se quedan como estaban. Si algo falla, desactivar primero el grupo de ensayo; si se alteró una acción existente, restaurar la copia con Streamer.bot cerrado y repetir una prueba de control.
- [ ] No activar la integración en directo hasta revisar con Lauri qué acciones se sustituyen, con qué cuenta se enviaría y cómo se silencia todo al instante.

**Resultado de sesión:** por completar tras el remoto. No se presupone que ninguna de las pruebas haya pasado.
