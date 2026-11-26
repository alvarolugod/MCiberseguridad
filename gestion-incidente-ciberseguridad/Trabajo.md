## Gestión de un incidente de ciberseguridad


> Versión en Markdown extraída del documento Word original. Las capturas e imágenes incrustadas en el DOCX no se incluyen en esta transcripción; los campos de identificación que estaban pendientes se mantienen como marcadores.


## Gestión de un incidente de ciberseguridad

### Campaña de phishing con sospecha de exfiltración de datos de clientes

Trabajo práctico individual

Alumno/a: [Nombre y apellidos]

Asignatura / curso: [completar]

Centro: [completar]

Fecha de entrega: [dd/mm/aaaa]

Repositorio GitHub: [URL del repositorio]

### Índice

Prevención y concienciación

Detección y auditoría

Investigación y análisis

Respuesta y recuperación

Notificación y organismos de respuesta

Simulación: reunión del equipo de respuesta

Herramientas utilizadas y resultados obtenidos

Conclusiones

Fuentes consultadas

### Introducción, alcance y entorno de pruebas

#### Resumen del caso

Una empresa de unos 100 empleados ha sufrido un incidente de ciberseguridad. Varios trabajadores recibieron un correo que parecía enviado por el departamento de Recursos Humanos y uno de ellos abrió el adjunto y ejecutó un archivo malicioso. Después, el departamento de informática detectó conexiones sospechosas hacia IP externas, alertas del antivirus e intentos de acceso a carpetas compartidas. Se sospecha que se han podido extraer datos personales de clientes. La empresa no dispone de procedimiento formal de prevención ni de respuesta a incidentes.

En este trabajo actúo como responsable del equipo de ciberseguridad y elaboro el plan para prevenir, detectar, investigar, gestionar y documentar el incidente, desde su identificación hasta la recuperación.

#### Metodología

El trabajo sigue el ciclo de vida de gestión de incidentes de NIST SP 800-61 (preparación; detección y análisis; contención, erradicación y recuperación; actividad posincidente), alineado con ISO/IEC 27035 y con la Guía Nacional de Notificación y Gestión de Ciberincidentes (CCN-CERT / INCIBE / DSN). Las técnicas del atacante se describen con el marco MITRE ATT&CK.

### 1. Prevención y concienciación

#### 1.1 Principales riesgos y amenazas

| Amenaza / riesgo | Cómo se manifiesta en este caso | Impacto | Probabilidad |

| --- | --- | --- | --- |

| Phishing y spear phishing | Correo que suplanta a Recursos Humanos con adjunto malicioso (MITRE T1566.001) | Alto | Alta |

| Ejecución por parte del usuario | Un empleado abre el documento y ejecuta el archivo (T1204.002) | Alto | Alta |

| Malware / acceso remoto | Conexiones salientes hacia IP externas, posible canal de mando y control (T1071) | Alto | Media-alta |

| Movimiento lateral | Intentos de acceso a carpetas compartidas (T1135, T1021.002) | Alto | Media |

| Exfiltración de datos | Posible salida de datos personales de clientes (T1041) | Muy alto (RGPD) | Media |

| Robo de credenciales | Uso de cuentas legítimas para ampliar el acceso (T1078) | Alto | Media |

| Ransomware como evolución | El mismo acceso inicial se puede monetizar cifrando los servidores | Muy alto | Media |

| Fallo de gestión | Ausencia de procedimientos, roles y canales de comunicación | Alto | Cierta |



Vulnerabilidades organizativas detectadas: falta de formación del personal, ausencia de procedimiento de respuesta, permisos probablemente excesivos en carpetas compartidas, posible ausencia de doble factor (MFA), monitorización insuficiente y copias de seguridad no verificadas.

#### 1.2 Normas de seguridad para los puestos de trabajo

Identidad y acceso

Contraseñas únicas y largas (mínimo 14 caracteres o frase de paso) gestionadas con un gestor de contraseñas corporativo.

Autenticación multifactor (MFA) obligatoria en correo, VPN y aplicaciones con datos de clientes.

Principio de mínimo privilegio: los usuarios no son administradores locales y los permisos sobre carpetas compartidas se revisan trimestralmente.

Equipo

Sistema operativo y aplicaciones actualizados (parcheo automático, con plazo máximo para vulnerabilidades críticas).

Antivirus/EDR activo y gestionado de forma centralizada; el usuario no puede desactivarlo.

Cifrado de disco (BitLocker/LUKS) en todos los portátiles.

Bloqueo automático de pantalla a los 5 minutos y bloqueo manual al ausentarse.

Macros de Office bloqueadas por defecto en documentos procedentes de Internet o del correo.

Correo y navegación

No abrir adjuntos ni enlaces inesperados; ante la duda, verificar por otro canal (teléfono o presencial).

Pasarela de correo con filtrado antispam/antimalware y registros SPF, DKIM y DMARC en el dominio corporativo.

Botón de «Reportar phishing» en el cliente de correo.

Datos

Los datos de clientes solo se guardan en las ubicaciones autorizadas, nunca en equipos personales ni en servicios en la nube no aprobados.

Copias de seguridad con regla 3-2-1 (3 copias, 2 soportes, 1 fuera de línea o inmutable) y prueba de restauración semestral.

Uso de dispositivos USB restringido por política.

Comportamiento

Cualquier sospecha se comunica de inmediato al canal de incidencias, sin miedo a sanción: quien avisa pronto reduce el daño.

#### 1.3 Plan de formación y concienciación

Objetivo: reducir la probabilidad de que un empleado ejecute contenido malicioso y aumentar la rapidez con la que se comunica una sospecha.

| Fase | Acción | Destinatarios | Frecuencia |

| --- | --- | --- | --- |

| 1. Arranque | Sesión presencial de 60 min: caso real de este incidente, cómo reconocer un phishing y cómo reportarlo | Toda la plantilla | Una vez, en el primer mes |

| 2. Incorporación | Módulo obligatorio de ciberseguridad en el proceso de acogida | Nuevas incorporaciones | En cada alta |

| 3. Refuerzo | Microcápsulas de 5 min (vídeo o infografía) y consejo del mes por correo | Toda la plantilla | Mensual |

| 4. Simulacros | Campañas de phishing simulado (por ejemplo con GoPhish en entorno controlado y con autorización de la dirección) | Toda la plantilla | Trimestral |

| 5. Perfiles críticos | Formación específica sobre fraude del CEO, facturas falsas y protección de datos personales | RRHH, finanzas, dirección, administradores TI | Semestral |

| 6. Evaluación | Test final y encuesta de satisfacción | Toda la plantilla | Anual |



Indicadores de éxito (KPI): porcentaje de empleados que hacen clic en el simulacro (objetivo: bajar del 20 % al 5 %), porcentaje que reporta el correo (objetivo: superar el 60 %), tiempo medio entre recepción y reporte, y porcentaje de plantilla formada.

#### 1.4 Cartel sobre phishing y guía de buenas prácticas

Texto del cartel (formato A3 para zonas comunes y versión digital para el salvapantallas):

## ¿Te ha llegado un correo raro? ¡PARA Y PIENSA!

1. REMITENTE: ¿Reconoces la dirección completa? Fíjate en dominios parecidos (empresa-rrhh en lugar de empresa).

2. URGENCIA: «Hazlo ya», «tu cuenta se bloqueará», «nómina pendiente»: la prisa es la mejor arma del atacante.

3. ADJUNTO O ENLACE: ¿Lo esperabas? Pasa el ratón por encima del enlace sin hacer clic.

4. PETICIONES EXTRAÑAS: Ni RRHH ni informática te pedirán nunca tu contraseña por correo.

5. ¿DUDAS? No abras nada. Pulsa «Reportar phishing» o llama a Informática: ext. [XXXX].

Si lo has abierto, avisa YA. Cuanto antes, menos daño. Nadie te va a regañar.

Guía de buenas prácticas (resumen de una página para el empleado):

| Antes de hacer clic | Si lo has abierto | Buenos hábitos |

| --- | --- | --- |

| Comprueba el remitente real y el dominio | Desconecta el cable de red o el wifi, no apagues el equipo | Contraseñas únicas y MFA |

| Desconfía de la urgencia y de los premios | Avisa a Informática por teléfono | Actualiza cuando se te pida |

| Verifica por otro canal (llamada) | No borres el correo: es evidencia | Bloquea el equipo al levantarte |

| Pasa el ratón sobre los enlaces | Anota qué hiciste y a qué hora | Reporta, aunque no estés seguro |



#### 1.5 Fundamentos criptográficos y su utilidad en la empresa

Cifrado simétrico. Usa la misma clave para cifrar y descifrar (AES-256, ChaCha20). Es muy rápido y adecuado para cifrar grandes volúmenes: discos (BitLocker), copias de seguridad, ficheros con datos de clientes. Su problema es cómo compartir la clave de forma segura. En el caso: si los datos de clientes hubieran estado cifrados y la clave protegida, la exfiltración habría tenido un impacto mucho menor (y podría eximir de comunicar la brecha a los afectados, art. 34.3 RGPD).

