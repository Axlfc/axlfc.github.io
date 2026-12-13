# Sesión remota con Lauri · domingo 13 de diciembre de 2026

**Duración: 60 min · fuera de directo · sin emisión ni mensajes nuevos en Kick.** Objetivo: arreglar una alerta representativa, verificar la voz que ya está instalada y demostrar que BoinaBot puede quedarse callado y respetar el turno de Lauri. No vamos a dedicar la sesión a pegar scripts uno a uno.

## Punto de partida y evidencia

| Pieza | Lo que sabemos | Lo que queda por verificar |
|---|---|---|
| Voz en el PC de Lauri | El motor de reproducción quedó instalado en la sesión anterior, según lo indicado. | Motor/voz seleccionados, salida real por auriculares y compatibilidad con la acción de Streamer.bot. No reinstalar por defecto. |
| Alertas y scripts | Streamer.bot tiene alertas y scripts a medio configurar. | Qué alertas fallan, si hay disparadores duplicados y dónde están los archivos externos. El export selectivo de la cabina es la fuente de verdad. |
| Repertorio y selector antiguo | El repo mantiene 450 frases. El selector histórico puede caer en el grupo entero cuando recibe «hola», y tratar «gracias» como IA por subcadena. [Revisión frase a frase](https://github.com/axljuega/axljuega.github.io/blob/964c91d95810810287d4bce0ca9ed106261ea0b2/docs/boinabot/revision-frase-a-frase-v3.csv). | No asumimos que la versión instalada de la acción sea idéntica a la publicada. |
| Selector de ensayo | El [C# de la rama de ensayo](https://github.com/axljuega/axljuega.github.io/blob/92ff389863ed7579be9328e99810563026721c6b/streamerbot/boinacoin/commands/cmd_mention.cs) compila y pasa [27 comprobaciones en GitHub Actions](https://github.com/axljuega/axljuega.github.io/actions/runs/49123671472/job/151110460355), contra un adaptador simulado. No envía a Kick, no reproduce voz y no cambia saldos ni moderación. | Compilación en el Streamer.bot instalado, disparadores de la copia y que todos los botones usen la misma instancia de la acción. El [piloto v4](https://github.com/axljuega/axljuega.github.io/blob/964c91d95810810287d4bce0ca9ed106261ea0b2/data/editorial/boinabot_piloto_v4.json) es un catálogo candidato: la acción de ensayo solo registra una bienvenida, no carga las doce frases. |
| Modelo local (opcional) | En una prueba aislada en Raspberry Pi 5, Qwen3.5-2B devolvió texto sin razonamiento visible en 5/5 peticiones tras desactivar el razonamiento en la configuración del modelo. Los tiempos fueron 1,43–2,18 s sin voz; los remates libres no convencieron. En una escena posterior eligió un ID válido de un repertorio cerrado. | Repetibilidad con escenas nuevas, calidad de la selección y veto durante la espera. No está conectado a Streamer.bot ni es necesario para la sesión. |

## Agenda de una hora

### 00–10 · Abrir el remoto, respaldo y línea base

- [ ] Lauri confirma que está fuera de directo, da acceso al remoto y elige una alerta representativa. No iniciar transmisión ni conectar otra cuenta.
- [ ] Anotar **en privado** la versión de Streamer.bot, el motor y voz instalados, el dispositivo de salida y la alerta con su comportamiento esperado. Comprobar si el script es C# integrado o llama a un archivo externo.
- [ ] Localizar y conservar **en su PC** la [copia de seguridad de Streamer.bot](https://docs.streamer.bot/guide/core/backup). Copiar solo los scripts externos que vayan a cambiar. El backup completo no se sube ni se comparte.
- [ ] Abrir una escena de prueba en OBS. Reproducir una frase neutra por auriculares con el motor ya instalado; si es posible, comprobar que el medidor de la salida de emisión no se mueve.

### 10–20 · Un export, no una colección de copy/pastes

- [ ] En Streamer.bot: **Export → Add to Export** para la alerta elegida, las acciones afectadas y sus dependencias necesarias; terminar con **Export to File**.
- [ ] Si usa archivos externos, inventariar cuáles faltan y reunir solo los necesarios en una carpeta de trabajo. Revisar que el export no contenga tokens, webhooks privados ni datos innecesarios de usuarios.
- [ ] Fijar una línea base de la alerta: un disparo manual, número de ejecuciones en Action History, escena/fuente y número de sonidos. Si no está claro el disparador correcto, no sustituir acciones en bloque.
- [ ] **Corte a minuto 20:** si la voz aún no sale, apuntar el síntoma y seguir con prueba visual de alertas y ensayo de BoinaBot por texto; no consumir la hora reinstalando.

### 20–35 · Una alerta, una ejecución y un sonido

- [ ] Duplicar la alerta en un grupo de ensayo, sin su disparador público. Usar ejecución manual o un atajo de prueba; no tener dos acciones activas para el mismo evento.
- [ ] Confirmar que la copia apunta a la escena, fuente y salida de audio previstas. Si se importa un paquete, revisar la lista y quitar **Overwrite** donde coincida un nombre: el [importador de Streamer.bot](https://docs.streamer.bot/guide/core/import-export) puede sobrescribir por defecto.
- [ ] Lanzar dos veces, en ejecuciones separadas. Aceptación: **cada disparo deja una ejecución, un efecto visual y un sonido**. Si hay dos sonidos, verificar primero si hay dos acciones o si OBS y el motor están reproduciendo la misma alerta. No sustituir la acción original si no se explica el duplicado.

### 35–50 · Prueba del selector y de los botones

Usar los [pasos de ensayo de la rama](https://github.com/axljuega/axljuega.github.io/blob/92ff389863ed7579be9328e99810563026721c6b/streamerbot/boinacoin/rehearsal/README.md). Dejar intacta la acción en producción. Quitar de la **copia** las subacciones de envío, audio y modificaciones. Si el entorno no está listo a tiempo, hacer la demostración con el simulador local por texto y marcar «Streamer.bot real: no probado».

- [ ] Cargar `cmd_mention.cs` en la copia y usar la validación del editor de Streamer.bot. Si da error, copiar solo el texto de diagnóstico sin datos sensibles; no editar la acción de producción.
- [ ] Configurar **Dar paso**, **Ahora no**, **Ya respondido** y, si conviene, **Reiniciar ensayo**. Son llamadas locales a la **misma acción** con argumento `boina_control` = `paso`, `ahora_no`, `ya_respondido` o `reset`. No incluir `message` en esas llamadas y no exponer `boina_control` al chat. El botón de veto debe borrar la espera, no posponerla.
- [ ] Probar la recepción con una entrada controlada o un evento de prueba. Si se usa un trigger de chat general, solo en una instancia de ensayo aislada y con autorización. No enviar mensajes a Kick para generar la prueba.
- [ ] Buscar `[BoinaBot ensayo]` en el registro privado. **HABLAR significa texto en el registro, no una locución ni un mensaje publicado.**

| Secuencia | Resultado que aceptamos |
|---|---|
| `hola` nuevo → Dar paso antes de 8 s | `ESPERAR` → `HABLAR` una sola vez en el log. El mismo usuario no recibe otra bienvenida en el ensayo. |
| Otro saludo → Ahora no → Dar paso | Saludo descartado. El paso posterior no lo recupera. |
| Otro saludo → Lauri responde → Ya respondido → Dar paso | Nada del bot. Lauri conserva el cierre. |
| `gracias`, mención sola o saludo con una pregunta | Sin bienvenida automática ni sorteo. La pregunta no la intercepta este piloto. |
| Dar paso tras 8 s o más | `PASAR`; la frase no aparece tarde. |

**Prioridad del remoto:** comprobar en la cabina real el veto (dar paso después de «Ahora no» no rescata el saludo), el silencio cuando Lauri ya respondió y una sola salida completa si se concede el turno. Si queda tiempo, leer tres candidatas del repertorio en voz alta: una bienvenida, un remate y una salida neutra. Esta lectura no implica que las tres estén integradas en la acción.

### 50–60 · Cerrar, dejar un solo paquete y decidir el siguiente paso

- [ ] Registrar en privado: **prueba · esperado · observado · OK/FALLO/no probado · siguiente acción**. Para una alerta, anotar también el número de reproducciones.
- [ ] Agrupar en un solo export del ensayo lo ya probado y una carpeta para scripts/medios externos si aplica. No anunciar un import final si no se ha creado ni verificado.
- [ ] Desactivar la copia de ensayo y dejar OBS, producción y conexiones como estaban. Si algo falla, desactivar primero la copia; si se cambió una acción existente por error, restaurar la copia local con Streamer.bot cerrado y repetir una prueba de control.
- [ ] Solo en una sesión posterior, y tras aprobar el ensayo, decidir qué sustituir en producción y quién puede abrir o cerrar la salida pública. **No se aprueba con CI verde por sí solo.**

## Opcional: repetir el ensayo de la Pi, fuera de la cabina

Ollama no entra en el plan de hoy: la descarga de Qwen3 1.7B en Pepino no se completó. No instalar nada en el PC de Lauri, no conectar VPN y no abrir puertos. Si sobra tiempo, la prueba de la Pi se repite aparte por su API local, sin micrófono, vídeo ni conexión a Kick.

- **Lo observado:** en la escena ficticia del pozo, con permiso para intervenir, la Pi eligió «Servicio exprés. Solo bajada» de tres opciones en menos de 2 s. El saludo local y el silencio cuando el chat ya había rematado los decidió el guion sin consultar a la Pi. No es una prueba de integración ni demuestra que el modelo sepa cuándo callarse.
- **Siguiente ensayo:** dar a la Pi solo dos o tres IDs preaprobados por escena y la opción `PASAR`. Probar una escena nueva con un buen remate y otra con permiso pero sin opciones que aporten. Un ID fuera de lista, una salida vacía o más de 2 s no se publica. No hacer reintentos para el mismo turno.

## Antes de conectar Kick en otra sesión

1. **Streamer.bot conserva el turno.** No consultar al modelo si Lauri está hablando, hay veto o el chat ya remató. Volver a comprobar el turno justo antes de emitir: un veto durante la espera cancela tanto la propuesta como la reserva.
2. **Solo frases completas y revisadas.** La Pi devuelve un ID, nunca la frase pública. Streamer.bot toma el texto íntegro del repertorio y lo envía una sola vez. Si hay voz, preparar el audio completo antes de reproducir. No transmitir por fragmentos, aprovechar texto parcial ni improvisar en directo.
3. **La duda baja el tono, no obliga a hablar.** Con turno vigente, una salida inválida o tardía permite una frase neutra del contexto; por ejemplo, «Vale, seguimos con la partida» si Lauri ha dado paso para retomarla. Si no encaja, cambió el tema, Lauri retomó la palabra o el chat ya cerró la broma, silencio. Un `PASAR` explícito nunca activa la reserva.

**Pendiente de verificar antes de publicar:** veto durante la espera de la Pi, respuesta vacía o tardía, un solo mensaje completo y audio completo si se habilita. Durante la sesión de hoy toda decisión del selector va al registro privado.

**Fin de sesión esperado:** backup conservado, un export real, una alerta única o su bloqueo reproducido, y evidencia de que «Ahora no» funciona. **Resultados de la cabina: pendientes, no se presupone que hayan pasado.**
