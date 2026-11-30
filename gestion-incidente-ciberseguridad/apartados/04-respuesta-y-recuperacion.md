[← 3. Investigación y análisis](03-investigacion-y-analisis.md) · [Índice](../README.md#índice) · [5. Notificación y organismos de respuesta →](05-notificacion-y-organismos-de-respuesta.md)

# 4. Respuesta y recuperación

## 4.1 Principios de actuación

1.  **Contener antes de limpiar**, pero **sin destruir evidencias**.

2.  No alertar innecesariamente al atacante: las acciones de contención críticas se coordinan.

3.  Usar un **canal de comunicación alternativo** (teléfono, mensajería segura) por si el correo está comprometido.

4.  Cada decisión se registra en la ficha del incidente con su justificación y hora.

5.  La recuperación solo comienza cuando la amenaza está erradicada y las credenciales rotadas.

## 4.2 Procedimiento de actuación

| Fase                                    | Acciones                                                                                                                                                                                                                                                                                           | Responsable                     | Tiempo objetivo     |
|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|---------------------|
| **0. Activación**                       | Declarar el incidente, activar el equipo de respuesta, abrir la ficha, designar coordinador y canal alternativo                                                                                                                                                                                    | Resp. de ciberseguridad         | 0 a 15 min          |
| **1. Aislamiento de equipos**           | Aislar el equipo infectado y los de los usuarios que abrieron el adjunto (aislamiento por EDR, desconexión del puerto del switch o del cable/wifi); **no apagar** hasta capturar RAM; mover a VLAN de cuarentena                                                                                   | Administrador de sistemas       | 15 a 60 min         |
| **2. Bloqueo de conexiones maliciosas** | Bloquear IP y dominios en cortafuegos, proxy y DNS; bloquear remitente y dominio en la pasarela de correo; retirar el mensaje de todos los buzones                                                                                                                                                 | Redes / Sistemas                | 15 a 60 min         |
| **3. Revocación de credenciales**       | Restablecer la contraseña de la cuenta afectada y de toda cuenta con sesión en el equipo; cerrar sesiones y revocar tokens; rotar cuentas de servicio, claves API y secretos; si hay compromiso del dominio, restablecer dos veces la cuenta krbtgt; revocar certificados de equipos comprometidos | Sistemas / Seguridad            | 1 a 4 h             |
| **4. Eliminación de la amenaza**        | Localizar persistencia (claves Run, tareas programadas, servicios, WMI); **reinstalar desde imagen limpia** los equipos comprometidos (preferible a limpiar); buscar los IOC en toda la red                                                                                                        | Analista forense / Sistemas     | 4 a 24 h            |
| **5. Recuperación**                     | Restaurar desde copias verificadas anteriores a la intrusión, en red limpia, por orden de criticidad; validar integridad de datos; reconexión gradual con monitorización reforzada                                                                                                                 | Sistemas / Dirección de negocio | 24 a 72 h           |
| **6. Cierre y mejora**                  | Informe final, reunión de lecciones aprendidas y plan de medidas                                                                                                                                                                                                                                   | Resp. de ciberseguridad         | Dentro de 2 semanas |

**Medidas para evitar nuevos incidentes (plan de acción):**

| Plazo                    | Medida                                                                                                                                           |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Inmediato                | MFA en todo el correo y acceso remoto; SPF, DKIM y DMARC con política de rechazo; bloqueo de macros desde Internet; botón de reporte de phishing |
| Corto plazo (1-3 meses)  | Despliegue de EDR; revisión de permisos de carpetas compartidas; copias 3-2-1 con una copia inmutable; formación y primer simulacro de phishing  |
| Medio plazo (3-12 meses) | Segmentación de red; SIEM con alertas; parcheo gestionado; procedimiento formal de respuesta a incidentes aprobado por la dirección              |
| Largo plazo              | Análisis de riesgos periódico (MAGERIT), pruebas de intrusión, adecuación al Esquema Nacional de Seguridad o ISO 27001                           |

## 4.3 Pruebas prácticas de respuesta (laboratorio)

**Prueba 4.3.1: aislamiento del equipo.** Desconecto el adaptador de red de VM-WIN-01 (desde el gestor de la VM o con PowerShell) y compruebo que ya no hay conectividad.

![Captura 4.3-respuesta-01](../capturas/04-respuesta/4.3-respuesta-01.png)

![Captura 4.3-respuesta-02](../capturas/04-respuesta/4.3-respuesta-02.png)

**Prueba 4.3.2: bloqueo de una IP maliciosa.**

![Captura 4.3-respuesta-03](../capturas/04-respuesta/4.3-respuesta-03.png)

**Prueba 4.3.3: revocación de credenciales.**

![Captura 4.3-respuesta-04](../capturas/04-respuesta/4.3-respuesta-04.png)

**Prueba 4.3.4: detección y eliminación de persistencia.** La persistencia es el mecanismo con el que un malware consigue volver a ejecutarse tras un reinicio o un cierre de sesión. Para simularla creo una tarea programada inofensiva (PruebaPersistencia) que se ejecuta al iniciar sesión, y a continuación la localizo con Autoruns, la herramienta de Sysinternals que lista todo lo que se inicia automáticamente en Windows.

![Captura 4.3-respuesta-05](../capturas/04-respuesta/4.3-respuesta-05.png)

Autoruns muestra la tarea \PruebaPersistencia en la pestaña *Scheduled Tasks*. Para localizarla, hay que desactivar los filtros que ocultan las entradas de Microsoft y usar el filtro rápido, ya que en un equipo real hay decenas de tareas legítimas.

![Captura 4.3-respuesta-06](../capturas/04-respuesta/4.3-respuesta-06.png)

Elimino la tarea con schtasks /delete y compruebo con schtasks /query que ya no existe, de modo que el equipo no volvería a ejecutar el código tras un reinicio. En un incidente real, este paso se hace **después** de capturar las evidencias (la propia tarea es una evidencia) y habría que buscar otros mecanismos de persistencia: claves *Run* del registro, servicios, suscripciones WMI o accesos directos en la carpeta de inicio. Por eso se prefiere reinstalar el equipo desde una imagen limpia en lugar de limpiarlo manualmente, ya que no se puede garantizar haber encontrado todas las puertas traseras.

![Captura 4.3-respuesta-07](../capturas/04-respuesta/4.3-respuesta-07.png)

![Captura 4.3-respuesta-08](../capturas/04-respuesta/4.3-respuesta-08.png)

## 4.4 Aplicación de los principios de ciberresiliencia

La ciberresiliencia es la capacidad de una organización para seguir cumpliendo su misión aunque sufra un ciberataque. Se articula en cuatro principios, coherentes con NIST SP 800-160 (anticipar, resistir, recuperar y adaptar).

| Principio        | Qué significa                                             | Qué habría evitado o reducido en este caso                | Medidas que aplicaría                                                                                                                                                      |
|------------------|-----------------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Anticipación** | Prever amenazas y estar preparado antes de que ocurran    | La sorpresa y la improvisación por no tener procedimiento | Análisis de riesgos, inventario de activos, procedimiento y roles de respuesta, inteligencia de amenazas (avisos de INCIBE-CERT y CCN-CERT), simulacros y *threat hunting* |
| **Resistencia**  | Impedir o limitar que el ataque tenga éxito y se propague | La ejecución del malware y el movimiento lateral          | Filtrado de correo, MFA, mínimo privilegio, EDR, segmentación, parcheo, cifrado de datos y bloqueo de macros                                                               |
| **Recuperación** | Restablecer servicios y datos en un tiempo aceptable      | Una parada prolongada o la pérdida de datos               | Plan de continuidad y recuperación con RTO y RPO definidos, copias 3-2-1 probadas e inmutables, orden de restauración por criticidad                                       |
| **Evolución**    | Aprender del incidente y adaptarse                        | Que el mismo ataque funcione dos veces                    | Lecciones aprendidas, actualización del procedimiento, nuevas reglas de detección con los IOC, formación reforzada y métricas de mejora                                    |

## 4.5 Lecciones aprendidas

En las dos semanas posteriores al cierre se celebra una reunión sin búsqueda de culpables con las preguntas: ¿qué pasó?, ¿qué funcionó y qué no?, ¿cuánto tardamos en detectar, contener y recuperar?, ¿qué información nos faltó? y ¿qué cambiamos? Se miden el tiempo de detección (MTTD), el de respuesta (MTTR) y el número de equipos afectados, y se actualizan procedimientos, reglas de detección y formación.

---
[← 3. Investigación y análisis](03-investigacion-y-analisis.md) · [Índice](../README.md#índice) · [5. Notificación y organismos de respuesta →](05-notificacion-y-organismos-de-respuesta.md)