Cifrado asimétrico. Usa un par de claves: la pública cifra o verifica y la privada descifra o firma (RSA, curvas elípticas). Resuelve la distribución de claves, pero es más lento, por lo que en la práctica se emplea para intercambiar una clave simétrica. En el caso: permite enviar información a otra persona (por ejemplo, evidencias al CERT) sin haber compartido antes una clave secreta.

Funciones hash. Transforman cualquier dato en una huella de longitud fija (SHA-256) que es irreversible y cambia por completo si se modifica un solo bit. Garantizan la integridad. MD5 y SHA-1 están obsoletos. En el caso: demuestran que una evidencia no se ha alterado y sirven para identificar el malware (IOC).

Certificados digitales. Documentos X.509 que vinculan una clave pública con una identidad (dominio, persona u organización) y están firmados por una autoridad de certificación. Son la base del candado HTTPS. En el caso: permiten verificar que un portal de la empresa es legítimo y no una copia del atacante.

Firma electrónica. Se calcula el hash del documento y se cifra con la clave privada del firmante; cualquiera puede verificarla con la clave pública. Aporta autenticidad, integridad y no repudio. En la UE está regulada por el Reglamento eIDAS (UE) 910/2014 y en España por la Ley 6/2020. En el caso: firmar los informes de incidente y las actas de cadena de custodia.

PKI (infraestructura de clave pública). Conjunto de autoridades de certificación (CA), autoridades de registro (RA), políticas, listas de revocación (CRL/OCSP) y certificados que hace posible confiar en las claves públicas. En el caso: la empresa debería usar certificados de una CA fiable y poder revocar los certificados de equipos o usuarios comprometidos.

Diffie-Hellman. Protocolo de acuerdo de clave: dos partes generan un secreto compartido a través de un canal inseguro sin transmitirlo. Su variante efímera (DHE/ECDHE) aporta secreto perfecto hacia adelante en TLS, de modo que descifrar una sesión hoy no permite descifrar las anteriores. En el caso: las comunicaciones del atacante (y las nuestras) suelen ir sobre TLS, por lo que su análisis requiere mirar metadatos (IP, dominio SNI, volumen) y no el contenido.

| Técnica | Clave | Garantiza | Ejemplo | Uso en la empresa |

| --- | --- | --- | --- | --- |

| Simétrico | Una compartida | Confidencialidad | AES-256 | Discos y copias de seguridad |

| Asimétrico | Pública y privada | Confidencialidad y distribución de claves | RSA, ECC | Intercambio seguro de claves, correo cifrado |

| Hash | Ninguna | Integridad | SHA-256 | Evidencias, detección de malware |

| Firma electrónica | Privada firma, pública verifica | Autenticidad, integridad, no repudio | RSA + SHA-256 | Informes y actas |

| Certificado / PKI | Par de claves + CA | Confianza en la identidad | X.509 | HTTPS, VPN, wifi corporativa |

| Diffie-Hellman | Efímeras | Acuerdo de clave seguro | ECDHE / X25519 | TLS, VPN |



#### 1.6 Pruebas prácticas de criptografía (VM-LIN-01 con OpenSSL)    (Para que el trabajo no fuese tan largo he hecho en la misma captura diferentes pruebas)

#### -Cifrado simétrico (AES-256).

En esta prueba compruebo el funcionamiento del cifrado simétrico, en el que se utiliza la misma clave para cifrar y para descifrar. Creo un fichero con datos ficticios de clientes y lo cifro con el algoritmo AES-256 protegido con una contraseña. A continuación muestro el contenido del fichero cifrado, que resulta ilegible, y lo descifro con la misma contraseña para recuperar el texto original. Con ello se demuestra que, si los datos de clientes estuvieran cifrados, un atacante que los exfiltrase no podría leerlos sin la clave.

-Cifrado asimétrico (RSA).

Aquí pruebo el cifrado asimétrico, que utiliza un par de claves. Genero un par de claves RSA de 3072 bits (una privada y una pública), cifro un mensaje con la clave pública y lo descifro con la privada. Esto ilustra cómo se puede enviar información confidencial, por ejemplo evidencias al CERT, sin haber compartido antes ninguna clave secreta: cualquiera puede cifrar con la clave pública, pero solo el titular de la privada puede leer el mensaje.

-Función hash y efecto avalancha.

Esta prueba muestra cómo funciona una función hash. Calculo el SHA-256 de un fichero de texto con el contenido «informe v1», lo modifico cambiando un solo carácter («informe v2») y calculo de nuevo el hash. Los dos resultados son completamente distintos, lo que se conoce como efecto avalancha. Esta propiedad permite detectar cualquier alteración de un archivo y es la base para garantizar la integridad de las evidencias y para identificar malware mediante su huella.

-Firma digital y verificación.

En esta prueba compruebo cómo la firma digital garantiza la integridad y la autenticidad de un documento. Firmo el fichero con la clave privada generada anteriormente y verifico la firma con la clave pública, lo que da como resultado Verified OK. Después modifico el documento añadiéndole una línea y repito la verificación, que ahora falla con el mensaje Verification failure. Se demuestra así que cualquier cambio posterior a la firma queda detectado, lo que es útil para informes de incidente y actas de cadena de custodia.

-Certificado digital autofirmado.

Genero un certificado digital X.509 autofirmado para el nombre intranet.empresa.example y consulto su contenido. En la captura se observan el emisor (Issuer), el sujeto (Subject), el periodo de validez y la clave pública. Al estar autofirmado, emisor y sujeto coinciden, por lo que ninguna autoridad de certificación avala su identidad; por eso un navegador mostraría una advertencia. En una empresa real se usaría un certificado emitido por una CA de confianza dentro de una PKI, que además permitiría revocarlo si el equipo o el servidor se vieran comprometidos.

-Acuerdo de clave Diffie-Hellman (variante X25519).

Por último, simulo un acuerdo de clave Diffie-Hellman en su variante de curva elíptica (X25519) entre dos participantes ficticios, Alicia y Beto. Cada uno genera su par de claves, intercambian únicamente las claves públicas y calculan por su cuenta el secreto compartido. Compruebo con sha256sum que ambos secretos son idénticos, lo que demuestra que dos partes pueden acordar una clave sin enviarla por el canal. Este mecanismo es el que utiliza TLS para establecer conexiones seguras con secreto perfecto hacia adelante.

### 2. Detección y auditoría

#### 2.1 Clasificación del incidente y gravedad

Clasificación (taxonomía de la Guía Nacional de Notificación y Gestión de Ciberincidentes):

| Aspecto | Valoración |

| --- | --- |

| Tipo principal | Código dañino (ejecución de malware) |

| Tipos asociados | Fraude / ingeniería social (phishing) y obtención de información / compromiso de datos (sospecha de exfiltración) |

| Vector de entrada | Correo electrónico con adjunto malicioso |

| Fase actual | Acceso inicial, ejecución, posible movimiento lateral y exfiltración |

| Técnicas ATT&CK | T1566.001, T1204.002, T1071, T1135, T1021.002, T1041 |



Valoración de impacto (CID):

| Dimensión | Nivel | Justificación |

| --- | --- | --- |

| Confidencialidad | Alto / crítico | Posible salida de datos personales de clientes |

| Integridad | Medio | Equipo comprometido y posibles modificaciones; sin evidencia de alteración de datos |

| Disponibilidad | Bajo | Los servicios siguen operativos, aunque puede cambiar si el atacante despliega ransomware |



Gravedad provisional: ALTA. Se elevará a CRÍTICA si se confirma la exfiltración de datos personales o el compromiso de cuentas privilegiadas. Prioridad: P1 (respuesta inmediata, equipo completo activado).

Criterios para la decisión: afecta a datos personales (obligaciones del RGPD), existe actividad de un atacante activo (conexiones salientes), hay más de un usuario receptor del correo y la empresa carece de procedimientos.

#### 2.2 Sistemas y servicios potencialmente afectados

| Sistema / servicio | Estado | Motivo |

| --- | --- | --- |

| Equipo del empleado que ejecutó el archivo | Comprometido (confirmado) | Ejecución del malware y origen de las conexiones |

| Equipos de los demás receptores del correo | Sospechoso | Recibieron el mismo mensaje; pueden haberlo abierto sin avisar |

| Servidor de correo y pasarela | En riesgo | Hay que localizar todos los mensajes del mismo remitente y retirarlos |

| Servidores de ficheros / carpetas compartidas | Probable | Intentos de acceso detectados |

| Controlador de dominio / Active Directory | En riesgo | Si se robaron credenciales privilegiadas |

| Base de datos o CRM de clientes | Prioritario revisar | Contiene los datos potencialmente exfiltrados |

| Cuentas de usuario y credenciales (incluido el navegador) | Comprometidas (hipótesis) | El malware suele robar credenciales guardadas |

| Cortafuegos, proxy y DNS | Fuente de evidencia | Registros de las conexiones salientes |

| Copias de seguridad | A verificar | Comprobar que no están accesibles desde la red comprometida |



#### 2.3 Herramientas de detección y monitorización

| Necesidad | Herramienta | Uso en el incidente |

| --- | --- | --- |

| Telemetría del endpoint | Sysmon, Microsoft Defender / EDR, Wazuh | Procesos, conexiones y ficheros creados en los equipos |

