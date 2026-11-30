[← 2. Detección y auditoría](02-deteccion-y-auditoria.md) · [Índice](../README.md#índice) · [4. Respuesta y recuperación →](04-respuesta-y-recuperacion.md)

# 3. Investigación y análisis

## 3.1 Evidencias que sería necesario recopilar

Se recogen siguiendo el **orden de volatilidad** (RFC 3227): primero lo que se pierde antes.

| Orden | Evidencia                                                                                          | Por qué es importante                                                | Cómo se obtiene                                                                  |
|-------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------|
| 1     | **Memoria RAM** del equipo comprometido                                                            | Contiene procesos, conexiones, claves y malware que no está en disco | WinPmem, FTK Imager o DumpIt (en VM: fichero de estado de la máquina suspendida) |
| 2     | Estado de red y procesos en ejecución                                                              | Conexiones activas, tabla ARP, procesos hijos                        | netstat, Get-NetTCPConnection, Get-Process, TCPView                              |
| 3     | **Imagen forense del disco**                                                                       | Ficheros, registro, persistencia, ficheros borrados                  | FTK Imager, dd / dc3dd con bloqueador de escritura                               |
| 4     | **Correo original** (.eml con cabeceras completas) y adjunto                                       | Origen del ataque y muestra del malware                              | Exportar desde el cliente o la pasarela, sin reenviar                            |
| 5     | **Archivo ejecutado** y sus artefactos (Prefetch, Amcache, tareas, claves Run)                     | Qué se ejecutó y cómo persiste                                       | Copia desde la imagen forense                                                    |
| 6     | **Registros**: Windows (.evtx), Sysmon, antivirus/EDR, cortafuegos, proxy, DNS, servidor de correo | Reconstrucción de la línea temporal                                  | Exportación al SIEM o a medio de solo lectura                                    |
| 7     | **Capturas de tráfico** (PCAP)                                                                     | Destinos, volumen y patrones de las conexiones                       | Wireshark / tcpdump en el punto de salida                                        |
| 8     | Copias de seguridad y snapshots                                                                    | Punto limpio de restauración y comparación                           | Inventario de copias disponibles                                                 |
| 9     | **Testimonios** del empleado y de los receptores del correo                                        | Qué hicieron, cuándo y qué vieron                                    | Entrevista estructurada y firmada                                                |

## 3.2 Preservación de la integridad de las evidencias

1.  **No apagar** el equipo infectado: se aísla de la red y se captura primero la RAM.

2.  **Trabajar siempre sobre copias**: el original se sella y se analiza solo la copia forense.

3.  Usar **bloqueador de escritura** (hardware o modo solo lectura) al adquirir discos.

4.  Calcular el **hash SHA-256 en el momento de la adquisición** y de nuevo tras cada copia o traslado; deben coincidir siempre.

5.  Guardar los originales en un **soporte cifrado**, con acceso restringido y registrado.

6.  **Sincronizar y documentar la hora** de los equipos (NTP) y anotar cualquier desfase.

7.  Registrar **cada acción** (quién, qué, cuándo, con qué herramienta) para que el proceso sea reproducible.

8.  Seguir ISO/IEC 27037 y las normas UNE 71505 y 71506 sobre gestión y análisis forense de evidencias electrónicas, de modo que puedan ser admitidas en un procedimiento legal.

**Prueba 3.2.1: integridad de una evidencia tras copiarla.**

![Captura 3.2-integridad-01](../capturas/03-investigacion/3.2-integridad-01.png)

![Captura 3.2-integridad-02](../capturas/03-investigacion/3.2-integridad-02.png)

En un caso real, lo primero que se captura es la memoria RAM con herramientas como WinPmem o FTK Imager, antes de apagar o aislar el equipo. En el laboratorio no se ha realizado esta adquisición, ya que las máquinas virtuales no contienen evidencias reales.

## 3.3 Investigación del correo electrónico

**Procedimiento:**

1.  Exportar el mensaje original (.eml) sin reenviarlo ni abrir enlaces.

2.  Examinar las **cabeceras completas**: se leen de abajo hacia arriba en la cadena Received para seguir el recorrido real.

3.  Comparar From, Return-Path y Reply-To.

4.  Revisar el resultado de **SPF, DKIM y DMARC** en Authentication-Results.

5.  Analizar el dominio del remitente (antigüedad, parecido con el real) y los enlaces del cuerpo sin visitarlos.

6.  Buscar el mismo remitente, asunto o adjunto en todos los buzones para localizar a todos los receptores.

**Indicadores de phishing detectados:**

| Indicador             | Hallazgo                                                | Interpretación                                                  |
|-----------------------|---------------------------------------------------------|-----------------------------------------------------------------|
| Dominio del remitente | empresa-rrhh.example frente al legítimo empresa.example | Typosquatting: suplantación por dominio parecido                |
| SPF                   | fail                                                    | La IP emisora no está autorizada por el dominio                 |
| DKIM                  | none                                                    | El mensaje no está firmado                                      |
| DMARC                 | fail                                                    | El dominio del remitente no supera la política de autenticación |
| Return-Path           | Dominio distinto al de From                             | Infraestructura de envío ajena a la empresa                     |
| Reply-To              | Buzón gratuito externo                                  | Las respuestas van al atacante                                  |
| Asunto                | Urgencia y petición de abrir adjunto                    | Ingeniería social                                               |
| IP de origen          | 198.51.100.23                                           | Se investiga con OSINT (apartado 2.5)                           |

**Prueba 3.3.1: análisis de cabeceras.**

![Captura 3.3-correo-01](../capturas/03-investigacion/3.3-correo-01.png)

![Captura 3.3-correo-02](../capturas/03-investigacion/3.3-correo-02.png)

Pego las cabeceras del correo en el analizador de MXToolbox, que las verifica con consultas DNS. El resultado muestra fallos en las cinco comprobaciones de autenticación: SPF (autenticación y alineación), DKIM (autenticación y alineación) y DMARC, para el que ni siquiera existe registro. Esto significa que el dominio empresa-rrhh.example no ha autorizado el envío desde la IP 198.51.100.23, que el mensaje no está firmado y que no se puede verificar su origen. Junto con el dominio parecido al legítimo, el Reply-To hacia un buzón gratuito y el asunto urgente, confirma que se trata de un correo de phishing con suplantación del departamento de RR. HH. Al ser el dominio ficticio, el resultado es el esperable en el laboratorio; en un caso real permitiría además identificar qué configuración de autenticación le falta a la empresa para evitar la suplantación de su propio dominio.

![Captura 3.3-correo-03](../capturas/03-investigacion/3.3-correo-03.png)

## 3.4 Investigación del archivo malicioso

**Enfoque: primero análisis estático (sin ejecutar) y después, si hace falta, análisis dinámico en un entorno aislado.**

| Etapa             | Qué se hace                                                           | Herramientas                                                                       |
|-------------------|-----------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Identificación    | Tipo real del fichero, tamaño, hashes                                 | file, sha256sum, md5sum                                                            |
| Análisis estático | Metadatos, cadenas legibles, macros, URL incrustadas                  | exiftool, strings, olevba / oledump (oletools)                                     |
| Reputación        | Consulta por **hash** (no se sube material confidencial)              | VirusTotal, Hybrid Analysis                                                        |
| Análisis dinámico | Ejecución en VM aislada observando procesos, registro, ficheros y red | Sandbox (Any.Run, CAPE/Cuckoo en laboratorio), Process Monitor, Regshot, Wireshark |
| Resultado         | IOC extraídos: hashes, dominios, IP, claves de registro, mutex        | Tabla de IOC (apartado 2.5)                                                        |

**Prueba 3.4.1: detección de un fichero malicioso de prueba (EICAR).**

Descargo el fichero de prueba EICAR desde la web oficial (eicar.org) en VM-WIN-01. El antivirus debe detectarlo y ponerlo en cuarentena de inmediato; consulto el evento en el registro de Microsoft Defender (eventos 1116 y 1117 en Microsoft-Windows-Windows Defender/Operational).

![Captura 3.4-archivo-01](../capturas/03-investigacion/3.4-archivo-01.png)

**Prueba 3.4.2: análisis estático del archivo.**

Utilizo el fichero de prueba EICAR como sustituto del adjunto malicioso del correo. Lo analizo sin ejecutarlo: file determina el tipo real según su contenido, ls -l y exiftool aportan tamaño y metadatos, strings muestra el texto legible, xxd el volcado hexadecimal y sha256sum su huella. El hash obtenido se utiliza como IOC del adjunto y como identificador de la evidencia E-004. Si el adjunto hubiera sido un documento de Office con macros, se aplicaría además olevba (del paquete oletools), que extrae el código de la macro y marca indicadores como la ejecución automática al abrir (AutoOpen), comandos de shell o descargas, que son señales típicas de un adjunto malicioso.

![Captura 3.4-archivo-02](../capturas/03-investigacion/3.4-archivo-02.png)

![Captura 3.4-archivo-03](../capturas/03-investigacion/3.4-archivo-03.png)

## 3.5 Análisis de las conexiones sospechosas

**Preguntas que debe responder el análisis:** ¿qué equipo y qué proceso originan la conexión?, ¿hacia dónde?, ¿con qué periodicidad?, ¿cuántos datos salieron? y ¿hay más equipos implicados?

| Técnica                  | Qué busco                                                                         | Dónde                                      |
|--------------------------|-----------------------------------------------------------------------------------|--------------------------------------------|
| Correlación proceso-red  | Qué proceso abrió la conexión                                                     | Sysmon ID 3, Get-NetTCPConnection          |
| Detección de *beaconing* | Conexiones a intervalos regulares (por ejemplo, cada 60 s) hacia el mismo destino | Wireshark (I/O Graph), Zeek, SIEM          |
| Estimación de volumen    | Bytes enviados al destino frente a la media de la empresa                         | Cortafuegos, *Statistics \> Conversations* |
| Análisis DNS             | Dominios nuevos, subdominios largos (posible túnel DNS)                           | Registros DNS                              |
| Movimiento lateral       | Accesos SMB (445) a otros equipos, eventos 4624 tipo 3, 5140/5145                 | Logs del servidor de ficheros              |
| Línea temporal           | Orden de los eventos desde el correo hasta la salida de datos                     | Tabla siguiente                            |

**Línea temporal reconstruida**

| Hora        | Evento                                            | Fuente                         |
|-------------|---------------------------------------------------|--------------------------------|
| T0          | Llegada del correo a los buzones                  | Pasarela de correo             |
| T0 + 50 min | El usuario abre el adjunto y ejecuta el archivo   | Sysmon ID 1 / evento 4688      |
| T0 + 51 min | Primera conexión saliente hacia 203.0.113.45      | Sysmon ID 3 / cortafuegos      |
| T0 + 1 h    | Conexiones periódicas (beaconing) cada 60 s       | Cortafuegos / PCAP             |
| T0 + 3 h    | Intentos de acceso a carpetas compartidas         | Eventos 5140/5145 del servidor |
| T0 + 4 h    | Alertas del antivirus y detección por informática | Antivirus / SOC                |
| T0 + 5 h    | Aislamiento del equipo y apertura del incidente   | Ficha INC-2026-001             |

## 3.6 Cadena de custodia

La cadena de custodia documenta **quién tuvo la evidencia, cuándo, dónde, para qué y en qué estado**, de forma ininterrumpida desde su obtención hasta su destrucción o entrega. Cada evidencia tiene un identificador único, un hash y un registro de todos los traspasos.

**Modelo de formulario (un registro por evidencia):**

| Campo                     | Contenido                                                           |
|---------------------------|---------------------------------------------------------------------|
| ID de evidencia           | E-001                                                               |
| ID del incidente          | INC-2026-001                                                        |
| Descripción               | Volcado de memoria RAM del equipo del usuario afectado              |
| Origen                    | Equipo \[nombre\], n.º de serie \[XXXX\], ubicación \[planta/sala\] |
| Fecha y hora de obtención | \[dd/mm/aaaa hh:mm\] (zona horaria y desfase respecto a NTP)        |
| Obtenida por              | \[Nombre y cargo\]                                                  |
| Método y herramienta      | WinPmem v\[x\], conectado desde USB de solo lectura                 |
| Hash SHA-256              | \[hash\]                                                            |
| Almacenamiento            | Disco externo cifrado n.º \[X\], armario con llave en \[ubicación\] |
| Estado                    | Sellada, original sin modificar                                     |

**Registro de traspasos:**

| Fecha y hora    | Entrega                    | Recibe                     | Motivo              | Hash verificado | Firmas                |
|-----------------|----------------------------|----------------------------|---------------------|-----------------|-----------------------|
| \[dd/mm hh:mm\] | \[Responsable de captura\] | \[Analista forense\]       | Análisis de memoria | Sí, coincide    | \[firma\] / \[firma\] |
| \[dd/mm hh:mm\] | \[Analista forense\]       | \[Custodio de evidencias\] | Almacenamiento      | Sí, coincide    | \[firma\] / \[firma\] |

**Evidencias registradas en el caso:** E-001 (RAM), E-002 (imagen de disco), E-003 (correo .eml), E-004 (adjunto malicioso), E-005 (logs de cortafuegos y proxy), E-006 (registros de eventos de Windows y Sysmon), E-007 (captura PCAP).

## 3.7 Cálculo del hash SHA-256 de un archivo y su utilidad

**Cálculo:**

sha256sum eicar.com.txt

![Captura 3.4-archivo-03](../capturas/03-investigacion/3.4-archivo-03.png)

Como comprobación, el SHA-256 conocido del fichero EICAR estándar de 68 bytes es 275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f. Si mi resultado coincide, el fichero no se ha alterado (si no coincide, normalmente se ha añadido un salto de línea al guardarlo).

**Utilidad en la gestión del incidente:**

- **Integridad de las evidencias:** demuestra que no se han modificado desde su adquisición (cadena de custodia).

- **Identificación del malware:** el hash es un IOC que se busca en toda la red (EDR, SIEM) y en bases de reputación.

- **Intercambio seguro de información:** permite compartir con un CERT el identificador de la muestra sin enviar el fichero.

- **Detección de duplicados y verificación de descargas y copias de seguridad.**

**Limitación:** cambiar un solo byte produce otro hash, por lo que el malware polimórfico evade la detección solo por hash. Se complementa con reglas YARA, hashes difusos (ssdeep) y análisis de comportamiento.

**3.8 consulta de reputación por hash.**

Busco en VirusTotal el SHA-256 del fichero EICAR, que en el laboratorio hace de adjunto malicioso. La búsqueda se hace únicamente por el hash, sin subir el fichero, de modo que no se comparte la muestra con terceros. Esta es la práctica recomendada con muestras de un incidente real, ya que un fichero subido puede ser descargado por otros usuarios y alertar al atacante de que ha sido descubierto.

![Captura 3.7-hash-01](../capturas/03-investigacion/3.7-hash-01.png)

![Captura 3.7-hash-02](../capturas/03-investigacion/3.7-hash-02.png)

VirusTotal reconoce el hash: 64 de los 66 motores antivirus lo detectan, con la etiqueta de amenaza virus.eicar/test y las familias eicar y test. Cada fabricante lo nombra a su manera (por ejemplo, EICAR_Test_File, Misc.Eicar-Test-File o TestFile/Win32.EICAR), lo que muestra que el mismo fichero recibe nombres distintos según el proveedor y que, en un incidente real, conviene registrar varios. La propia plataforma indica que se trata de una cadena de prueba inofensiva, y las etiquetas de comportamiento que aparecen en la ficha (como powershell o via-tor) son metadatos automáticos de sandboxes que no corresponden a una acción real de este fichero. El nombre con el que se subió (eicar.pdf) no coincide con el que tiene en mi equipo (eicar.com.txt), lo que confirma que el hash identifica el contenido y no el nombre: renombrar un archivo no cambia su huella, pero modificar un solo byte sí.

Este resultado ilustra dos conclusiones para la gestión del incidente. La primera es que el hash permite verificar rápidamente si un adjunto es conocido y compartirlo como IOC sin enviar el fichero. La segunda es su límite: no todos los motores coinciden (aquí 64 de 66) y un malware nuevo o personalizado, que nadie haya subido antes, aparecería como «no encontrado» aunque fuese malicioso. Por eso la reputación por hash se combina con el análisis estático, el análisis de comportamiento y las reglas YARA.

**3.8 seguimiento del flujo TCP.**

Para saber qué hay dentro de una de las conexiones y no solo que existen, abro en Wireshark la evidencia captura_beacon.pcapng y aplico el filtro http.request && ip.src == 10.10.10.30. A continuación selecciono la primera petición GET /beacon y utilizo la opción *Seguir \> Flujo TCP*, que reconstruye la conversación completa entre el equipo Windows y el servidor.

![Captura 3.7-hash-03](../capturas/03-investigacion/3.7-hash-03.png)

El flujo TCP muestra la petición GET /beacon HTTP/1.1 dirigida al host 10.10.10.100:8080, junto con la respuesta del servidor. En las cabeceras destaca el campo User-Agent, que identifica el programa que realiza la petición y contiene WindowsPowerShell. Esto indica que el tráfico no procede de un navegador web, sino de un script de PowerShell, lo que coincide con el proceso powershell.exe registrado por Sysmon (evento ID 3). Cruzar ambas fuentes, la red (Wireshark) y el equipo (Sysmon), permite atribuir la conexión a un proceso concreto, que es la forma de confirmar que una comunicación es sospechosa y no tráfico normal de un usuario.

Este detalle es relevante para la gestión del incidente porque un User-Agent poco habitual, o propio de herramientas de scripting, es un indicador que se puede convertir en regla de detección: una alerta en el proxy o el SIEM cuando un equipo de usuario realice peticiones web con ese identificador hacia destinos que no son de la empresa. Hay que tener en cuenta que el User-Agent lo controla quien genera el tráfico y un atacante puede falsificarlo, por lo que se usa como pista y nunca como prueba única.

---
[← 2. Detección y auditoría](02-deteccion-y-auditoria.md) · [Índice](../README.md#índice) · [4. Respuesta y recuperación →](04-respuesta-y-recuperacion.md)
