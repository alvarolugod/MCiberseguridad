[← 7. Herramientas utilizadas y resultados obtenidos](07-herramientas-utilizadas-y-resultados-obtenidos.md) · [Índice](../README.md#índice) · [9. Fuentes consultadas →](09-fuentes-consultadas.md)

# 8. Conclusiones

1.  **El factor humano es el punto de entrada más habitual.** Un solo correo bien diseñado bastó para iniciar el incidente, por lo que la formación, el filtrado de correo (SPF, DKIM, DMARC) y la facilidad para reportar son medidas de alto retorno.

2.  **Sin procedimiento, la respuesta se improvisa.** Disponer de roles, canales, plantillas y una ficha de registro desde el primer minuto reduce el tiempo de contención y evita errores como apagar un equipo y perder la RAM.

3.  **La evidencia hay que preservarla desde el principio.** El orden de volatilidad, los hashes y la cadena de custodia permiten investigar con rigor y, si hace falta, presentar el caso ante la AEPD o un juzgado.

4.  **El hash SHA-256 es una herramienta sencilla y esencial**: garantiza la integridad de las evidencias y sirve de IOC para localizar el malware en la red.

5.  **La contención debe equilibrar rapidez y eficacia.** Expulsar al atacante a medias le permite volver; por eso se prioriza una expulsión coordinada tras enumerar la persistencia y las cuentas.

6.  **Una brecha de datos personales activa obligaciones legales con plazo.** La evaluación temprana por el DPD y el reloj de 72 horas del RGPD condicionan la gestión desde que existe sospecha.

7.  **La recuperación no es una carrera.** Restaurar antes de erradicar y rotar credenciales reinfecta los sistemas; la recuperación escalonada con criterios de entrada protege al negocio.

8.  **La ciberresiliencia (anticipar, resistir, recuperar y evolucionar) convierte el incidente en una mejora.** Las lecciones aprendidas deben traducirse en medidas medibles.

**Limitaciones del trabajo:** el caso es hipotético y los indicadores (IP, dominios, tiempos y volúmenes) son ilustrativos. Las pruebas se realizaron en un laboratorio aislado con muestras inocuas (EICAR y macros de prueba), por lo que no reproducen la complejidad de un ataque real. Los plazos y obligaciones legales deben validarse siempre con el delegado de protección de datos y la asesoría jurídica.

---
[← 7. Herramientas utilizadas y resultados obtenidos](07-herramientas-utilizadas-y-resultados-obtenidos.md) · [Índice](../README.md#índice) · [9. Fuentes consultadas →](09-fuentes-consultadas.md)
