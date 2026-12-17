[Perfil](../README.md) · **Español** · [English](noc.en.md)

# NOC · El portal devuelve HTTP 502

**Ejercicio simulado** · El proxy inverso y la aplicación comparten el mismo entorno de red en un servidor Linux. Los registros resumen las observaciones. 1 de diciembre de 2026, UTC.

```text
09:12:01Z  monitor    GET https://portal.example.test/health  HTTP 502
09:12:01Z  proxy      upstream=127.0.0.1:8080  connect=refused  path=/health
09:12:04Z  app.service  ActiveState=failed
09:12:06Z  host       tcp_listeners_on_8080=0
```

## Diagnóstico inicial

La sonda recibió una respuesta HTTP. El proxy registró un rechazo de conexión al intentar comunicarse con la aplicación local. El estado fallido del servicio y la ausencia de un proceso escuchando en el puerto esperado me llevan a investigar primero la aplicación. Todavía falta determinar por qué falló y qué otras rutas están afectadas.

## Qué revisaría

1. **Alcance.** Compararía la ruta de salud con una página que usen los usuarios, desde la misma sonda y desde una segunda ubicación autorizada. Buscaría cuándo empezaron los errores.
2. **Servicio.** En el servidor, revisaría el puerto esperado y los eventos cercanos al primer fallo. Verificaría que el destino configurado en el proxy coincida con la dirección de escucha de la aplicación.

```bash
systemctl status app.service --no-pager
ss -ltn 'sport = :8080'
journalctl -u app.service --since '2026-12-01 09:07:00 UTC' --until '2026-12-01 09:17:00 UTC' --no-pager
```

3. **Escalamiento.** Si hay usuarios afectados, avisaría al responsable de la aplicación según el procedimiento de incidentes. Adjuntaría hora de inicio, rutas afectadas, último control exitoso y eventos relevantes. Conservaría la evidencia antes de cualquier acción de recuperación autorizada.

## Cómo confirmaría la recuperación

Verificaría que tanto la ruta de salud como una página de uso habitual devuelvan la respuesta esperada a través del proxy. Comprobaría que la tasa de errores vuelva a su nivel habitual y que el servicio se mantenga activo durante varios ciclos de monitoreo.
