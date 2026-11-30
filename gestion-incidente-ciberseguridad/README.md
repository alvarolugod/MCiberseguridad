# Gestión de un incidente de ciberseguridad

## Campaña de phishing con sospecha de exfiltración de datos de clientes

**Trabajo práctico individual**

- **Alumno/a:** Álvaro Lugo

## Índice

1. [Prevención y concienciación](apartados/01-prevencion-y-concienciacion.md)
2. [Detección y auditoría](apartados/02-deteccion-y-auditoria.md)
3. [Investigación y análisis](apartados/03-investigacion-y-analisis.md)
4. [Respuesta y recuperación](apartados/04-respuesta-y-recuperacion.md)
5. [Notificación y organismos de respuesta](apartados/05-notificacion-y-organismos-de-respuesta.md)
6. [Simulación: reunión del equipo de respuesta](apartados/06-simulacion-reunion-del-equipo-de-respuesta.md)
7. [Herramientas utilizadas y resultados obtenidos](apartados/07-herramientas-utilizadas-y-resultados-obtenidos.md)
8. [Conclusiones](apartados/08-conclusiones.md)
9. [Fuentes consultadas](apartados/09-fuentes-consultadas.md)

## Introducción, alcance y entorno de pruebas

### Resumen del caso

Una empresa de unos 100 empleados ha sufrido un incidente de ciberseguridad. Varios trabajadores recibieron un correo que parecía enviado por el departamento de Recursos Humanos y uno de ellos abrió el adjunto y ejecutó un archivo malicioso. Después, el departamento de informática detectó conexiones sospechosas hacia IP externas, alertas del antivirus e intentos de acceso a carpetas compartidas. Se sospecha que se han podido extraer datos personales de clientes. La empresa no dispone de procedimiento formal de prevención ni de respuesta a incidentes.

En este trabajo actúo como **responsable del equipo de ciberseguridad** y elaboro el plan para prevenir, detectar, investigar, gestionar y documentar el incidente, desde su identificación hasta la recuperación.

### Metodología

El trabajo sigue el ciclo de vida de gestión de incidentes de **NIST SP 800-61** (preparación; detección y análisis; contención, erradicación y recuperación; actividad posincidente), alineado con **ISO/IEC 27035** y con la **Guía Nacional de Notificación y Gestión de Ciberincidentes** (CCN-CERT / INCIBE / DSN). Las técnicas del atacante se describen con el marco **MITRE ATT&CK**.

## Estructura del repositorio

```
.
├── README.md                  # portada, resumen del caso y metodología
├── apartados/                 # el trabajo, un archivo por apartado
│   ├── 01-prevencion-y-concienciacion.md
│   ├── 02-deteccion-y-auditoria.md
│   ├── 03-investigacion-y-analisis.md
│   ├── 04-respuesta-y-recuperacion.md
│   ├── 05-notificacion-y-organismos-de-respuesta.md
│   ├── 06-simulacion-reunion-del-equipo-de-respuesta.md
│   ├── 07-herramientas-utilizadas-y-resultados-obtenidos.md
│   ├── 08-conclusiones.md
│   └── 09-fuentes-consultadas.md
├── capturas/                  # evidencias de las pruebas, una carpeta por apartado
│   ├── 01-prevencion/
│   ├── 02-deteccion/
│   ├── 03-investigacion/
│   ├── 04-respuesta/
│   └── 05-notificacion/
└── docs/                      # documento técnico original (.docx)
```

Las capturas se nombran con el número del apartado al que pertenecen (por ejemplo, `3.7-hash-02.png` es la segunda captura del apartado 3.7).
