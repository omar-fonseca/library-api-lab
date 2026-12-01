# Modelo inicial de amenazas — gestión bibliotecaria escolar

**Estado:** análisis previo, NO controles implementados. Alcance: SaaS multiinstitución propuesto; la API v0.1.0 actual usa exclusivamente datos ficticios, no tiene autenticación ni persistencia. No habilitar datos reales ni múltiples colegios con este documento como única protección.

## Activos y fronteras de confianza
- **Activos:** identidad y sesiones de personal, datos mínimos de lectores (potencialmente menores), catálogo institucional, historial de préstamos, registros de auditoría, secretos y respaldos.
- **Fronteras:** navegador → API (entrada no confiable); API → autorización y casos de uso; aplicación → PostgreSQL; operación → copias de seguridad y logs.
- **Actores:** bibliotecario y administrador autorizados; usuario de otra institución; atacante anónimo; operador con privilegios técnicos.
- **Invariante:** la institución se obtiene de la identidad autenticada y membresía validada por el servidor, nunca de un parámetro suministrado por el cliente.

## Riesgos prioritarios (diseño, no vulnerabilidades confirmadas)

| ID | Amenaza / abuso | Mitigación exigida antes de piloto | Evidencia de verificación |
| --- | --- | --- | --- |
| TM-01 | IDOR/BOLA: cambiar ID de lector, préstamo o ejemplar para acceder a otro colegio | Autorización por institución en cada operación; consultas acotadas por institución y restricciones de integridad; RLS si se adopta y configura correctamente | Pruebas negativas lectura/escritura entre colegios, incluyendo IDs adivinados |
| TM-02 | Elevación de privilegios: bibliotecario ejecuta acciones administrativas | RBAC explícito, denegación por defecto, comprobación de membresía activa en servidor | Matriz rol×operación y pruebas 403/denegación |
| TM-03 | Sesión robada o credenciales comprometidas | Contraseñas con hash robusto, sesiones seguras, expiración, revocación y protección contra fuerza bruta | Pruebas de sesión inválida, expiración, cierre y límites |
| TM-04 | Inyección o entrada malformada | Validación de esquemas, SQL parametrizado, límites de tamaño y mensajes de error sin secretos | Casos maliciosos y regresión HTTP/BD |
| TM-05 | Dos préstamos simultáneos del mismo ejemplar | Transacción y restricción de unicidad de préstamo activo por ejemplar | Prueba concurrente: máximo un préstamo confirmado |
| TM-06 | Exposición de datos personales en logs, errores o backups | Minimización, redacción de logs, backups cifrados y acceso restringido | Pruebas de logs, revisión de errores y restauración en entorno aislado |
| TM-07 | Pérdida o modificación no trazable de historial | Eventos de auditoría mínimos, transacciones, backup/restauración probados y política de retención | Pruebas de rollback, historial y recuperación |
| TM-08 | Abuso de API / agotamiento de recursos | Límites de solicitudes, paginación, timeouts y observabilidad | Pruebas de límites y respuesta ante abuso |

## Requisitos de privacidad y operación
- Datos sintéticos en desarrollo y CI. No recopilar datos reales de menores antes de revisión legal y medidas de protección aplicables en Colombia.
- Definir responsable/encargado, finalidad, acceso, conservación, supresión y procedimiento de incidentes antes del piloto.
- Nunca incluir datos de lectores, tokens o secretos en logs o PR.
- Backups, restauración y aislamiento entre instituciones son gates de lanzamiento, no mejoras posteriores.
- Documentar riesgos residuales y responsable de aceptación; no declarar seguridad demostrada por esta lista.

## Pruebas mínimas de salida
1. Usuario A no puede leer, modificar ni enumerar recursos de B, aun manipulando IDs.
2. Bibliotecario no puede administrar cuentas o cambiar institución.
3. Usuario no autenticado no puede acceder a endpoints privados.
4. Concurrencia no crea dos préstamos activos para un ejemplar.
5. Logs y respuestas no exponen datos personales o credenciales.
6. Backup y restauración preservan integridad, historial y fronteras institucionales.

## Próximas decisiones
Definir matriz RBAC y estrategia de sesión/autenticación; diseñar modelo relacional con claves compuestas o controles equivalentes de pertenencia; evaluar RLS con pruebas de conexión y transacciones. Revisar amenazas en cada cambio de fronteras o almacenamiento.

**Origen:** análisis de arquitectura y seguridad asistido por IA; requiere revisión al implementar. No se realizaron pruebas de penetración ni auditoría externa.
