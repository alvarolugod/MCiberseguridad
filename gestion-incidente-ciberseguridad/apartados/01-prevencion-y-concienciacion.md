[← Portada](../README.md) · [Índice](../README.md#índice) · [2. Detección y auditoría →](02-deteccion-y-auditoria.md)

# 1. Prevención y concienciación

## 1.1 Principales riesgos y amenazas

| Amenaza / riesgo                | Cómo se manifiesta en este caso                                                  | Impacto         | Probabilidad |
|---------------------------------|----------------------------------------------------------------------------------|-----------------|--------------|
| Phishing y spear phishing       | Correo que suplanta a Recursos Humanos con adjunto malicioso (MITRE T1566.001)   | Alto            | Alta         |
| Ejecución por parte del usuario | Un empleado abre el documento y ejecuta el archivo (T1204.002)                   | Alto            | Alta         |
| Malware / acceso remoto         | Conexiones salientes hacia IP externas, posible canal de mando y control (T1071) | Alto            | Media-alta   |
| Movimiento lateral              | Intentos de acceso a carpetas compartidas (T1135, T1021.002)                     | Alto            | Media        |
| Exfiltración de datos           | Posible salida de datos personales de clientes (T1041)                           | Muy alto (RGPD) | Media        |
| Robo de credenciales            | Uso de cuentas legítimas para ampliar el acceso (T1078)                          | Alto            | Media        |
| Ransomware como evolución       | El mismo acceso inicial se puede monetizar cifrando los servidores               | Muy alto        | Media        |
| Fallo de gestión                | Ausencia de procedimientos, roles y canales de comunicación                      | Alto            | Cierta       |

**Vulnerabilidades organizativas detectadas:** falta de formación del personal, ausencia de procedimiento de respuesta, permisos probablemente excesivos en carpetas compartidas, posible ausencia de doble factor (MFA), monitorización insuficiente y copias de seguridad no verificadas.

## 1.2 Normas de seguridad para los puestos de trabajo

**Identidad y acceso**

1.  Contraseñas únicas y largas (mínimo 14 caracteres o frase de paso) gestionadas con un gestor de contraseñas corporativo.

2.  Autenticación multifactor (MFA) obligatoria en correo, VPN y aplicaciones con datos de clientes.

3.  Principio de mínimo privilegio: los usuarios no son administradores locales y los permisos sobre carpetas compartidas se revisan trimestralmente.

**Equipo**

4.  Sistema operativo y aplicaciones actualizados (parcheo automático, con plazo máximo para vulnerabilidades críticas).

5.  Antivirus/EDR activo y gestionado de forma centralizada; el usuario no puede desactivarlo.

6.  Cifrado de disco (BitLocker/LUKS) en todos los portátiles.

7.  Bloqueo automático de pantalla a los 5 minutos y bloqueo manual al ausentarse.

8.  Macros de Office bloqueadas por defecto en documentos procedentes de Internet o del correo.

**Correo y navegación**

9.  No abrir adjuntos ni enlaces inesperados; ante la duda, verificar por otro canal (teléfono o presencial).

10. Pasarela de correo con filtrado antispam/antimalware y registros SPF, DKIM y DMARC en el dominio corporativo.

11. Botón de «Reportar phishing» en el cliente de correo.

**Datos**

12. Los datos de clientes solo se guardan en las ubicaciones autorizadas, nunca en equipos personales ni en servicios en la nube no aprobados.

13. Copias de seguridad con regla 3-2-1 (3 copias, 2 soportes, 1 fuera de línea o inmutable) y prueba de restauración semestral.

14. Uso de dispositivos USB restringido por política.

**Comportamiento**

15. Cualquier sospecha se comunica de inmediato al canal de incidencias, sin miedo a sanción: quien avisa pronto reduce el daño.

## 1.3 Plan de formación y concienciación

**Objetivo:** reducir la probabilidad de que un empleado ejecute contenido malicioso y aumentar la rapidez con la que se comunica una sospecha.

| Fase                  | Acción                                                                                                           | Destinatarios                                 | Frecuencia                |
|-----------------------|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------------------|
| 1\. Arranque          | Sesión presencial de 60 min: caso real de este incidente, cómo reconocer un phishing y cómo reportarlo           | Toda la plantilla                             | Una vez, en el primer mes |
| 2\. Incorporación     | Módulo obligatorio de ciberseguridad en el proceso de acogida                                                    | Nuevas incorporaciones                        | En cada alta              |
| 3\. Refuerzo          | Microcápsulas de 5 min (vídeo o infografía) y consejo del mes por correo                                         | Toda la plantilla                             | Mensual                   |
| 4\. Simulacros        | Campañas de phishing simulado (por ejemplo con GoPhish en entorno controlado y con autorización de la dirección) | Toda la plantilla                             | Trimestral                |
| 5\. Perfiles críticos | Formación específica sobre fraude del CEO, facturas falsas y protección de datos personales                      | RRHH, finanzas, dirección, administradores TI | Semestral                 |
| 6\. Evaluación        | Test final y encuesta de satisfacción                                                                            | Toda la plantilla                             | Anual                     |

**Indicadores de éxito (KPI):** porcentaje de empleados que hacen clic en el simulacro (objetivo: bajar del 20 % al 5 %), porcentaje que reporta el correo (objetivo: superar el 60 %), tiempo medio entre recepción y reporte, y porcentaje de plantilla formada.

![Captura 1.3-formacion-01](../capturas/01-prevencion/1.3-formacion-01.jpeg)

**Guía de buenas prácticas (resumen de una página para el empleado):**

| Antes de hacer clic                       | Si lo has abierto                                              | Buenos hábitos                  |
|-------------------------------------------|----------------------------------------------------------------|---------------------------------|
| Comprueba el remitente real y el dominio  | Desconecta el cable de red o el wifi, **no apagues** el equipo | Contraseñas únicas y MFA        |
| Desconfía de la urgencia y de los premios | Avisa a Informática por teléfono                               | Actualiza cuando se te pida     |
| Verifica por otro canal (llamada)         | No borres el correo: es evidencia                              | Bloquea el equipo al levantarte |
| Pasa el ratón sobre los enlaces           | Anota qué hiciste y a qué hora                                 | Reporta, aunque no estés seguro |

## 1.5 Fundamentos criptográficos y su utilidad en la empresa

**Cifrado simétrico.** Usa la **misma clave** para cifrar y descifrar (AES-256, ChaCha20). Es muy rápido y adecuado para cifrar grandes volúmenes: discos (BitLocker), copias de seguridad, ficheros con datos de clientes. Su problema es cómo compartir la clave de forma segura. *En el caso:* si los datos de clientes hubieran estado cifrados y la clave protegida, la exfiltración habría tenido un impacto mucho menor (y podría eximir de comunicar la brecha a los afectados, art. 34.3 RGPD).

**Cifrado asimétrico.** Usa un **par de claves**: la pública cifra o verifica y la privada descifra o firma (RSA, curvas elípticas). Resuelve la distribución de claves, pero es más lento, por lo que en la práctica se emplea para intercambiar una clave simétrica. *En el caso:* permite enviar información a otra persona (por ejemplo, evidencias al CERT) sin haber compartido antes una clave secreta.

**Funciones hash.** Transforman cualquier dato en una huella de longitud fija (SHA-256) que es irreversible y cambia por completo si se modifica un solo bit. Garantizan la **integridad**. MD5 y SHA-1 están obsoletos. *En el caso:* demuestran que una evidencia no se ha alterado y sirven para identificar el malware (IOC).

**Certificados digitales.** Documentos X.509 que vinculan una clave pública con una identidad (dominio, persona u organización) y están firmados por una autoridad de certificación. Son la base del candado HTTPS. *En el caso:* permiten verificar que un portal de la empresa es legítimo y no una copia del atacante.

**Firma electrónica.** Se calcula el hash del documento y se cifra con la clave privada del firmante; cualquiera puede verificarla con la clave pública. Aporta **autenticidad, integridad y no repudio**. En la UE está regulada por el Reglamento eIDAS (UE) 910/2014 y en España por la Ley 6/2020. *En el caso:* firmar los informes de incidente y las actas de cadena de custodia.

**PKI (infraestructura de clave pública).** Conjunto de autoridades de certificación (CA), autoridades de registro (RA), políticas, listas de revocación (CRL/OCSP) y certificados que hace posible confiar en las claves públicas. *En el caso:* la empresa debería usar certificados de una CA fiable y poder **revocar** los certificados de equipos o usuarios comprometidos.

**Diffie-Hellman.** Protocolo de **acuerdo de clave**: dos partes generan un secreto compartido a través de un canal inseguro sin transmitirlo. Su variante efímera (DHE/ECDHE) aporta *secreto perfecto hacia adelante* en TLS, de modo que descifrar una sesión hoy no permite descifrar las anteriores. *En el caso:* las comunicaciones del atacante (y las nuestras) suelen ir sobre TLS, por lo que su análisis requiere mirar metadatos (IP, dominio SNI, volumen) y no el contenido.

| Técnica           | Clave                           | Garantiza                                 | Ejemplo        | Uso en la empresa                            |
|-------------------|---------------------------------|-------------------------------------------|----------------|----------------------------------------------|
| Simétrico         | Una compartida                  | Confidencialidad                          | AES-256        | Discos y copias de seguridad                 |
| Asimétrico        | Pública y privada               | Confidencialidad y distribución de claves | RSA, ECC       | Intercambio seguro de claves, correo cifrado |
| Hash              | Ninguna                         | Integridad                                | SHA-256        | Evidencias, detección de malware             |
| Firma electrónica | Privada firma, pública verifica | Autenticidad, integridad, no repudio      | RSA + SHA-256  | Informes y actas                             |
| Certificado / PKI | Par de claves + CA              | Confianza en la identidad                 | X.509          | HTTPS, VPN, wifi corporativa                 |
| Diffie-Hellman    | Efímeras                        | Acuerdo de clave seguro                   | ECDHE / X25519 | TLS, VPN                                     |

## 1.6 Pruebas prácticas de criptografía (VM-LIN-01 con OpenSSL)

*Para que el trabajo no fuese tan largo he hecho en la misma captura diferentes pruebas.*

### Cifrado simétrico (AES-256)

En esta prueba compruebo el funcionamiento del **cifrado simétrico**, en el que se utiliza la misma clave para cifrar y para descifrar. Creo un fichero con datos ficticios de clientes y lo cifro con el algoritmo **AES-256** protegido con una contraseña. A continuación muestro el contenido del fichero cifrado, que resulta ilegible, y lo descifro con la misma contraseña para recuperar el texto original. Con ello se demuestra que, si los datos de clientes estuvieran cifrados, un atacante que los exfiltrase no podría leerlos sin la clave.

### Cifrado asimétrico (RSA)

Aquí pruebo el **cifrado asimétrico**, que utiliza un par de claves. Genero un par de claves **RSA de 3072 bits** (una privada y una pública), cifro un mensaje con la clave pública y lo descifro con la privada. Esto ilustra cómo se puede enviar información confidencial, por ejemplo evidencias al CERT, sin haber compartido antes ninguna clave secreta: cualquiera puede cifrar con la clave pública, pero solo el titular de la privada puede leer el mensaje.

### Función hash y efecto avalancha

Esta prueba muestra cómo funciona una **función hash**. Calculo el **SHA-256** de un fichero de texto con el contenido «informe v1», lo modifico cambiando un solo carácter («informe v2») y calculo de nuevo el hash. Los dos resultados son completamente distintos, lo que se conoce como **efecto avalancha**. Esta propiedad permite detectar cualquier alteración de un archivo y es la base para garantizar la integridad de las evidencias y para identificar malware mediante su huella.

### Firma digital y verificación

En esta prueba compruebo cómo la **firma digital** garantiza la integridad y la autenticidad de un documento. Firmo el fichero con la clave privada generada anteriormente y verifico la firma con la clave pública, lo que da como resultado Verified OK. Después modifico el documento añadiéndole una línea y repito la verificación, que ahora falla con el mensaje Verification failure. Se demuestra así que cualquier cambio posterior a la firma queda detectado, lo que es útil para informes de incidente y actas de cadena de custodia.

### Certificado digital autofirmado

Genero un certificado digital X.509 autofirmado para el nombre intranet.empresa.example y consulto su contenido. En la captura se observan el emisor (Issuer), el sujeto (Subject), el periodo de validez y la clave pública. Al estar autofirmado, emisor y sujeto coinciden, por lo que ninguna autoridad de certificación avala su identidad; por eso un navegador mostraría una advertencia. En una empresa real se usaría un certificado emitido por una CA de confianza dentro de una PKI, que además permitiría revocarlo si el equipo o el servidor se vieran comprometidos.

![Captura 1.6-criptografia-01](../capturas/01-prevencion/1.6-criptografia-01.png)

![Captura 1.6-criptografia-02](../capturas/01-prevencion/1.6-criptografia-02.png)

![Captura 1.6-criptografia-03](../capturas/01-prevencion/1.6-criptografia-03.png)

![Captura 1.6-criptografia-04](../capturas/01-prevencion/1.6-criptografia-04.png)

### Acuerdo de clave Diffie-Hellman (variante X25519)

Por último, simulo un acuerdo de clave Diffie-Hellman en su variante de curva elíptica (X25519) entre dos participantes ficticios, Alicia y Beto. Cada uno genera su par de claves, intercambian únicamente las claves públicas y calculan por su cuenta el secreto compartido. Compruebo con sha256sum que ambos secretos son idénticos, lo que demuestra que dos partes pueden acordar una clave sin enviarla por el canal. Este mecanismo es el que utiliza TLS para establecer conexiones seguras con secreto perfecto hacia adelante.

![Captura 1.6-criptografia-05](../capturas/01-prevencion/1.6-criptografia-05.png)

---
[← Portada](../README.md) · [Índice](../README.md#índice) · [2. Detección y auditoría →](02-deteccion-y-auditoria.md)
