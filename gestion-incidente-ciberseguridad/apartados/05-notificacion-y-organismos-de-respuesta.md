[← 4. Respuesta y recuperación](04-respuesta-y-recuperacion.md) · [Índice](../README.md#índice) · [6. Simulación: reunión del equipo de respuesta →](06-simulacion-reunion-del-equipo-de-respuesta.md)

# 5. Notificación y organismos de respuesta

## 5.1 Modelo de comunicación interna del incidente

**Reglas:** informar solo lo necesario a cada público (*need to know*), no especular, usar un **canal alternativo** (teléfono o mensajería segura) mientras el correo pueda estar comprometido, y registrar cada comunicación en la ficha del incidente.

| Destinatario                               | Cuándo                                         | Contenido                                | Canal                   | Responsable              |
|--------------------------------------------|------------------------------------------------|------------------------------------------|-------------------------|--------------------------|
| Dirección / comité de crisis               | Inmediato y después cada 4 h                   | Estado, impacto, decisiones necesarias   | Llamada y reunión       | Resp. de ciberseguridad  |
| Equipo de respuesta                        | Continuo                                       | Tareas, hallazgos, IOC                   | Canal seguro dedicado   | Coordinador              |
| Delegado de Protección de Datos (DPD/DPO)  | En cuanto haya sospecha de datos personales    | Datos y volumen implicados, evidencias   | Llamada y correo seguro | Resp. de ciberseguridad  |
| Asesoría jurídica                          | Al confirmar datos personales o posible delito | Hechos, plazos, obligaciones             | Reunión                 | DPD / Dirección          |
| Usuarios afectados (receptores del correo) | Tras la contención inicial                     | Qué hacer, qué no hacer, a quién avisar  | Llamada y mensaje       | Informática              |
| Toda la plantilla                          | Dentro de las primeras horas                   | Aviso de seguridad y consignas           | Comunicado interno      | Dirección y Comunicación |
| Atención al cliente y comunicación         | Antes de cualquier aviso externo               | Mensajes aprobados, preguntas frecuentes | Reunión                 | Comunicación             |
| Clientes, proveedores y aseguradora        | Según la evaluación del DPD y jurídica         | Hechos, riesgos, medidas, contacto       | Según decisión          | Dirección / DPD          |

**Plantilla A: aviso inicial a la dirección**

> **Asunto:** \[CONFIDENCIAL\] Incidente de seguridad INC-2026-001: activación del equipo de respuesta
>
> **Resumen:** hemos detectado la ejecución de un archivo malicioso recibido por correo (suplantación de RRHH) y conexiones sospechosas hacia el exterior.
>
> **Qué sabemos:** \[equipo(s) afectado(s)\], hora de detección, gravedad provisional ALTA.
>
> **Qué no sabemos todavía:** si se han extraído datos de clientes y si hay más equipos comprometidos.
>
> **Acciones en curso:** aislamiento de equipos, bloqueo de IP y dominios, preservación de evidencias.
>
> **Decisiones que necesito de la Dirección:** autorizar el aislamiento de servicios si es necesario y designar al portavoz.
>
> **Próxima actualización:** \[hora\]. Contacto directo: \[teléfono\].

**Plantilla B: comunicado a toda la plantilla**

> **Asunto:** Aviso de seguridad: correo falso de Recursos Humanos
>
> Estamos gestionando un incidente de seguridad. Si has recibido un correo titulado «Actualización urgente de su nómina», **no lo abras, no lo reenvíes y no lo borres**. Si ya lo abriste o ejecutaste el adjunto, **desconecta el cable de red o el wifi, no apagues el equipo y llama de inmediato a la ext. \[XXXX\]**. No pasa nada por haber hecho clic: lo importante es avisar pronto. No comentes el incidente fuera de la empresa y remite cualquier pregunta externa a \[portavoz\]. Te mantendremos informado.

**Plantilla C: actualización periódica** (estado, acciones realizadas, pendientes, decisiones necesarias y hora de la siguiente actualización) y **Plantilla D: cierre** (resumen, causa raíz, impacto final, medidas adoptadas y fecha de la reunión de lecciones aprendidas).

## 5.2 Cuándo notificar una brecha de datos personales a la AEPD

**Marco legal:** artículos 4.12, 33 y 34 del Reglamento General de Protección de Datos (RGPD) y Ley Orgánica 3/2018 (LOPDGDD). Una violación de la seguridad de los datos personales es cualquier incidente que cause la destrucción, pérdida, alteración o comunicación o acceso no autorizados a datos personales. La extracción de datos de clientes es una brecha de confidencialidad.

**Reglas de decisión:**

1.  ¿Hay una violación de seguridad que afecta a datos personales? Si no hay datos personales implicados, no corresponde notificar a la AEPD (sí registrar el incidente).

2.  ¿Es probable que entrañe un riesgo para los derechos y libertades de las personas? Si es improbable, no se notifica, pero se documenta internamente la brecha y la justificación (art. 33.5).

3.  Si hay riesgo, notificar a la AEPD sin dilación indebida y, de ser posible, en un máximo de 72 horas desde que el responsable tiene constancia razonable de la brecha. Si se supera, se explica el motivo del retraso. Se puede notificar por fases cuando no hay toda la información (art. 33.4).

4.  Si el riesgo es alto, además de a la AEPD hay que comunicarlo a los afectados sin dilación indebida, con lenguaje claro (art. 34). No es obligatorio si los datos estaban cifrados de forma ininteligible, si se han adoptado medidas posteriores que eliminan el riesgo alto o si exigiría un esfuerzo desproporcionado (en cuyo caso se hace una comunicación pública).

5.  Si un encargado del tratamiento sufre la brecha, debe avisar al responsable sin dilación.

**Contenido mínimo de la notificación (art. 33.3):** naturaleza de la brecha, categorías y número aproximado de afectados y de registros, datos de contacto del DPD, posibles consecuencias y medidas adoptadas o propuestas.

**Factores para valorar el riesgo:** tipo de datos (identificativos, financieros, salud, categorías especiales), volumen, facilidad para identificar a las personas, si estaban cifrados, gravedad de las posibles consecuencias (fraude, suplantación, daño reputacional) y si hay colectivos vulnerables.

**Aplicación al caso:**

| Situación tras el análisis                                  | Decisión                                                                                        |
|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| No hay evidencia de acceso a datos personales               | No se notifica; se documenta la brecha y el razonamiento                                        |
| Acceso posible y no se puede descartar razonablemente       | **Notificación inicial a la AEPD dentro de las 72 h**, indicando que se continúa investigando   |
| Exfiltración **confirmada** de datos de clientes sin cifrar | **Notificar a la AEPD** y, si el riesgo es alto, **comunicar a los clientes**                   |
| Datos exfiltrados pero cifrados con clave no comprometida   | Documentar; valorar notificación a la AEPD; probablemente no es necesario avisar a los clientes |

Si la empresa estuviera sujeta a normativa sectorial o a la Directiva NIS2, podrían existir obligaciones y plazos adicionales de notificación al CSIRT, que debe confirmar la asesoría jurídica. La notificación se realiza a través del formulario de brechas de datos personales de la sede electrónica de la AEPD.

![Captura 5.2-formulario-aepd](../capturas/05-notificacion/5.2-formulario-aepd.png)

## 5.3 Organismos CERT/CSIRT y sus funciones

Un **CSIRT** (*Computer Security Incident Response Team*, a menudo llamado CERT) es un equipo especializado en prevenir, detectar, analizar y responder a incidentes de ciberseguridad, y en coordinar a las partes implicadas.

| Tipo de función             | Ejemplos                                                                                                          |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Reactivas**               | Gestión y coordinación de incidentes, análisis de malware y forense, apoyo en la contención y recuperación        |
| **Proactivas**              | Avisos y alertas de vulnerabilidades, inteligencia de amenazas, guías de buenas prácticas, formación y ejercicios |
| **Calidad de la seguridad** | Asesoramiento, análisis de riesgos, concienciación                                                                |

**Tipos:** nacionales, gubernamentales, sectoriales, académicos (IRIS-CERT de RedIRIS), de empresa (internos), comerciales (SOC gestionados) y autonómicos (por ejemplo, CSIRT-CV en la Comunitat Valenciana o CESICAT en Cataluña). Cooperan en redes como la **Red de CSIRT de la UE**, **FIRST** y **TF-CSIRT**.

## 5.4 Equipos de respuesta a los que podría recurrir la empresa

| Aspecto               | **INCIBE-CERT** (España)                                                                                                              | **CCN-CERT** (España)                                                                                      | **ENISA / Red de CSIRT de la UE** (Europa)                                              |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Organización          | INCIBE, Instituto Nacional de Ciberseguridad                                                                                          | Centro Criptológico Nacional (CNI)                                                                         | Agencia de la UE para la Ciberseguridad                                                 |
| Ámbito                | Ciudadanía, empresas y entidades privadas, red académica y operadores críticos                                                        | Administraciones públicas, empresas de interés estratégico y proveedores del sector público                | Coordinación europea y apoyo a los Estados miembros                                     |
| Servicios relevantes  | Gestión y apoyo en incidentes, avisos de vulnerabilidades, Línea de Ayuda en Ciberseguridad **017**, recursos y kit de concienciación | Gestión de ciberincidentes, informes de amenazas, guías CCN-STIC, herramientas (por ejemplo LUCIA y MARTA) | Informes del panorama de amenazas, buenas prácticas y cooperación operativa entre CSIRT |
| Canal                 | 017 y formulario o correo de notificación de su web                                                                                   | Portal de notificación de su web (acceso reservado a entidades de su ámbito)                               | Web oficial                                                                             |
| Utilidad en este caso | **Punto de contacto principal**: la empresa es privada y puede pedir apoyo y asesoramiento                                            | Referencia técnica: guías y plantillas; contacto si la empresa presta servicios al sector público          | Contexto europeo y si hubiera afectados en otros países                                 |

**Decisión para el caso:** notificar y solicitar apoyo a **INCIBE-CERT**, usar las guías y herramientas del **CCN-CERT** como referencia técnica y consultar a ENISA/Red de CSIRT para el contexto europeo. Además, si se confirma un delito (acceso ilegal y robo de datos), se **denuncia ante las Fuerzas y Cuerpos de Seguridad** (Brigada de Investigación Tecnológica de la Policía Nacional o Grupo de Delitos Telemáticos de la Guardia Civil) y se avisa a la **aseguradora** si existe ciberseguro. Los canales de contacto deben verificarse en las webs oficiales antes de usarlos. ![Captura 5.4-equipos-respuesta](../capturas/05-notificacion/5.4-equipos-respuesta.png)

---
[← 4. Respuesta y recuperación](04-respuesta-y-recuperacion.md) · [Índice](../README.md#índice) · [6. Simulación: reunión del equipo de respuesta →](06-simulacion-reunion-del-equipo-de-respuesta.md)
