[Perfil](../README.md) · **Español** · [English](soc.en.md)

# SOC · Fallos de SSH seguidos de un acceso exitoso

**Ejercicio simulado** · Eventos simplificados de autenticación de un servidor Linux. Horarios en UTC.

```text
14:02:01Z  lab-01  sshd[421]  Failed password for ops from 192.0.2.14 port 51001 ssh2
14:02:08Z  lab-01  sshd[428]  Failed password for ops from 192.0.2.14 port 51002 ssh2
14:02:32Z  lab-01  sshd[437]  Accepted publickey for ops from 192.0.2.14 port 51003 ssh2
```

## Qué indica la alerta

Fallaron dos intentos con contraseña. A los 31 segundos del primero, el servidor aceptó una clave pública para la misma cuenta desde la misma IP. Cambió el método de autenticación. Estos eventos no demuestran que alguien haya adivinado la contraseña.

Varias personas podrían compartir esa IP de salida a través de una VPN. Con este extracto todavía no puedo identificar a quien inició sesión.

## Qué verificaría

| Pregunta | Evidencia que buscaría |
| --- | --- |
| ¿Era un origen habitual? | Registros de sesiones VPN, dispositivo asignado y horarios habituales de la cuenta. |
| ¿La clave estaba autorizada? | Huella de la clave en el evento completo, si se registró, comparada con el inventario vigente en ese momento. |
| ¿Qué ocurrió después? | Actividad de la sesión, cambios de privilegios y alertas relacionadas en Wazuh, tanto en este servidor como en otros equipos. |

## Decisión

Escalaría de inmediato si el titular desconoce el acceso, la clave es desconocida o aparece actividad privilegiada inesperada. Preservaría los eventos originales y documentaría la secuencia, los activos afectados y las preguntas pendientes. Seguiría el procedimiento de contención autorizado.

Si registros independientes confirman que la sesión estaba autorizada, documentaría las coincidencias e investigaría por separado los intentos fallidos antes de cerrar la alerta.