| Centralización y correlación (SIEM) | Wazuh, Security Onion, Splunk o Elastic | Correlar alertas de antivirus, firewall y sistema operativo |

| Tráfico de red | Wireshark, tcpdump, Zeek, Suricata | Identificar destinos, volumen y patrones de comunicación |

| Estado del equipo en vivo | Sysinternals (Process Explorer, TCPView, Autoruns), netstat, ss | Procesos sospechosos, conexiones activas, persistencia |

| Reputación y OSINT | VirusTotal, AbuseIPDB, urlscan.io, Shodan, whois, crt.sh | Investigar IP, dominios y hashes |

| Gestión del incidente | TheHive, MISP (o una hoja de cálculo en una pyme) | Registro de tareas e indicadores de compromiso |



#### Sysmon:

#### 2.4 Registros que consultaría

| Fuente | Qué busco | Ejemplos concretos |

| --- | --- | --- |

| Antivirus / EDR | Detecciones, cuarentenas, hora y ruta del fichero, usuario | Alertas asociadas al adjunto y al ejecutable |

| Sistema operativo Windows | Procesos creados, inicios de sesión, servicios nuevos, PowerShell | Eventos 4624/4625 (inicios de sesión), 4688 (creación de procesos), 7045 (servicio instalado), 4104 (PowerShell), 5140/5145 (acceso a recursos compartidos), 1102 (borrado de logs) |

| Sysmon | Procesos y red por proceso | ID 1 (proceso), 3 (conexión de red), 11 (fichero creado), 22 (consulta DNS) |

| Sistemas Linux | Accesos y comandos | /var/log/auth.log, journalctl, last, ss -tunap |

| Cortafuegos / proxy | Conexiones salientes a las IP sospechosas, volumen, horas fuera de lo normal | Conexiones del equipo infectado, top talkers por bytes enviados |

| DNS | Dominios consultados, dominios recién registrados o generados algorítmicamente | Consultas desde el equipo comprometido |

| Tráfico de red (PCAP) | Beacons periódicos, transferencias grandes, protocolos inusuales | Filtros ip.addr == 203.0.113.45, dns, tls.handshake |

| Correo | Quién recibió, abrió y respondió el mensaje | Trazas de la pasarela y cabeceras |



Prueba 2.4.1: consulta de eventos de Sysmon en Windows (PowerShell).

Prueba 2.4.2: conexiones activas y proceso responsable.

Prueba 2.4.3: captura de tráfico con Wireshark.

#### 2.5 Investigación de IP y dominios sospechosos mediante OSINT

Método (consulta siempre pasiva: nunca se accede a la infraestructura del atacante):

Reputación de la IP: AbuseIPDB, VirusTotal y AlienVault OTX (¿aparece en listas de amenazas?).

Titularidad y geolocalización: whois (RIR, proveedor, país) y Shodan/Censys (servicios y puertos expuestos).

Dominios: whois (fecha de registro: los dominios de pocos días son sospechosos), dig (registros A, MX, TXT), crt.sh (certificados emitidos) y urlscan.io (captura de la página).

Contexto: otros dominios en la misma IP, relación con campañas conocidas, MITRE ATT&CK y reportes públicos.

Registro: cada indicador se anota como IOC (valor, tipo, fuente, fecha, veredicto).

Como las IP y dominios del caso son ficticios (rangos de documentación), para la captura utilizo un indicador público real y ya conocido, tomado de una lista pública de amenazas (por ejemplo, la lista de bloqueo de Feodo Tracker de abuse.ch), y lo consulto solo en servicios de reputación.

Como la IP del caso es ficticia (rango de documentación RFC 5737), utilizo para las consultas un indicador real y público de la lista de Feodo Tracker: la IP 162.243.103.246, asociada a un servidor de control de la botnet Emotet.

En VirusTotal, 14 de los 92 proveedores de seguridad marcan la IP como maliciosa (phishing, malware o malicious), entre ellos BitDefender, ESET, Fortinet, Sophos y Webroot. Además, el contexto colaborativo la relaciona con un servidor de mando y control de Emotet, lo que coincide con lo que recogen Feodo Tracker y ThreatFox.

Consulto la IP en AbuseIPDB. La página muestra una puntuación de confianza de abuso del 0 % (riesgo bajo), pero con 122 reportes procedentes de 18 usuarios distintos, el primero en octubre de 2021 y el último hace unas cuatro semanas, en las categorías de fuerza bruta y hacking. El proveedor es DigitalOcean (AS14061), tipo de uso centro de datos o hosting, en EE. UU. Que la puntuación sea baja se explica porque AbuseIPDB da más peso a los reportes recientes; el historial de reportes, en cambio, indica actividad abusiva repetida.

Con whois obtengo que la IP 162.243.103.246 pertenece al rango 162.243.0.0 - 162.243.255.255, registrado a nombre de DigitalOcean, LLC (EE. UU.), un proveedor de servidores en la nube. Esto indica que la infraestructura del atacante es un servidor alquilado y no una red propia, algo habitual porque permite desplegar y abandonar servidores con rapidez. Por ello se bloqueará únicamente la IP concreta y no el rango completo, que afectaría a miles de servicios legítimos, y se notificará el uso malicioso al contacto de abuso del proveedor (abuse@digitalocean.com). El país de registro no permite atribuir el ataque, y al tratarse de un entorno cloud las direcciones se reasignan con frecuencia, por lo que el indicador se contrasta con otras fuentes.

Como los indicadores del caso son ficticios, la técnica se ha aplicado a un indicador real y público, cuyos resultados se resumen a continuación.

| Tipo | Valor | Fuente | Veredicto |

| --- | --- | --- | --- |

| IP | 162.243.103.246 | Feodo Tracker, ThreatFox, VirusTotal, AbuseIPDB | Maliciosa: C2 de Emotet (histórico); 14/92 detecciones en VirusTotal; 0 % en AbuseIPDB por falta de reportes recientes de C2 |

| Malware asociado | Emotet (alias Geodo/Heodo) | ThreatFox, VirusTotal | Troyano bancario y cargador de otro malware |

| ASN / propietario | AS14061, DigitalOcean, LLC (EE. UU.) | whois, AbuseIPDB, VirusTotal | Hosting en la nube: bloquear solo la IP |

| Contacto de abuso | abuse@digitalocean.com | whois | Notificar el uso malicioso |

| Dominio | cloudstorage-hub.com | URLhaus / whois | Malicioso: registrado el 12/04/2026, Spamhaus DBL lo marca como botnet C&C |



Tabla de IOC del caso (a completar con los datos reales de la investigación):

| Tipo | Valor | Fuente | Veredicto |

| --- | --- | --- | --- |

| IP | 203.0.113.45 | Cortafuegos | Sospechosa (destino de la exfiltración) |

| Dominio | empresa-rrhh.example | Cabecera del correo | Suplantación (typosquatting) |

| Hash SHA-256 | [275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f] | Cálculo en el apartado 3 | Malicioso |

| Remitente | rrhh@empresa-rrhh.example | Correo | Falso |



#### Para el análisis de dominios utilizo un indicador real y público de URLhaus: cloudstorage-hub.com. Consulto su fecha de registro y registrador con whois y su reputación en URLhaus. Todas las consultas son pasivas, sin conectarme al dominio.

El whois y URLhaus coinciden en que el dominio fue registrado el 12/04/2026 a través del registrador REG.RU. URLhaus lo registró como distribuidor de malware ese mismo día, a las 22:34 UTC, unas seis horas después del alta, y envió la denuncia de abuso al registrador y al registro en los tres minutos siguientes. Spamhaus DBL lo clasifica como dominio de mando y control de botnet. Este patrón, un dominio recién registrado y usado casi de inmediato, es el mismo del dominio empresa-rrhh.example del caso, cuyo nombre imita a un servicio legítimo. Llama la atención que, en el momento de la consulta, los DNS públicos revisados por URLhaus (Quad9, Cloudflare, AdGuard, entre otros) no lo bloqueaban: el dominio ya estaba fuera de línea y las listas de bloqueo van retirando entradas antiguas. Esto demuestra que la ausencia en una lista no equivale a ser inocuo, y que conviene contrastar varias fuentes y valorar la antigüedad del dominio.

#### 2.6 Ficha de registro del incidente

| Campo | Contenido |

| --- | --- |

| ID del incidente | INC-2026-001 |

| Fecha y hora de detección | [dd/mm/aaaa hh:mm] |

| Detectado por | Departamento de informática (alertas del antivirus y del tráfico saliente) |

| Notificado por / a | [Nombre] / Responsable de ciberseguridad |

| Tipo de incidente | Código dañino con origen en phishing; sospecha de brecha de datos personales |

| Vector de ataque | Correo electrónico con adjunto malicioso que suplanta a RRHH |

| Descripción | Varios empleados recibieron el correo; uno ejecutó el archivo; se detectaron conexiones salientes sospechosas, alertas del antivirus e intentos de acceso a carpetas compartidas |

| Sistemas afectados | Equipo del usuario, posibles equipos receptores, servidor de ficheros (probable) y datos de clientes (por confirmar) |

