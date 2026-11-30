[← 6. Simulación: reunión del equipo de respuesta](06-simulacion-reunion-del-equipo-de-respuesta.md) · [Índice](../README.md#índice) · [8. Conclusiones →](08-conclusiones.md)

# 7. Herramientas utilizadas y resultados obtenidos

| Herramienta                                   | Uso en el trabajo                            | Apartado | Resultado esperado / obtenido                                             |
|-----------------------------------------------|----------------------------------------------|----------|---------------------------------------------------------------------------|
| VirtualBox / VMware                           | Laboratorio aislado con instantáneas         | 0, 4     | Entorno seguro y reversible: \[completar\]                                |
| OpenSSL                                       | Cifrado, firma, certificado y Diffie-Hellman | 1        | Cifrado correcto, firma verificada y secretos coincidentes: \[completar\] |
| sha256sum / Get-FileHash                      | Cálculo de hashes                            | 1, 3     | Hash idéntico en original y copia: \[completar\]                          |
| Sysmon y Visor de eventos                     | Procesos y conexiones                        | 2        | Eventos ID 1 y 3 localizados: \[completar\]                               |
| ss, Get-NetTCPConnection                      | Conexiones activas                           | 2        | Proceso y destino identificados: \[completar\]                            |
| Wireshark                                     | Captura y análisis de tráfico                | 2, 3     | Patrón de beaconing visible: \[completar\]                                |
| VirusTotal, AbuseIPDB, urlscan.io, whois, dig | OSINT de IP, dominios y hashes               | 2, 3     | Reputación y titularidad de los indicadores: \[completar\]                |
| MXToolbox / analizador de cabeceras           | Análisis del correo                          | 3        | Fallos de SPF, DKIM y DMARC: \[completar\]                                |
| EICAR y Microsoft Defender                    | Detección de fichero malicioso de prueba     | 3        | Detección y evento 1116/1117: \[completar\]                               |
| oletools (olevba)                             | Análisis de macros                           | 3        | Macro extraída y marcada: \[completar\]                                   |
| Autoruns, schtasks                            | Persistencia                                 | 4        | Tarea de prueba localizada y eliminada: \[completar\]                     |
| Firewall de Windows, iptables                 | Bloqueo de IOC                               | 4        | Reglas activas y conexión bloqueada: \[completar\]                        |

---
[← 6. Simulación: reunión del equipo de respuesta](06-simulacion-reunion-del-equipo-de-respuesta.md) · [Índice](../README.md#índice) · [8. Conclusiones →](08-conclusiones.md)
