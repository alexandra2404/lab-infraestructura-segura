# 4. Auditoría de una brecha de datos personales

Esta práctica no es técnica sino normativa. Hice de auditora de una empresa ficticia de servicios tecnológicos con 300 clientes que había tenido una brecha de datos:

- Un empleado envió un correo a los 300 clientes con todas las direcciones en el campo "Para" en lugar de en CCO.
- Adjuntó un Excel con el nombre, el DNI/NIE, el móvil y la contraseña del portal en texto plano de cada cliente.
- Para arreglarlo, otro empleado subió el Excel a una carpeta compartida sin autenticación, que estuvo 4 horas expuesta a internet y tuvo 45 accesos anónimos.

Para resolverla consulté la AEPD (guía de gestión de brechas y la herramienta Asesora Brechas), el RGPD, la LOPDGDD y el ENS.

## Datos expuestos

| Dato | ¿Dato personal? | Riesgo para el titular |
|---|---|---|
| Correo electrónico | Sí | Medio |
| DNI/NIE y nombre completo | Sí | Alto |
| Móvil | Sí | Medio |
| Contraseña en texto plano | Sí | Crítico |

## Qué se incumplió

- **Integridad y confidencialidad (art. 5.1.f RGPD) y deber de confidencialidad (art. 5 LOPDGDD).** La confidencialidad se rompió dos veces: al enviar el correo con el Excel sin proteger y al dejarlo en una carpeta pública.
- **Responsabilidad proactiva (art. 5.2 y 32 RGPD, art. 28 LOPDGDD).** No había medidas técnicas ni organizativas básicas: contraseñas en texto plano y ningún protocolo para actuar ante un error.
- **Minimización de datos (art. 5.1.c RGPD).** Para avisar de un cambio de tarifas no hacía falta adjuntar la base de datos completa.
- **ENS (Real Decreto 311/2022).** Fallaron el control de acceso (carpeta abierta), la protección de la información almacenada (fichero sin cifrar y claves en claro) y la gestión de incidentes (una solución improvisada que empeoró la brecha).

## Notificaciones

**A la AEPD (art. 33 RGPD):** sí, porque se expusieron credenciales y datos identificativos a personas no autorizadas. El plazo máximo es de 72 horas desde que la empresa tuvo conocimiento de la brecha, y además tiene que quedar registrada internamente.

**A los clientes (art. 34 RGPD):** sí, y cuanto antes. Contraseñas en claro junto al DNI y el correo convierten la brecha en alto riesgo, porque cualquiera que haya visto el fichero puede entrar en sus cuentas, suplantar su identidad o probar esas contraseñas en otros servicios.

## Medidas que propuse

| Tipo | Medida |
|---|---|
| Técnica | Forzar el cambio de contraseña de los 300 clientes, guardar solo el hash con salt (Argon2 o bcrypt) e implantar MFA para clientes y recursos internos. |
| Técnica | Quitar el acceso anónimo a las carpetas compartidas, cifrar los documentos confidenciales con AES-256 y configurar reglas DLP en el correo que bloqueen envíos masivos en "Para"/CC o adjuntos con DNI. |
| Organizativa | Un procedimiento obligatorio para que quien cometa un error con datos personales avise enseguida al responsable de sistemas o al DPD, sin aplicar soluciones improvisadas por su cuenta. |
| Organizativa | Formación periódica a la plantilla, sobre todo a comercial: uso de CCO, minimización de datos y buenas prácticas en el puesto de trabajo. |