| Gravedad / prioridad | Alta (provisional) / P1 |

| ¿Datos personales implicados? | Sí, posible (datos de clientes) |

| ¿Notificación AEPD necesaria? | En evaluación: plazo máximo de 72 horas desde que se tiene constancia |

| Indicadores de compromiso | Ver tabla de IOC |

| Acciones realizadas | Aislamiento del equipo, preservación de evidencias, bloqueo de IP |

| Responsable del caso | [Nombre] (responsable de ciberseguridad) |

| Estado | Abierto: en contención |

| Próximo paso | Análisis forense y determinación del alcance de la exfiltración |

| Cierre | [fecha] / Lecciones aprendidas: [referencia al informe] |



### 3. Investigación y análisis

#### 3.1 Evidencias que sería necesario recopilar

Se recogen siguiendo el orden de volatilidad (RFC 3227): primero lo que se pierde antes.

| Orden | Evidencia | Por qué es importante | Cómo se obtiene |

| --- | --- | --- | --- |

| 1 | Memoria RAM del equipo comprometido | Contiene procesos, conexiones, claves y malware que no está en disco | WinPmem, FTK Imager o DumpIt (en VM: fichero de estado de la máquina suspendida) |

| 2 | Estado de red y procesos en ejecución | Conexiones activas, tabla ARP, procesos hijos | netstat, Get-NetTCPConnection, Get-Process, TCPView |

| 3 | Imagen forense del disco | Ficheros, registro, persistencia, ficheros borrados | FTK Imager, dd / dc3dd con bloqueador de escritura |

| 4 | Correo original (.eml con cabeceras completas) y adjunto | Origen del ataque y muestra del malware | Exportar desde el cliente o la pasarela, sin reenviar |

| 5 | Archivo ejecutado y sus artefactos (Prefetch, Amcache, tareas, claves Run) | Qué se ejecutó y cómo persiste | Copia desde la imagen forense |

| 6 | Registros: Windows (.evtx), Sysmon, antivirus/EDR, cortafuegos, proxy, DNS, servidor de correo | Reconstrucción de la línea temporal | Exportación al SIEM o a medio de solo lectura |

| 7 | Capturas de tráfico (PCAP) | Destinos, volumen y patrones de las conexiones | Wireshark / tcpdump en el punto de salida |

| 8 | Copias de seguridad y snapshots | Punto limpio de restauración y comparación | Inventario de copias disponibles |

| 9 | Testimonios del empleado y de los receptores del correo | Qué hicieron, cuándo y qué vieron | Entrevista estructurada y firmada |



#### 3.2 Preservación de la integridad de las evidencias

No apagar el equipo infectado: se aísla de la red y se captura primero la RAM.

Trabajar siempre sobre copias: el original se sella y se analiza solo la copia forense.

Usar bloqueador de escritura (hardware o modo solo lectura) al adquirir discos.

Calcular el hash SHA-256 en el momento de la adquisición y de nuevo tras cada copia o traslado; deben coincidir siempre.

Guardar los originales en un soporte cifrado, con acceso restringido y registrado.

Sincronizar y documentar la hora de los equipos (NTP) y anotar cualquier desfase.

Registrar cada acción (quién, qué, cuándo, con qué herramienta) para que el proceso sea reproducible.

Seguir ISO/IEC 27037 y las normas UNE 71505 y 71506 sobre gestión y análisis forense de evidencias electrónicas, de modo que puedan ser admitidas en un procedimiento legal.

Prueba 3.2.1: integridad de una evidencia tras copiarla.

#### En un caso real, lo primero que se captura es la memoria RAM con herramientas como WinPmem o FTK Imager, antes de apagar o aislar el equipo. En el laboratorio no se ha realizado esta adquisición, ya que las máquinas virtuales no contienen evidencias reales.

#### 3.3 Investigación del correo electrónico

Procedimiento:

Exportar el mensaje original (.eml) sin reenviarlo ni abrir enlaces.

Examinar las cabeceras completas: se leen de abajo hacia arriba en la cadena Received para seguir el recorrido real.

Comparar From, Return-Path y Reply-To.

Revisar el resultado de SPF, DKIM y DMARC en Authentication-Results.

Analizar el dominio del remitente (antigüedad, parecido con el real) y los enlaces del cuerpo sin visitarlos.

Buscar el mismo remitente, asunto o adjunto en todos los buzones para localizar a todos los receptores.

Indicadores de phishing detectados:

| Indicador | Hallazgo | Interpretación |

| --- | --- | --- |

| Dominio del remitente | empresa-rrhh.example frente al legítimo empresa.example | Typosquatting: suplantación por dominio parecido |

| SPF | fail | La IP emisora no está autorizada por el dominio |

| DKIM | none | El mensaje no está firmado |

| DMARC | fail | El dominio del remitente no supera la política de autenticación |

| Return-Path | Dominio distinto al de From | Infraestructura de envío ajena a la empresa |

| Reply-To | Buzón gratuito externo | Las respuestas van al atacante |

| Asunto | Urgencia y petición de abrir adjunto | Ingeniería social |

| IP de origen | 198.51.100.23 | Se investiga con OSINT (apartado 2.5) |



Prueba 3.3.1: análisis de cabeceras.

Pego las cabeceras del correo en el analizador de MXToolbox, que las verifica con consultas DNS. El resultado muestra fallos en las cinco comprobaciones de autenticación: SPF (autenticación y alineación), DKIM (autenticación y alineación) y DMARC, para el que ni siquiera existe registro. Esto significa que el dominio empresa-rrhh.example no ha autorizado el envío desde la IP 198.51.100.23, que el mensaje no está firmado y que no se puede verificar su origen. Junto con el dominio parecido al legítimo, el Reply-To hacia un buzón gratuito y el asunto urgente, confirma que se trata de un correo de phishing con suplantación del departamento de RR. HH. Al ser el dominio ficticio, el resultado es el esperable en el laboratorio; en un caso real permitiría además identificar qué configuración de autenticación le falta a la empresa para evitar la suplantación de su propio dominio.

#### 3.4 Investigación del archivo malicioso

Enfoque: primero análisis estático (sin ejecutar) y después, si hace falta, análisis dinámico en un entorno aislado.

| Etapa | Qué se hace | Herramientas |

| --- | --- | --- |

| Identificación | Tipo real del fichero, tamaño, hashes | file, sha256sum, md5sum |

| Análisis estático | Metadatos, cadenas legibles, macros, URL incrustadas | exiftool, strings, olevba / oledump (oletools) |

| Reputación | Consulta por hash (no se sube material confidencial) | VirusTotal, Hybrid Analysis |

| Análisis dinámico | Ejecución en VM aislada observando procesos, registro, ficheros y red | Sandbox (Any.Run, CAPE/Cuckoo en laboratorio), Process Monitor, Regshot, Wireshark |

| Resultado | IOC extraídos: hashes, dominios, IP, claves de registro, mutex | Tabla de IOC (apartado 2.5) |



Prueba 3.4.1: detección de un fichero malicioso de prueba (EICAR).

Descargo el fichero de prueba EICAR desde la web oficial (eicar.org) en VM-WIN-01. El antivirus debe detectarlo y ponerlo en cuarentena de inmediato; consulto el evento en el registro de Microsoft Defender (eventos 1116 y 1117 en Microsoft-Windows-Windows Defender/Operational).

Prueba 3.4.2: análisis estático del archivo.

Utilizo el fichero de prueba EICAR como sustituto del adjunto malicioso del correo. Lo analizo sin ejecutarlo: file determina el tipo real según su contenido, ls -l y exiftool aportan tamaño y metadatos, strings muestra el texto legible, xxd el volcado hexadecimal y sha256sum su huella. El hash obtenido se utiliza como IOC del adjunto y como identificador de la evidencia E-004. Si el adjunto hubiera sido un documento de Office con macros, se aplicaría además olevba (del paquete oletools), que extrae el código de la macro y marca indicadores como la ejecución automática al abrir (AutoOpen), comandos de shell o descargas, que son señales típicas de un adjunto malicioso.

#### 3.5 Análisis de las conexiones sospechosas

Preguntas que debe responder el análisis: ¿qué equipo y qué proceso originan la conexión?, ¿hacia dónde?, ¿con qué periodicidad?, ¿cuántos datos salieron? y ¿hay más equipos implicados?

| Técnica | Qué busco | Dónde |

| --- | --- | --- |

| Correlación proceso-red | Qué proceso abrió la conexión | Sysmon ID 3, Get-NetTCPConnection |

| Detección de beaconing | Conexiones a intervalos regulares (por ejemplo, cada 60 s) hacia el mismo destino | Wireshark (I/O Graph), Zeek, SIEM |

| Estimación de volumen | Bytes enviados al destino frente a la media de la empresa | Cortafuegos, Statistics > Conversations |

| Análisis DNS | Dominios nuevos, subdominios largos (posible túnel DNS) | Registros DNS |

| Movimiento lateral | Accesos SMB (445) a otros equipos, eventos 4624 tipo 3, 5140/5145 | Logs del servidor de ficheros |

| Línea temporal | Orden de los eventos desde el correo hasta la salida de datos | Tabla siguiente |



