[← 1. Prevención y concienciación](01-prevencion-y-concienciacion.md) · [Índice](../README.md#índice) · [3. Investigación y análisis →](03-investigacion-y-analisis.md)

# 2. Detección y auditoría

![Captura 2.2-sistemas-afectados](../capturas/02-deteccion/2.2-sistemas-afectados.png)

## 2.1 Clasificación del incidente y gravedad

**Clasificación (taxonomía de la Guía Nacional de Notificación y Gestión de Ciberincidentes):**

| Aspecto           | Valoración                                                                                                                |
|-------------------|---------------------------------------------------------------------------------------------------------------------------|
| Tipo principal    | **Código dañino** (ejecución de malware)                                                                                  |
| Tipos asociados   | **Fraude / ingeniería social** (phishing) y **obtención de información / compromiso de datos** (sospecha de exfiltración) |
| Vector de entrada | Correo electrónico con adjunto malicioso                                                                                  |
| Fase actual       | Acceso inicial, ejecución, posible movimiento lateral y exfiltración                                                      |
| Técnicas ATT&CK   | T1566.001, T1204.002, T1071, T1135, T1021.002, T1041                                                                      |

**Valoración de impacto (CID):**

| Dimensión        | Nivel              | Justificación                                                                             |
|------------------|--------------------|-------------------------------------------------------------------------------------------|
| Confidencialidad | **Alto / crítico** | Posible salida de datos personales de clientes                                            |
| Integridad       | Medio              | Equipo comprometido y posibles modificaciones; sin evidencia de alteración de datos       |
| Disponibilidad   | Bajo               | Los servicios siguen operativos, aunque puede cambiar si el atacante despliega ransomware |

**Gravedad provisional: ALTA.** Se elevará a **CRÍTICA** si se confirma la exfiltración de datos personales o el compromiso de cuentas privilegiadas. **Prioridad: P1** (respuesta inmediata, equipo completo activado).

Criterios para la decisión: afecta a datos personales (obligaciones del RGPD), existe actividad de un atacante activo (conexiones salientes), hay más de un usuario receptor del correo y la empresa carece de procedimientos.

## 2.2 Sistemas y servicios potencialmente afectados

| Sistema / servicio                                        | Estado                        | Motivo                                                                |
|-----------------------------------------------------------|-------------------------------|-----------------------------------------------------------------------|
| Equipo del empleado que ejecutó el archivo                | **Comprometido (confirmado)** | Ejecución del malware y origen de las conexiones                      |
| Equipos de los demás receptores del correo                | Sospechoso                    | Recibieron el mismo mensaje; pueden haberlo abierto sin avisar        |
| Servidor de correo y pasarela                             | En riesgo                     | Hay que localizar todos los mensajes del mismo remitente y retirarlos |
| Servidores de ficheros / carpetas compartidas             | **Probable**                  | Intentos de acceso detectados                                         |
| Controlador de dominio / Active Directory                 | En riesgo                     | Si se robaron credenciales privilegiadas                              |
| Base de datos o CRM de clientes                           | **Prioritario revisar**       | Contiene los datos potencialmente exfiltrados                         |
| Cuentas de usuario y credenciales (incluido el navegador) | Comprometidas (hipótesis)     | El malware suele robar credenciales guardadas                         |
| Cortafuegos, proxy y DNS                                  | Fuente de evidencia           | Registros de las conexiones salientes                                 |
| Copias de seguridad                                       | A verificar                   | Comprobar que no están accesibles desde la red comprometida           |

## 2.3 Herramientas de detección y monitorización

| Necesidad                           | Herramienta                                                     | Uso en el incidente                                         |
|-------------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------|
| Telemetría del endpoint             | **Sysmon**, Microsoft Defender / EDR, **Wazuh**                 | Procesos, conexiones y ficheros creados en los equipos      |
| Centralización y correlación (SIEM) | **Wazuh**, Security Onion, Splunk o Elastic                     | Correlar alertas de antivirus, firewall y sistema operativo |
| Tráfico de red                      | **Wireshark**, tcpdump, **Zeek**, **Suricata**                  | Identificar destinos, volumen y patrones de comunicación    |
| Estado del equipo en vivo           | Sysinternals (Process Explorer, TCPView, Autoruns), netstat, ss | Procesos sospechosos, conexiones activas, persistencia      |
| Reputación y OSINT                  | VirusTotal, AbuseIPDB, urlscan.io, Shodan, whois, crt.sh        | Investigar IP, dominios y hashes                            |
| Gestión del incidente               | TheHive, MISP (o una hoja de cálculo en una pyme)               | Registro de tareas e indicadores de compromiso              |

**Sysmon:**

![Captura 2.3-sysmon](../capturas/02-deteccion/2.3-sysmon.png)

## 2.4 Registros que consultaría

| Fuente                        | Qué busco                                                                      | Ejemplos concretos                                                                                                                                                                  |
|-------------------------------|--------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Antivirus / EDR**           | Detecciones, cuarentenas, hora y ruta del fichero, usuario                     | Alertas asociadas al adjunto y al ejecutable                                                                                                                                        |
| **Sistema operativo Windows** | Procesos creados, inicios de sesión, servicios nuevos, PowerShell              | Eventos 4624/4625 (inicios de sesión), 4688 (creación de procesos), 7045 (servicio instalado), 4104 (PowerShell), 5140/5145 (acceso a recursos compartidos), 1102 (borrado de logs) |
| **Sysmon**                    | Procesos y red por proceso                                                     | ID 1 (proceso), 3 (conexión de red), 11 (fichero creado), 22 (consulta DNS)                                                                                                         |
| **Sistemas Linux**            | Accesos y comandos                                                             | /var/log/auth.log, journalctl, last, ss -tunap                                                                                                                                      |
| **Cortafuegos / proxy**       | Conexiones salientes a las IP sospechosas, volumen, horas fuera de lo normal   | Conexiones del equipo infectado, top talkers por bytes enviados                                                                                                                     |
| **DNS**                       | Dominios consultados, dominios recién registrados o generados algorítmicamente | Consultas desde el equipo comprometido                                                                                                                                              |
| **Tráfico de red (PCAP)**     | Beacons periódicos, transferencias grandes, protocolos inusuales               | Filtros ip.addr == 203.0.113.45, dns, tls.handshake                                                                                                                                 |
| **Correo**                    | Quién recibió, abrió y respondió el mensaje                                    | Trazas de la pasarela y cabeceras                                                                                                                                                   |

**Prueba 2.4.1: consulta de eventos de Sysmon en Windows (PowerShell).**

![Captura 2.4-registros-01](../capturas/02-deteccion/2.4-registros-01.png)

**Prueba 2.4.2: conexiones activas y proceso responsable.**

![Captura 2.4-registros-02](../capturas/02-deteccion/2.4-registros-02.png)

![Captura 2.4-registros-03](../capturas/02-deteccion/2.4-registros-03.png)

**Prueba 2.4.3: captura de tráfico con Wireshark.**

![Captura 2.4-registros-04](../capturas/02-deteccion/2.4-registros-04.png)

![Captura 2.4-registros-05](../capturas/02-deteccion/2.4-registros-05.png)

## 2.5 Investigación de IP y dominios sospechosos mediante OSINT

**Método (consulta siempre pasiva: nunca se accede a la infraestructura del atacante):**

1.  **Reputación de la IP:** AbuseIPDB, VirusTotal y AlienVault OTX (¿aparece en listas de amenazas?).

2.  **Titularidad y geolocalización:** whois (RIR, proveedor, país) y Shodan/Censys (servicios y puertos expuestos).

3.  **Dominios:** whois (fecha de registro: los dominios de pocos días son sospechosos), dig (registros A, MX, TXT), crt.sh (certificados emitidos) y urlscan.io (captura de la página).

4.  **Contexto:** otros dominios en la misma IP, relación con campañas conocidas, MITRE ATT&CK y reportes públicos.

5.  **Registro:** cada indicador se anota como IOC (valor, tipo, fuente, fecha, veredicto).

Como las IP y dominios del caso son ficticios (rangos de documentación), **para la captura utilizo un indicador público real y ya conocido**, tomado de una lista pública de amenazas (por ejemplo, la lista de bloqueo de Feodo Tracker de abuse.ch), y lo consulto solo en servicios de reputación.

Como la IP del caso es ficticia (rango de documentación RFC 5737), utilizo para las consultas un indicador real y público de la lista de Feodo Tracker: la IP <u>162.243.103.246</u>, asociada a un servidor de control de la botnet Emotet.

![Captura 2.5-osint-ip-01](../capturas/02-deteccion/2.5-osint-ip-01.png)

En VirusTotal, 14 de los 92 proveedores de seguridad marcan la IP como maliciosa (phishing, malware o malicious), entre ellos BitDefender, ESET, Fortinet, Sophos y Webroot. Además, el contexto colaborativo la relaciona con un servidor de mando y control de Emotet, lo que coincide con lo que recogen Feodo Tracker y ThreatFox.

![Captura 2.5-osint-ip-02](../capturas/02-deteccion/2.5-osint-ip-02.png)

Consulto la IP en AbuseIPDB. La página muestra una puntuación de confianza de abuso del 0 % (riesgo bajo), pero con 122 reportes procedentes de 18 usuarios distintos, el primero en octubre de 2021 y el último hace unas cuatro semanas, en las categorías de fuerza bruta y hacking. El proveedor es DigitalOcean (AS14061), tipo de uso centro de datos o hosting, en EE. UU. Que la puntuación sea baja se explica porque AbuseIPDB da más peso a los reportes recientes; el historial de reportes, en cambio, indica actividad abusiva repetida.

![Captura 2.5-osint-ip-03](../capturas/02-deteccion/2.5-osint-ip-03.png)

Con whois obtengo que la IP 162.243.103.246 pertenece al rango 162.243.0.0 - 162.243.255.255, registrado a nombre de DigitalOcean, LLC (EE. UU.), un proveedor de servidores en la nube. Esto indica que la infraestructura del atacante es un servidor alquilado y no una red propia, algo habitual porque permite desplegar y abandonar servidores con rapidez. Por ello se bloqueará únicamente la IP concreta y no el rango completo, que afectaría a miles de servicios legítimos, y se notificará el uso malicioso al contacto de abuso del proveedor (<abuse@digitalocean.com>). El país de registro no permite atribuir el ataque, y al tratarse de un entorno cloud las direcciones se reasignan con frecuencia, por lo que el indicador se contrasta con otras fuentes.

Como los indicadores del caso son ficticios, la técnica se ha aplicado a un indicador real y público, cuyos resultados se resumen a continuación.

| **Tipo**          | **Valor**                            | **Fuente**                                      | **Veredicto**                                                                                                                |
|-------------------|--------------------------------------|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| IP                | 162.243.103.246                      | Feodo Tracker, ThreatFox, VirusTotal, AbuseIPDB | Maliciosa: C2 de Emotet (histórico); 14/92 detecciones en VirusTotal; 0 % en AbuseIPDB por falta de reportes recientes de C2 |
| Malware asociado  | Emotet (alias Geodo/Heodo)           | ThreatFox, VirusTotal                           | Troyano bancario y cargador de otro malware                                                                                  |
| ASN / propietario | AS14061, DigitalOcean, LLC (EE. UU.) | whois, AbuseIPDB, VirusTotal                    | Hosting en la nube: bloquear solo la IP                                                                                      |
| Contacto de abuso | <abuse@digitalocean.com>             | whois                                           | Notificar el uso malicioso                                                                                                   |
| Dominio           | cloudstorage-hub.com                 | URLhaus / whois                                 | Malicioso: registrado el 12/04/2026, Spamhaus DBL lo marca como botnet C&C                                                   |

**Tabla de IOC del caso (a completar con los datos reales de la investigación):**

| Tipo         | Valor                                                                | Fuente                   | Veredicto                               |
|--------------|----------------------------------------------------------------------|--------------------------|-----------------------------------------|
| IP           | 203.0.113.45                                                         | Cortafuegos              | Sospechosa (destino de la exfiltración) |
| Dominio      | empresa-rrhh.example                                                 | Cabecera del correo      | Suplantación (*typosquatting*)          |
| Hash SHA-256 | \[275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f\] | Cálculo en el apartado 3 | Malicioso                               |
| Remitente    | rrhh@empresa-rrhh.example                                            | Correo                   | Falso                                   |

Para el análisis de dominios utilizo un indicador real y público de URLhaus: cloudstorage-hub.com. Consulto su fecha de registro y registrador con whois y su reputación en URLhaus. Todas las consultas son pasivas, sin conectarme al dominio.

![Captura 2.5-osint-dominio-01](../capturas/02-deteccion/2.5-osint-dominio-01.png)

![Captura 2.5-osint-dominio-02](../capturas/02-deteccion/2.5-osint-dominio-02.png)

El whois y URLhaus coinciden en que el dominio fue registrado el 12/04/2026 a través del registrador REG.RU. URLhaus lo registró como distribuidor de malware ese mismo día, a las 22:34 UTC, unas seis horas después del alta, y envió la denuncia de abuso al registrador y al registro en los tres minutos siguientes. Spamhaus DBL lo clasifica como dominio de mando y control de botnet. Este patrón, un dominio recién registrado y usado casi de inmediato, es el mismo del dominio empresa-rrhh.example del caso, cuyo nombre imita a un servicio legítimo. Llama la atención que, en el momento de la consulta, los DNS públicos revisados por URLhaus (Quad9, Cloudflare, AdGuard, entre otros) no lo bloqueaban: el dominio ya estaba fuera de línea y las listas de bloqueo van retirando entradas antiguas. Esto demuestra que la ausencia en una lista no equivale a ser inocuo, y que conviene contrastar varias fuentes y valorar la antigüedad del dominio.


## 2.6 Ficha de registro del incidente

| Campo                         | Contenido                                                                                                                                                                        |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID del incidente**          | INC-2026-001                                                                                                                                                                     |
| Fecha y hora de detección     | \[dd/mm/aaaa hh:mm\]                                                                                                                                                             |
| Detectado por                 | Departamento de informática (alertas del antivirus y del tráfico saliente)                                                                                                       |
| Notificado por / a            | \[Nombre\] / Responsable de ciberseguridad                                                                                                                                       |
| Tipo de incidente             | Código dañino con origen en phishing; sospecha de brecha de datos personales                                                                                                     |
| Vector de ataque              | Correo electrónico con adjunto malicioso que suplanta a RRHH                                                                                                                     |
| Descripción                   | Varios empleados recibieron el correo; uno ejecutó el archivo; se detectaron conexiones salientes sospechosas, alertas del antivirus e intentos de acceso a carpetas compartidas |
| Sistemas afectados            | Equipo del usuario, posibles equipos receptores, servidor de ficheros (probable) y datos de clientes (por confirmar)                                                             |
| Gravedad / prioridad          | Alta (provisional) / P1                                                                                                                                                          |
| ¿Datos personales implicados? | Sí, posible (datos de clientes)                                                                                                                                                  |
| ¿Notificación AEPD necesaria? | En evaluación: plazo máximo de 72 horas desde que se tiene constancia                                                                                                            |
| Indicadores de compromiso     | Ver tabla de IOC                                                                                                                                                                 |
| Acciones realizadas           | Aislamiento del equipo, preservación de evidencias, bloqueo de IP                                                                                                                |
| Responsable del caso          | \[Nombre\] (responsable de ciberseguridad)                                                                                                                                       |
| Estado                        | Abierto: en contención                                                                                                                                                           |
| Próximo paso                  | Análisis forense y determinación del alcance de la exfiltración                                                                                                                  |
| Cierre                        | \[fecha\] / Lecciones aprendidas: \[referencia al informe\]                                                                                                                      |

---
[← 1. Prevención y concienciación](01-prevencion-y-concienciacion.md) · [Índice](../README.md#índice) · [3. Investigación y análisis →](03-investigacion-y-analisis.md)
