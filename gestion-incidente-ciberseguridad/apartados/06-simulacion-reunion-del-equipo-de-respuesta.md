[← 5. Notificación y organismos de respuesta](05-notificacion-y-organismos-de-respuesta.md) · [Índice](../README.md#índice) · [7. Herramientas utilizadas y resultados obtenidos →](07-herramientas-utilizadas-y-resultados-obtenidos.md)

# 6. Simulación: reunión del equipo de respuesta

## 6.1 Preparación

**Objetivo:** practicar la toma de decisiones del equipo de respuesta ante nuevas circunstancias, justificando cada decisión. **Duración:** 30 minutos. **Formato:** reunión del comité de incidentes con un facilitador que introduce cuatro novedades.

| Rol                                             | Responsabilidad en la reunión                 |
|-------------------------------------------------|-----------------------------------------------|
| **Responsable de ciberseguridad (coordinador)** | Dirige la reunión y propone decisiones        |
| Analista forense                                | Evidencias, análisis de malware y alcance     |
| Administrador de sistemas                       | Aislamiento, restauración, credenciales       |
| Responsable de redes                            | Bloqueos, tráfico, segmentación               |
| Delegado de Protección de Datos (DPD)           | Impacto en datos personales y plazos legales  |
| Director general                                | Decisiones de negocio y aceptación de riesgos |
| Asesoría jurídica                               | Obligaciones legales y denuncia               |
| Comunicación / RRHH                             | Mensajes internos y externos                  |

## 6.2 Apertura de la reunión (situación inicial)

**Coordinador:** Buenos días. Estado actual: un equipo comprometido y aislado, bloqueo de la IP 203.0.113.45 en el cortafuegos, correo retirado de los buzones, evidencias capturadas y gravedad Alta. Objetivos de hoy: acotar el alcance, confirmar si salieron datos y preparar la recuperación.

## 6.3 Novedad 1: se descubre otro equipo infectado

**Analista forense:** Hemos encontrado el mismo ejecutable y la misma conexión a 203.0.113.45 en otro equipo del departamento de Administración.

**Administrador de sistemas:** Ese usuario inició sesión en el servidor de ficheros ayer por la tarde.

**Coordinador:** Entonces el incidente se ha extendido. Decisión: ampliamos el alcance a *toda la red*.

| Decisión                                                                                                 | Justificación                                                    |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Aislar el segundo equipo (sin apagarlo) y capturar su RAM                                                | Contener la propagación sin perder evidencias volátiles          |
| Buscar los IOC (hash, IP, dominio, tarea o clave de persistencia) en todos los equipos mediante EDR/SIEM | Si ha habido dos, puede haber más: hay que medir el alcance real |
| Revisar los inicios de sesión de ese usuario (4624) y los accesos al servidor (5140/5145)                | Detectar movimiento lateral y credenciales usadas                |
| Restablecer las credenciales de ese usuario y de las cuentas que usaron esos equipos                     | Evitar que el atacante vuelva a entrar con las mismas cuentas    |
| Reinstalar ambos equipos desde imagen limpia                                                             | Garantiza eliminar la persistencia                               |

## 6.4 Novedad 2: indicios de extracción de información

**Responsable de redes:** El cortafuegos muestra unos 4 GB enviados a 203.0.113.45 por el puerto 443 durante la noche, desde el servidor de ficheros.

**DPD:** Esa carpeta contiene ficheros de clientes con DNI, dirección y datos de contacto.

**Coordinador:** Asumimos que hay exfiltración hasta que se demuestre lo contrario. **La gravedad pasa a CRÍTICA.**

| Decisión                                                                                                            | Justificación                                                              |
|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Registrar la hora en que existe constancia razonable de la brecha y **arrancar el reloj de las 72 h**               | El plazo del art. 33 RGPD depende de ese momento y debe poder justificarse |
| Preparar la **notificación inicial a la AEPD por fases**                                                            | No se puede esperar a tener todo el análisis si el plazo corre             |
| Determinar categorías y número de afectados a partir de los accesos a ficheros (5145) y los registros de la carpeta | Es contenido obligatorio de la notificación                                |
| Evaluar la comunicación a los clientes (riesgo alto: DNI y datos de contacto permiten suplantación y fraude)        | Art. 34 RGPD                                                               |
| Notificar a INCIBE-CERT y valorar la denuncia policial                                                              | Apoyo técnico y posible delito                                             |
| No contactar con el atacante ni borrar nada                                                                         | Preservar evidencias y evitar represalias                                  |

## 6.5 Novedad 3: el atacante mantiene acceso a la infraestructura

**Analista forense:** Sigue habiendo balizas cada 60 segundos desde otro servidor y hemos detectado una cuenta de administrador de dominio creada hace dos días que nadie reconoce.

**Administrador de sistemas:** Si bloqueamos ahora solo la IP, puede cambiar de infraestructura.

**Coordinador:** Tenemos dos opciones: vigilar para conocer más o expulsarle ya. Como hay datos personales saliendo y una cuenta privilegiada, **la opción es expulsión coordinada y simultánea**.

| Decisión                                                                                                                                                                                                                       | Justificación                                                   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Dedicar unas horas a enumerar toda la persistencia y las cuentas (usuarios nuevos, tareas, servicios, GPO, claves)                                                                                                             | Si se expulsa a medias, el atacante conserva una puerta trasera |
| Ejecutar a la vez: bloqueo de C2 en cortafuegos y DNS, desactivación de la cuenta falsa, restablecimiento de credenciales privilegiadas (incluido doble reset de krbtgt), eliminación de persistencia y aislamiento de equipos | La acción simultánea no da tiempo a reaccionar                  |
| Cortar de inmediato la salida a Internet del servidor de ficheros                                                                                                                                                              | Frena la fuga mientras se prepara la expulsión                  |
| Verificar que las copias de seguridad están fuera de línea y limpias                                                                                                                                                           | Preparados por si el atacante reacciona con ransomware          |
| Solicitar apoyo externo (INCIBE-CERT o un equipo DFIR contratado)                                                                                                                                                              | El caso supera los medios internos                              |


## 6.6 Novedad 4: la dirección solicita recuperar los servicios inmediatamente

**Director general:** Llevamos un día parados y estamos perdiendo ventas. Necesito todo funcionando esta tarde.

**Coordinador:** Entiendo la presión. Si restauramos ahora sin haber echado al atacante ni rotado las credenciales, reinfectaremos los sistemas, ampliaremos la brecha y aumentaremos la responsabilidad legal. Propongo una **recuperación escalonada**, empezando por lo que más afecta al negocio.

| Decisión                                                                                                                                                 | Justificación                                                 |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| **No restaurar todo a la vez.** Recuperar primero los servicios críticos (facturación, atención al cliente) en un segmento limpio                        | Prioriza el negocio y reduce el riesgo                        |
| Fijar **criterios de entrada** para restaurar: amenaza erradicada, credenciales rotadas, IOC bloqueados, imagen limpia y monitorización reforzada activa | Evita reinfección                                             |
| Restaurar desde copias **anteriores a la primera intrusión** y validar su integridad                                                                     | Una copia posterior podría contener el malware                |
| Ofrecer **soluciones temporales** (procesos manuales, servicio degradado) mientras tanto                                                                 | Reduce la pérdida sin asumir riesgos                          |
| Si la dirección exige un plazo más corto, se deja por escrito la **aceptación del riesgo**                                                               | La decisión final es de negocio, pero informada y documentada |
| Mantener la monitorización reforzada durante 30 días tras la reconexión                                                                                  | Detecta una recuperación fallida pronto                       |

**Director general:** De acuerdo con la recuperación escalonada. ¿Cuándo tendremos los servicios críticos?

**Coordinador:** Si se cumplen los criterios de entrada, los servicios críticos pueden volver en 12 a 24 horas. Os informaré cada cuatro horas.

## 6.7 Cierre y plan de acción

| Acción                               | Responsable                        | Plazo                          |
|--------------------------------------|------------------------------------|--------------------------------|
| Expulsión coordinada del atacante    | Admin. de sistemas / Redes         | Hoy, tras la enumeración       |
| Notificación inicial a la AEPD       | DPD                                | Antes de las 72 h              |
| Comunicación a clientes              | DPD / Comunicación                 | Tras valorar el riesgo         |
| Aviso a INCIBE-CERT y denuncia       | Resp. de ciberseguridad / Jurídica | Hoy                            |
| Recuperación escalonada              | Admin. de sistemas                 | 12 a 24 h tras la erradicación |
| Informe final y lecciones aprendidas | Resp. de ciberseguridad            | 2 semanas                      |

---
[← 5. Notificación y organismos de respuesta](05-notificacion-y-organismos-de-respuesta.md) · [Índice](../README.md#índice) · [7. Herramientas utilizadas y resultados obtenidos →](07-herramientas-utilizadas-y-resultados-obtenidos.md)