Línea temporal reconstruida

| Hora | Evento | Fuente |

| --- | --- | --- |

| T0 | Llegada del correo a los buzones | Pasarela de correo |

| T0 + 50 min | El usuario abre el adjunto y ejecuta el archivo | Sysmon ID 1 / evento 4688 |

| T0 + 51 min | Primera conexión saliente hacia 203.0.113.45 | Sysmon ID 3 / cortafuegos |

| T0 + 1 h | Conexiones periódicas (beaconing) cada 60 s | Cortafuegos / PCAP |

| T0 + 3 h | Intentos de acceso a carpetas compartidas | Eventos 5140/5145 del servidor |

| T0 + 4 h | Alertas del antivirus y detección por informática | Antivirus / SOC |

| T0 + 5 h | Aislamiento del equipo y apertura del incidente | Ficha INC-2026-001 |



#### 3.6 Cadena de custodia

La cadena de custodia documenta quién tuvo la evidencia, cuándo, dónde, para qué y en qué estado, de forma ininterrumpida desde su obtención hasta su destrucción o entrega. Cada evidencia tiene un identificador único, un hash y un registro de todos los traspasos.

Modelo de formulario (un registro por evidencia):

| Campo | Contenido |

| --- | --- |

| ID de evidencia | E-001 |

| ID del incidente | INC-2026-001 |

| Descripción | Volcado de memoria RAM del equipo del usuario afectado |

| Origen | Equipo [nombre], n.º de serie [XXXX], ubicación [planta/sala] |

| Fecha y hora de obtención | [dd/mm/aaaa hh:mm] (zona horaria y desfase respecto a NTP) |

| Obtenida por | [Nombre y cargo] |

| Método y herramienta | WinPmem v[x], conectado desde USB de solo lectura |

| Hash SHA-256 | [hash] |

| Almacenamiento | Disco externo cifrado n.º [X], armario con llave en [ubicación] |

| Estado | Sellada, original sin modificar |



Registro de traspasos:

| Fecha y hora | Entrega | Recibe | Motivo | Hash verificado | Firmas |

| --- | --- | --- | --- | --- | --- |

| [dd/mm hh:mm] | [Responsable de captura] | [Analista forense] | Análisis de memoria | Sí, coincide | [firma] / [firma] |

| [dd/mm hh:mm] | [Analista forense] | [Custodio de evidencias] | Almacenamiento | Sí, coincide | [firma] / [firma] |



Evidencias registradas en el caso: E-001 (RAM), E-002 (imagen de disco), E-003 (correo .eml), E-004 (adjunto malicioso), E-005 (logs de cortafuegos y proxy), E-006 (registros de eventos de Windows y Sysmon), E-007 (captura PCAP).

#### 3.7 Cálculo del hash SHA-256 de un archivo y su utilidad

Cálculo:

sha256sum eicar.com.txt

Como comprobación, el SHA-256 conocido del fichero EICAR estándar de 68 bytes es 275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f. Si mi resultado coincide, el fichero no se ha alterado (si no coincide, normalmente se ha añadido un salto de línea al guardarlo).

Utilidad en la gestión del incidente:

Integridad de las evidencias: demuestra que no se han modificado desde su adquisición (cadena de custodia).

Identificación del malware: el hash es un IOC que se busca en toda la red (EDR, SIEM) y en bases de reputación.

Intercambio seguro de información: permite compartir con un CERT el identificador de la muestra sin enviar el fichero.

Detección de duplicados y verificación de descargas y copias de seguridad.

Limitación: cambiar un solo byte produce otro hash, por lo que el malware polimórfico evade la detección solo por hash. Se complementa con reglas YARA, hashes difusos (ssdeep) y análisis de comportamiento.

3.8 consulta de reputación por hash.

Busco en VirusTotal el SHA-256 del fichero EICAR, que en el laboratorio hace de adjunto malicioso. La búsqueda se hace únicamente por el hash, sin subir el fichero, de modo que no se comparte la muestra con terceros. Esta es la práctica recomendada con muestras de un incidente real, ya que un fichero subido puede ser descargado por otros usuarios y alertar al atacante de que ha sido descubierto.

VirusTotal reconoce el hash: 64 de los 66 motores antivirus lo detectan, con la etiqueta de amenaza virus.eicar/test y las familias eicar y test. Cada fabricante lo nombra a su manera (por ejemplo, EICAR_Test_File, Misc.Eicar-Test-File o TestFile/Win32.EICAR), lo que muestra que el mismo fichero recibe nombres distintos según el proveedor y que, en un incidente real, conviene registrar varios. La propia plataforma indica que se trata de una cadena de prueba inofensiva, y las etiquetas de comportamiento que aparecen en la ficha (como powershell o via-tor) son metadatos automáticos de sandboxes que no corresponden a una acción real de este fichero. El nombre con el que se subió (eicar.pdf) no coincide con el que tiene en mi equipo (eicar.com.txt), lo que confirma que el hash identifica el contenido y no el nombre: renombrar un archivo no cambia su huella, pero modificar un solo byte sí.

Este resultado ilustra dos conclusiones para la gestión del incidente. La primera es que el hash permite verificar rápidamente si un adjunto es conocido y compartirlo como IOC sin enviar el fichero. La segunda es su límite: no todos los motores coinciden (aquí 64 de 66) y un malware nuevo o personalizado, que nadie haya subido antes, aparecería como «no encontrado» aunque fuese malicioso. Por eso la reputación por hash se combina con el análisis estático, el análisis de comportamiento y las reglas YARA.

3.8 seguimiento del flujo TCP.

Para saber qué hay dentro de una de las conexiones y no solo que existen, abro en Wireshark la evidencia captura_beacon.pcapng y aplico el filtro http.request && ip.src == 10.10.10.30. A continuación selecciono la primera petición GET /beacon y utilizo la opción Seguir > Flujo TCP, que reconstruye la conversación completa entre el equipo Windows y el servidor.

El flujo TCP muestra la petición GET /beacon HTTP/1.1 dirigida al host 10.10.10.100:8080, junto con la respuesta del servidor. En las cabeceras destaca el campo User-Agent, que identifica el programa que realiza la petición y contiene WindowsPowerShell. Esto indica que el tráfico no procede de un navegador web, sino de un script de PowerShell, lo que coincide con el proceso powershell.exe registrado por Sysmon (evento ID 3). Cruzar ambas fuentes, la red (Wireshark) y el equipo (Sysmon), permite atribuir la conexión a un proceso concreto, que es la forma de confirmar que una comunicación es sospechosa y no tráfico normal de un usuario.

Este detalle es relevante para la gestión del incidente porque un User-Agent poco habitual, o propio de herramientas de scripting, es un indicador que se puede convertir en regla de detección: una alerta en el proxy o el SIEM cuando un equipo de usuario realice peticiones web con ese identificador hacia destinos que no son de la empresa. Hay que tener en cuenta que el User-Agent lo controla quien genera el tráfico y un atacante puede falsificarlo, por lo que se usa como pista y nunca como prueba única.

### 4. Respuesta y recuperación

#### 4.1 Principios de actuación

Contener antes de limpiar, pero sin destruir evidencias.

No alertar innecesariamente al atacante: las acciones de contención críticas se coordinan.

Usar un canal de comunicación alternativo (teléfono, mensajería segura) por si el correo está comprometido.

Cada decisión se registra en la ficha del incidente con su justificación y hora.

La recuperación solo comienza cuando la amenaza está erradicada y las credenciales rotadas.

#### 4.2 Procedimiento de actuación

| Fase | Acciones | Responsable | Tiempo objetivo |

| --- | --- | --- | --- |

| 0. Activación | Declarar el incidente, activar el equipo de respuesta, abrir la ficha, designar coordinador y canal alternativo | Resp. de ciberseguridad | 0 a 15 min |

| 1. Aislamiento de equipos | Aislar el equipo infectado y los de los usuarios que abrieron el adjunto (aislamiento por EDR, desconexión del puerto del switch o del cable/wifi); no apagar hasta capturar RAM; mover a VLAN de cuarentena | Administrador de sistemas | 15 a 60 min |

| 2. Bloqueo de conexiones maliciosas | Bloquear IP y dominios en cortafuegos, proxy y DNS; bloquear remitente y dominio en la pasarela de correo; retirar el mensaje de todos los buzones | Redes / Sistemas | 15 a 60 min |

| 3. Revocación de credenciales | Restablecer la contraseña de la cuenta afectada y de toda cuenta con sesión en el equipo; cerrar sesiones y revocar tokens; rotar cuentas de servicio, claves API y secretos; si hay compromiso del dominio, restablecer dos veces la cuenta krbtgt; revocar certificados de equipos comprometidos | Sistemas / Seguridad | 1 a 4 h |

| 4. Eliminación de la amenaza | Localizar persistencia (claves Run, tareas programadas, servicios, WMI); reinstalar desde imagen limpia los equipos comprometidos (preferible a limpiar); buscar los IOC en toda la red | Analista forense / Sistemas | 4 a 24 h |

| 5. Recuperación | Restaurar desde copias verificadas anteriores a la intrusión, en red limpia, por orden de criticidad; validar integridad de datos; reconexión gradual con monitorización reforzada | Sistemas / Dirección de negocio | 24 a 72 h |

| 6. Cierre y mejora | Informe final, reunión de lecciones aprendidas y plan de medidas | Resp. de ciberseguridad | Dentro de 2 semanas |



Medidas para evitar nuevos incidentes (plan de acción):

| Plazo | Medida |

| --- | --- |

| Inmediato | MFA en todo el correo y acceso remoto; SPF, DKIM y DMARC con política de rechazo; bloqueo de macros desde Internet; botón de reporte de phishing |

| Corto plazo (1-3 meses) | Despliegue de EDR; revisión de permisos de carpetas compartidas; copias 3-2-1 con una copia inmutable; formación y primer simulacro de phishing |

| Medio plazo (3-12 meses) | Segmentación de red; SIEM con alertas; parcheo gestionado; procedimiento formal de respuesta a incidentes aprobado por la dirección |

| Largo plazo | Análisis de riesgos periódico (MAGERIT), pruebas de intrusión, adecuación al Esquema Nacional de Seguridad o ISO 27001 |



#### 4.3 Pruebas prácticas de respuesta (laboratorio)

Prueba 4.3.1: aislamiento del equipo. Desconecto el adaptador de red de VM-WIN-01 (desde el gestor de la VM o con PowerShell) y compruebo que ya no hay conectividad.

Prueba 4.3.2: bloqueo de una IP maliciosa.

Prueba 4.3.3: revocación de credenciales.

Prueba 4.3.4: detección y eliminación de persistencia. La persistencia es el mecanismo con el que un malware consigue volver a ejecutarse tras un reinicio o un cierre de sesión. Para simularla creo una tarea programada inofensiva (PruebaPersistencia) que se ejecuta al iniciar sesión, y a continuación la localizo con Autoruns, la herramienta de Sysinternals que lista todo lo que se inicia automáticamente en Windows.

Autoruns muestra la tarea \PruebaPersistencia en la pestaña Scheduled Tasks. Para localizarla, hay que desactivar los filtros que ocultan las entradas de Microsoft y usar el filtro rápido, ya que en un equipo real hay decenas de tareas legítimas.

Elimino la tarea con schtasks /delete y compruebo con schtasks /query que ya no existe, de modo que el equipo no volvería a ejecutar el código tras un reinicio. En un incidente real, este paso se hace después de capturar las evidencias (la propia tarea es una evidencia) y habría que buscar otros mecanismos de persistencia: claves Run del registro, servicios, suscripciones WMI o accesos directos en la carpeta de inicio. Por eso se prefiere reinstalar el equipo desde una imagen limpia en lugar de limpiarlo manualmente, ya que no se puede garantizar haber encontrado todas las puertas traseras.

#### 4.4 Aplicación de los principios de ciberresiliencia

La ciberresiliencia es la capacidad de una organización para seguir cumpliendo su misión aunque sufra un ciberataque. Se articula en cuatro principios, coherentes con NIST SP 800-160 (anticipar, resistir, recuperar y adaptar).

| Principio | Qué significa | Qué habría evitado o reducido en este caso | Medidas que aplicaría |

| --- | --- | --- | --- |

| Anticipación | Prever amenazas y estar preparado antes de que ocurran | La sorpresa y la improvisación por no tener procedimiento | Análisis de riesgos, inventario de activos, procedimiento y roles de respuesta, inteligencia de amenazas (avisos de INCIBE-CERT y CCN-CERT), simulacros y threat hunting |

| Resistencia | Impedir o limitar que el ataque tenga éxito y se propague | La ejecución del malware y el movimiento lateral | Filtrado de correo, MFA, mínimo privilegio, EDR, segmentación, parcheo, cifrado de datos y bloqueo de macros |

| Recuperación | Restablecer servicios y datos en un tiempo aceptable | Una parada prolongada o la pérdida de datos | Plan de continuidad y recuperación con RTO y RPO definidos, copias 3-2-1 probadas e inmutables, orden de restauración por criticidad |

| Evolución | Aprender del incidente y adaptarse | Que el mismo ataque funcione dos veces | Lecciones aprendidas, actualización del procedimiento, nuevas reglas de detección con los IOC, formación reforzada y métricas de mejora |



#### 4.5 Lecciones aprendidas

En las dos semanas posteriores al cierre se celebra una reunión sin búsqueda de culpables con las preguntas: ¿qué pasó?, ¿qué funcionó y qué no?, ¿cuánto tardamos en detectar, contener y recuperar?, ¿qué información nos faltó? y ¿qué cambiamos? Se miden el tiempo de detección (MTTD), el de respuesta (MTTR) y el número de equipos afectados, y se actualizan procedimientos, reglas de detección y formación.

### 5. Notificación y organismos de respuesta

#### 5.1 Modelo de comunicación interna del incidente

Reglas: informar solo lo necesario a cada público (need to know), no especular, usar un canal alternativo (teléfono o mensajería segura) mientras el correo pueda estar comprometido, y registrar cada comunicación en la ficha del incidente.

| Destinatario | Cuándo | Contenido | Canal | Responsable |

| --- | --- | --- | --- | --- |

| Dirección / comité de crisis | Inmediato y después cada 4 h | Estado, impacto, decisiones necesarias | Llamada y reunión | Resp. de ciberseguridad |

| Equipo de respuesta | Continuo | Tareas, hallazgos, IOC | Canal seguro dedicado | Coordinador |

| Delegado de Protección de Datos (DPD/DPO) | En cuanto haya sospecha de datos personales | Datos y volumen implicados, evidencias | Llamada y correo seguro | Resp. de ciberseguridad |

| Asesoría jurídica | Al confirmar datos personales o posible delito | Hechos, plazos, obligaciones | Reunión | DPD / Dirección |

| Usuarios afectados (receptores del correo) | Tras la contención inicial | Qué hacer, qué no hacer, a quién avisar | Llamada y mensaje | Informática |

| Toda la plantilla | Dentro de las primeras horas | Aviso de seguridad y consignas | Comunicado interno | Dirección y Comunicación |

| Atención al cliente y comunicación | Antes de cualquier aviso externo | Mensajes aprobados, preguntas frecuentes | Reunión | Comunicación |

| Clientes, proveedores y aseguradora | Según la evaluación del DPD y jurídica | Hechos, riesgos, medidas, contacto | Según decisión | Dirección / DPD |



Plantilla A: aviso inicial a la dirección

Asunto: [CONFIDENCIAL] Incidente de seguridad INC-2026-001: activación del equipo de respuesta

Resumen: hemos detectado la ejecución de un archivo malicioso recibido por correo (suplantación de RRHH) y conexiones sospechosas hacia el exterior.

Qué sabemos: [equipo(s) afectado(s)], hora de detección, gravedad provisional ALTA.

Qué no sabemos todavía: si se han extraído datos de clientes y si hay más equipos comprometidos.

Acciones en curso: aislamiento de equipos, bloqueo de IP y dominios, preservación de evidencias.

Decisiones que necesito de la Dirección: autorizar el aislamiento de servicios si es necesario y designar al portavoz.

Próxima actualización: [hora]. Contacto directo: [teléfono].

Plantilla B: comunicado a toda la plantilla

Asunto: Aviso de seguridad: correo falso de Recursos Humanos

Estamos gestionando un incidente de seguridad. Si has recibido un correo titulado «Actualización urgente de su nómina», no lo abras, no lo reenvíes y no lo borres. Si ya lo abriste o ejecutaste el adjunto, desconecta el cable de red o el wifi, no apagues el equipo y llama de inmediato a la ext. [XXXX]. No pasa nada por haber hecho clic: lo importante es avisar pronto. No comentes el incidente fuera de la empresa y remite cualquier pregunta externa a [portavoz]. Te mantendremos informado.

Plantilla C: actualización periódica (estado, acciones realizadas, pendientes, decisiones necesarias y hora de la siguiente actualización) y Plantilla D: cierre (resumen, causa raíz, impacto final, medidas adoptadas y fecha de la reunión de lecciones aprendidas).

#### 5.2 Cuándo notificar una brecha de datos personales a la AEPD

Marco legal: artículos 4.12, 33 y 34 del Reglamento General de Protección de Datos (RGPD) y Ley Orgánica 3/2018 (LOPDGDD). Una violación de la seguridad de los datos personales es cualquier incidente que cause la destrucción, pérdida, alteración o comunicación o acceso no autorizados a datos personales. La extracción de datos de clientes es una brecha de confidencialidad.

Reglas de decisión:

¿Hay una violación de seguridad que afecta a datos personales? Si no hay datos personales implicados, no corresponde notificar a la AEPD (sí registrar el incidente).

¿Es probable que entrañe un riesgo para los derechos y libertades de las personas? Si es improbable, no se notifica, pero se documenta internamente la brecha y la justificación (art. 33.5).

Si hay riesgo, notificar a la AEPD sin dilación indebida y, de ser posible, en un máximo de 72 horas desde que el responsable tiene constancia razonable de la brecha. Si se supera, se explica el motivo del retraso. Se puede notificar por fases cuando no hay toda la información (art. 33.4).

Si el riesgo es alto, además de a la AEPD hay que comunicarlo a los afectados sin dilación indebida, con lenguaje claro (art. 34). No es obligatorio si los datos estaban cifrados de forma ininteligible, si se han adoptado medidas posteriores que eliminan el riesgo alto o si exigiría un esfuerzo desproporcionado (en cuyo caso se hace una comunicación pública).

Si un encargado del tratamiento sufre la brecha, debe avisar al responsable sin dilación.

Contenido mínimo de la notificación (art. 33.3): naturaleza de la brecha, categorías y número aproximado de afectados y de registros, datos de contacto del DPD, posibles consecuencias y medidas adoptadas o propuestas.

Factores para valorar el riesgo: tipo de datos (identificativos, financieros, salud, categorías especiales), volumen, facilidad para identificar a las personas, si estaban cifrados, gravedad de las posibles consecuencias (fraude, suplantación, daño reputacional) y si hay colectivos vulnerables.

Aplicación al caso:

| Situación tras el análisis | Decisión |

| --- | --- |

| No hay evidencia de acceso a datos personales | No se notifica; se documenta la brecha y el razonamiento |

| Acceso posible y no se puede descartar razonablemente | Notificación inicial a la AEPD dentro de las 72 h, indicando que se continúa investigando |

| Exfiltración confirmada de datos de clientes sin cifrar | Notificar a la AEPD y, si el riesgo es alto, comunicar a los clientes |

| Datos exfiltrados pero cifrados con clave no comprometida | Documentar; valorar notificación a la AEPD; probablemente no es necesario avisar a los clientes |



Si la empresa estuviera sujeta a normativa sectorial o a la Directiva NIS2, podrían existir obligaciones y plazos adicionales de notificación al CSIRT, que debe confirmar la asesoría jurídica. La notificación se realiza a través del formulario de brechas de datos personales de la sede electrónica de la AEPD.

#### 5.3 Organismos CERT/CSIRT y sus funciones

Un CSIRT (Computer Security Incident Response Team, a menudo llamado CERT) es un equipo especializado en prevenir, detectar, analizar y responder a incidentes de ciberseguridad, y en coordinar a las partes implicadas.

| Tipo de función | Ejemplos |

| --- | --- |

| Reactivas | Gestión y coordinación de incidentes, análisis de malware y forense, apoyo en la contención y recuperación |

| Proactivas | Avisos y alertas de vulnerabilidades, inteligencia de amenazas, guías de buenas prácticas, formación y ejercicios |

| Calidad de la seguridad | Asesoramiento, análisis de riesgos, concienciación |



Tipos: nacionales, gubernamentales, sectoriales, académicos (IRIS-CERT de RedIRIS), de empresa (internos), comerciales (SOC gestionados) y autonómicos (por ejemplo, CSIRT-CV en la Comunitat Valenciana o CESICAT en Cataluña). Cooperan en redes como la Red de CSIRT de la UE, FIRST y TF-CSIRT.

#### 5.4 Equipos de respuesta a los que podría recurrir la empresa

| Aspecto | INCIBE-CERT (España) | CCN-CERT (España) | ENISA / Red de CSIRT de la UE (Europa) |

| --- | --- | --- | --- |

| Organización | INCIBE, Instituto Nacional de Ciberseguridad | Centro Criptológico Nacional (CNI) | Agencia de la UE para la Ciberseguridad |

| Ámbito | Ciudadanía, empresas y entidades privadas, red académica y operadores críticos | Administraciones públicas, empresas de interés estratégico y proveedores del sector público | Coordinación europea y apoyo a los Estados miembros |

| Servicios relevantes | Gestión y apoyo en incidentes, avisos de vulnerabilidades, Línea de Ayuda en Ciberseguridad 017, recursos y kit de concienciación | Gestión de ciberincidentes, informes de amenazas, guías CCN-STIC, herramientas (por ejemplo LUCIA y MARTA) | Informes del panorama de amenazas, buenas prácticas y cooperación operativa entre CSIRT |

| Canal | 017 y formulario o correo de notificación de su web | Portal de notificación de su web (acceso reservado a entidades de su ámbito) | Web oficial |

| Utilidad en este caso | Punto de contacto principal: la empresa es privada y puede pedir apoyo y asesoramiento | Referencia técnica: guías y plantillas; contacto si la empresa presta servicios al sector público | Contexto europeo y si hubiera afectados en otros países |



Decisión para el caso: notificar y solicitar apoyo a INCIBE-CERT, usar las guías y herramientas del CCN-CERT como referencia técnica y consultar a ENISA/Red de CSIRT para el contexto europeo. Además, si se confirma un delito (acceso ilegal y robo de datos), se denuncia ante las Fuerzas y Cuerpos de Seguridad (Brigada de Investigación Tecnológica de la Policía Nacional o Grupo de Delitos Telemáticos de la Guardia Civil) y se avisa a la aseguradora si existe ciberseguro. Los canales de contacto deben verificarse en las webs oficiales antes de usarlos.

### 6. Simulación: reunión del equipo de respuesta

#### 6.1 Preparación

Objetivo: practicar la toma de decisiones del equipo de respuesta ante nuevas circunstancias, justificando cada decisión. Duración: 30 minutos. Formato: reunión del comité de incidentes con un facilitador que introduce cuatro novedades.

| Rol | Responsabilidad en la reunión |

| --- | --- |

| Responsable de ciberseguridad (coordinador) | Dirige la reunión y propone decisiones |

| Analista forense | Evidencias, análisis de malware y alcance |

| Administrador de sistemas | Aislamiento, restauración, credenciales |

| Responsable de redes | Bloqueos, tráfico, segmentación |

| Delegado de Protección de Datos (DPD) | Impacto en datos personales y plazos legales |

| Director general | Decisiones de negocio y aceptación de riesgos |

| Asesoría jurídica | Obligaciones legales y denuncia |

| Comunicación / RRHH | Mensajes internos y externos |



#### 6.2 Apertura de la reunión (situación inicial)

Coordinador: Buenos días. Estado actual: un equipo comprometido y aislado, bloqueo de la IP 203.0.113.45 en el cortafuegos, correo retirado de los buzones, evidencias capturadas y gravedad Alta. Objetivos de hoy: acotar el alcance, confirmar si salieron datos y preparar la recuperación.

#### 6.3 Novedad 1: se descubre otro equipo infectado

Analista forense: Hemos encontrado el mismo ejecutable y la misma conexión a 203.0.113.45 en otro equipo del departamento de Administración.

Administrador de sistemas: Ese usuario inició sesión en el servidor de ficheros ayer por la tarde.

Coordinador: Entonces el incidente se ha extendido. Decisión: ampliamos el alcance a toda la red.

| Decisión | Justificación |

| --- | --- |

| Aislar el segundo equipo (sin apagarlo) y capturar su RAM | Contener la propagación sin perder evidencias volátiles |

| Buscar los IOC (hash, IP, dominio, tarea o clave de persistencia) en todos los equipos mediante EDR/SIEM | Si ha habido dos, puede haber más: hay que medir el alcance real |

| Revisar los inicios de sesión de ese usuario (4624) y los accesos al servidor (5140/5145) | Detectar movimiento lateral y credenciales usadas |

| Restablecer las credenciales de ese usuario y de las cuentas que usaron esos equipos | Evitar que el atacante vuelva a entrar con las mismas cuentas |

| Reinstalar ambos equipos desde imagen limpia | Garantiza eliminar la persistencia |



#### 6.4 Novedad 2: indicios de extracción de información

Responsable de redes: El cortafuegos muestra unos 4 GB enviados a 203.0.113.45 por el puerto 443 durante la noche, desde el servidor de ficheros.

DPD: Esa carpeta contiene ficheros de clientes con DNI, dirección y datos de contacto.

Coordinador: Asumimos que hay exfiltración hasta que se demuestre lo contrario. La gravedad pasa a CRÍTICA.

| Decisión | Justificación |

| --- | --- |

| Registrar la hora en que existe constancia razonable de la brecha y arrancar el reloj de las 72 h | El plazo del art. 33 RGPD depende de ese momento y debe poder justificarse |

| Preparar la notificación inicial a la AEPD por fases | No se puede esperar a tener todo el análisis si el plazo corre |

| Determinar categorías y número de afectados a partir de los accesos a ficheros (5145) y los registros de la carpeta | Es contenido obligatorio de la notificación |

| Evaluar la comunicación a los clientes (riesgo alto: DNI y datos de contacto permiten suplantación y fraude) | Art. 34 RGPD |

| Notificar a INCIBE-CERT y valorar la denuncia policial | Apoyo técnico y posible delito |

| No contactar con el atacante ni borrar nada | Preservar evidencias y evitar represalias |



#### 6.5 Novedad 3: el atacante mantiene acceso a la infraestructura

Analista forense: Sigue habiendo balizas cada 60 segundos desde otro servidor y hemos detectado una cuenta de administrador de dominio creada hace dos días que nadie reconoce.

Administrador de sistemas: Si bloqueamos ahora solo la IP, puede cambiar de infraestructura.

Coordinador: Tenemos dos opciones: vigilar para conocer más o expulsarle ya. Como hay datos personales saliendo y una cuenta privilegiada, la opción es expulsión coordinada y simultánea.

| Decisión | Justificación |

| --- | --- |

| Dedicar unas horas a enumerar toda la persistencia y las cuentas (usuarios nuevos, tareas, servicios, GPO, claves) | Si se expulsa a medias, el atacante conserva una puerta trasera |

| Ejecutar a la vez: bloqueo de C2 en cortafuegos y DNS, desactivación de la cuenta falsa, restablecimiento de credenciales privilegiadas (incluido doble reset de krbtgt), eliminación de persistencia y aislamiento de equipos | La acción simultánea no da tiempo a reaccionar |

| Cortar de inmediato la salida a Internet del servidor de ficheros | Frena la fuga mientras se prepara la expulsión |

| Verificar que las copias de seguridad están fuera de línea y limpias | Preparados por si el atacante reacciona con ransomware |

| Solicitar apoyo externo (INCIBE-CERT o un equipo DFIR contratado) | El caso supera los medios internos |



#### 6.6 Novedad 4: la dirección solicita recuperar los servicios inmediatamente

Director general: Llevamos un día parados y estamos perdiendo ventas. Necesito todo funcionando esta tarde.

Coordinador: Entiendo la presión. Si restauramos ahora sin haber echado al atacante ni rotado las credenciales, reinfectaremos los sistemas, ampliaremos la brecha y aumentaremos la responsabilidad legal. Propongo una recuperación escalonada, empezando por lo que más afecta al negocio.

| Decisión | Justificación |

| --- | --- |

| No restaurar todo a la vez. Recuperar primero los servicios críticos (facturación, atención al cliente) en un segmento limpio | Prioriza el negocio y reduce el riesgo |

| Fijar criterios de entrada para restaurar: amenaza erradicada, credenciales rotadas, IOC bloqueados, imagen limpia y monitorización reforzada activa | Evita reinfección |

| Restaurar desde copias anteriores a la primera intrusión y validar su integridad | Una copia posterior podría contener el malware |

| Ofrecer soluciones temporales (procesos manuales, servicio degradado) mientras tanto | Reduce la pérdida sin asumir riesgos |

| Si la dirección exige un plazo más corto, se deja por escrito la aceptación del riesgo | La decisión final es de negocio, pero informada y documentada |

| Mantener la monitorización reforzada durante 30 días tras la reconexión | Detecta una recuperación fallida pronto |



Director general: De acuerdo con la recuperación escalonada. ¿Cuándo tendremos los servicios críticos?

Coordinador: Si se cumplen los criterios de entrada, los servicios críticos pueden volver en 12 a 24 horas. Os informaré cada cuatro horas.

#### 6.7 Cierre y plan de acción

| Acción | Responsable | Plazo |

| --- | --- | --- |

| Expulsión coordinada del atacante | Admin. de sistemas / Redes | Hoy, tras la enumeración |

| Notificación inicial a la AEPD | DPD | Antes de las 72 h |

| Comunicación a clientes | DPD / Comunicación | Tras valorar el riesgo |

| Aviso a INCIBE-CERT y denuncia | Resp. de ciberseguridad / Jurídica | Hoy |

| Recuperación escalonada | Admin. de sistemas | 12 a 24 h tras la erradicación |

| Informe final y lecciones aprendidas | Resp. de ciberseguridad | 2 semanas |



### 7. Herramientas utilizadas y resultados obtenidos

| Herramienta | Uso en el trabajo | Apartado | Resultado esperado / obtenido |

| --- | --- | --- | --- |

| VirtualBox / VMware | Laboratorio aislado con instantáneas | 0, 4 | Entorno seguro y reversible: [completar] |

| OpenSSL | Cifrado, firma, certificado y Diffie-Hellman | 1 | Cifrado correcto, firma verificada y secretos coincidentes: [completar] |

| sha256sum / Get-FileHash | Cálculo de hashes | 1, 3 | Hash idéntico en original y copia: [completar] |

| Sysmon y Visor de eventos | Procesos y conexiones | 2 | Eventos ID 1 y 3 localizados: [completar] |

| ss, Get-NetTCPConnection | Conexiones activas | 2 | Proceso y destino identificados: [completar] |

| Wireshark | Captura y análisis de tráfico | 2, 3 | Patrón de beaconing visible: [completar] |

| VirusTotal, AbuseIPDB, urlscan.io, whois, dig | OSINT de IP, dominios y hashes | 2, 3 | Reputación y titularidad de los indicadores: [completar] |

| MXToolbox / analizador de cabeceras | Análisis del correo | 3 | Fallos de SPF, DKIM y DMARC: [completar] |

| EICAR y Microsoft Defender | Detección de fichero malicioso de prueba | 3 | Detección y evento 1116/1117: [completar] |

| oletools (olevba) | Análisis de macros | 3 | Macro extraída y marcada: [completar] |

| Autoruns, schtasks | Persistencia | 4 | Tarea de prueba localizada y eliminada: [completar] |

| Firewall de Windows, iptables | Bloqueo de IOC | 4 | Reglas activas y conexión bloqueada: [completar] |



### 8. Conclusiones

El factor humano es el punto de entrada más habitual. Un solo correo bien diseñado bastó para iniciar el incidente, por lo que la formación, el filtrado de correo (SPF, DKIM, DMARC) y la facilidad para reportar son medidas de alto retorno.

Sin procedimiento, la respuesta se improvisa. Disponer de roles, canales, plantillas y una ficha de registro desde el primer minuto reduce el tiempo de contención y evita errores como apagar un equipo y perder la RAM.

La evidencia hay que preservarla desde el principio. El orden de volatilidad, los hashes y la cadena de custodia permiten investigar con rigor y, si hace falta, presentar el caso ante la AEPD o un juzgado.

El hash SHA-256 es una herramienta sencilla y esencial: garantiza la integridad de las evidencias y sirve de IOC para localizar el malware en la red.

La contención debe equilibrar rapidez y eficacia. Expulsar al atacante a medias le permite volver; por eso se prioriza una expulsión coordinada tras enumerar la persistencia y las cuentas.

Una brecha de datos personales activa obligaciones legales con plazo. La evaluación temprana por el DPD y el reloj de 72 horas del RGPD condicionan la gestión desde que existe sospecha.

La recuperación no es una carrera. Restaurar antes de erradicar y rotar credenciales reinfecta los sistemas; la recuperación escalonada con criterios de entrada protege al negocio.

La ciberresiliencia (anticipar, resistir, recuperar y evolucionar) convierte el incidente en una mejora. Las lecciones aprendidas deben traducirse en medidas medibles.

Limitaciones del trabajo: el caso es hipotético y los indicadores (IP, dominios, tiempos y volúmenes) son ilustrativos. Las pruebas se realizaron en un laboratorio aislado con muestras inocuas (EICAR y macros de prueba), por lo que no reproducen la complejidad de un ataque real. Los plazos y obligaciones legales deben validarse siempre con el delegado de protección de datos y la asesoría jurídica.

### 9. Fuentes consultadas

Normativa

Reglamento (UE) 2016/679 (RGPD), arts. 4.12, 33 y 34. EUR-Lex.

Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD). BOE.

Reglamento (UE) 910/2014 (eIDAS) y Ley 6/2020, reguladora de determinados aspectos de los servicios electrónicos de confianza. BOE.

Real Decreto 311/2022, por el que se regula el Esquema Nacional de Seguridad. BOE.

Guías y estándares

AEPD. Guía para la gestión y notificación de brechas de datos personales. https://www.aepd.es

CCN-CERT, INCIBE y DSN. Guía Nacional de Notificación y Gestión de Ciberincidentes. https://www.ccn-cert.cni.es

NIST SP 800-61. Computer Security Incident Handling Guide. https://csrc.nist.gov/pubs/sp/800/61

NIST SP 800-160 Vol. 2. Developing Cyber-Resilient Systems. https://csrc.nist.gov

ISO/IEC 27035 (gestión de incidentes de seguridad de la información) e ISO/IEC 27037 (identificación, recopilación y preservación de evidencias digitales).

UNE 71505 y UNE 71506 (gestión y metodología de análisis forense de evidencias electrónicas).

RFC 3227. Guidelines for Evidence Collection and Archiving. https://www.rfc-editor.org/rfc/rfc3227

RFC 5737. IPv4 Address Blocks Reserved for Documentation. https://www.rfc-editor.org/rfc/rfc5737

MITRE ATT&CK. https://attack.mitre.org

Organismos CERT/CSIRT

INCIBE-CERT. https://www.incibe.es/incibe-cert

CCN-CERT. https://www.ccn-cert.cni.es

ENISA. https://www.enisa.europa.eu

FIRST. https://www.first.org

Herramientas y servicios

OpenSSL. https://www.openssl.org/docs

Microsoft Sysinternals (Sysmon, Autoruns, Process Monitor). https://learn.microsoft.com/sysinternals

Wireshark. https://www.wireshark.org

Wazuh. https://documentation.wazuh.com

oletools. https://github.com/decalage2/oletools

EICAR. https://www.eicar.org

VirusTotal, AbuseIPDB, urlscan.io, MXToolbox y abuse.ch (Feodo Tracker).