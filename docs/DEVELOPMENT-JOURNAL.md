# Bitácora del laboratorio

Esta bitácora explica los cambios en lenguaje humano para facilitar el estudio posterior.

## 2026-10-23 — Inicio del repositorio

**Necesidad:** crear un espacio independiente de prácticas backend sin depender de un computador encendido ni interferir con productos existentes.

**Cambio:** se prepara una API REST de catálogo ficticio con endpoints de salud, listado, detalle, búsqueda, filtros, validación y paginación. Se incluyen pruebas de integración, CI y documentación.

**Diseño:** Node.js ESM sin dependencias externas. El catálogo es inmutable y está separado del transporte HTTP para poder evolucionarlo con seguridad.

**Validación:** la ejecución automática de GitHub Actions debe confirmar `npm ci`, `npm run check` y `npm test`. No se da por verificada ninguna prueba hasta que el CI reporte su resultado.

**Origen:** estructura inicial asistida por IA. El historial de GitHub se debe interpretar teniendo en cuenta esa asistencia.

**Siguiente evolución:** ver `docs/ROADMAP.md`. Cada mejora deberá tener explicación y prueba correspondiente.

## 2026-10-23 — Verificación automatizada del PR #1

**Evidencia:** [GitHub Actions, ejecución #1](https://github.com/omar-fonseca/library-api-lab/actions/runs/40011488110). Job `validate`: **success**. Pasos completados correctamente: `npm ci`, `npm run check` y `npm test` en Node.js 22.

**Alcance de la validación:** instalación reproducible, análisis sintáctico y pruebas HTTP automatizadas; no constituye una auditoría integral de seguridad ni una evaluación de producción.

## 2026-10-24 — Cobertura de límites de consulta

**Cambio:** se agregan pruebas para búsqueda con Unicode/espacios y para los límites máximos de `page` y `limit`. No cambia el contrato HTTP.

**Origen:** mejora acotada implementada con asistencia automatizada de IA. La integración queda condicionada al CI del PR.

## 2026-10-26 — Ordenación configurable

**Cambio:** el catálogo admite `sort=title|year` y `order=asc|desc`, aplicados antes de paginar y con desempate estable por identificador. Se agregan pruebas del contrato y de valores inválidos.

**Origen:** mejora acotada implementada con asistencia automatizada de IA. La integración queda condicionada al CI del PR.

## 2026-10-28 — Revalidación condicional con ETag

**Necesidad:** reducir transferencia repetida de respuestas idénticas en los endpoints de consulta, manteniendo el contrato de solo lectura.

**Cambio:** `ETag` fuerte (SHA-256 del JSON) y soporte de `If-None-Match` para listado y detalle. Las coincidencias devuelven `304` sin cuerpo; los errores y `/health` conservan `no-store`. Se añadió una prueba HTTP de regresión.

**Origen:** implementación asistida por IA. **Validación:** GitHub Actions del PR correspondiente; no se atribuyen resultados antes de su ejecución.

## 2026-10-30 — Observabilidad HTTP mínima

**Necesidad:** disponer de trazas de funcionamiento sin exponer búsquedas, identificadores ni cabeceras en los registros.

**Cambio:** `createApp` registra al finalizar la respuesta un evento estructurado con método, plantilla de ruta, código HTTP y duración en milisegundos. El colector es inyectable para pruebas; se cubren respuestas 200, 304, 400, 404 y 405 y la ausencia de valores sensibles.

**Origen:** cambio implementado con asistencia automatizada de IA. **Validación:** GitHub Actions del PR; no se afirma éxito antes de la ejecución.

## 2026-11-01 — Búsqueda tolerante a tildes

**Necesidad:** permitir que una consulta sin teclado de acentos encuentre títulos como «Diseño de servicios».

**Cambio:** se normalizan únicamente las cadenas de búsqueda (Unicode NFD y eliminación de marcas diacríticas), conservando intactos los datos del catálogo. Prueba HTTP con `diseno`, `DISEÑO` y la variante Unicode descompuesta.

**Origen:** implementación automatizada asistida por IA. **Validación:** GitHub Actions del PR; integración condicionada al CI verde.

## 2026-11-03 — Validación de controles en búsqueda

**Necesidad:** evitar aceptar secuencias de control codificadas (NUL, saltos de línea y DEL) en el parámetro de búsqueda sin restringir Unicode legítimo.

**Cambio:** `q` devuelve `400 INVALID_QUERY` ante U+0000–U+001F o U+007F; prueba HTTP de regresión y contrato actualizado.

**Origen:** implementación automatizada asistida por IA. **Validación:** condicionada al CI del PR.

## 2026-11-05 — Regresión de caché entre páginas

**Necesidad:** impedir que un cliente reciba 304 con un validador correspondiente a otra página del catálogo.

**Cambio:** prueba HTTP de ETag entre páginas diferentes, revalidación correcta, validador obsoleto y comodín `*`. Sin cambios de contrato ni dependencias.

**Origen:** prueba añadida mediante automatización asistida por IA. **Validación:** CI del PR antes de integrar.

## 2026-11-07 — Aislamiento de fallos de observabilidad

**Necesidad:** asegurar que una excepción del colector de logs no interrumpa respuestas ni solicitudes posteriores.

**Cambio:** prueba de integración con colector inyectado que lanza excepciones; verifica respuestas HTTP 200, 304 y nueva solicitud saludable, sin modificar la implementación ni añadir dependencias.

**Origen:** prueba desarrollada con asistencia automatizada de IA. **Validación:** condicionada al CI del PR.

## 2026-11-09 — Validación uniforme de parámetros

**Necesidad:** impedir que `genre`, `sort` u `order` acepten saltos de línea/tabulaciones codificados por efecto de `trim()`, mientras `q` ya los rechazaba.

**Cambio:** validación temprana de controles para todos los parámetros admitidos; prueba HTTP de cinco entradas malformadas y un caso válido con espacios. No se añaden dependencias.

**Origen:** implementación asistida por IA. **Validación:** integración condicionada al CI del PR.

## 2026-11-11 — Regresión de política de caché en errores

**Necesidad:** asegurar que `If-None-Match: *` no convierta respuestas de error ni el endpoint de salud en `304` cacheables.

**Cambio:** prueba HTTP para `/health`, consultas inválidas, libro inexistente y ruta desconocida; exige estado original, `Cache-Control: no-store`, ausencia de ETag y cuerpo JSON. Sin dependencias nuevas.

**Origen:** prueba implementada mediante automatización asistida por IA. **Validación:** condicionada al CI del PR.

## 2026-11-15 — Límites de longitud de búsqueda

**Necesidad:** cubrir el comportamiento de consultas vacías y el límite de 80 caracteres para prevenir regresiones.

**Cambio:** prueba HTTP para espacios en blanco, longitud 80 aceptada y longitud 81 rechazada con `INVALID_QUERY`. No cambia la API ni se agregan dependencias.

**Origen:** prueba añadida mediante automatización asistida por IA. **Validación:** integración condicionada al CI del PR.

## 2026-11-19 — Página final parcial

**Necesidad:** detectar pérdidas, duplicados o metadatos inconsistentes cuando el último bloque paginado contiene menos registros que el límite.

**Cambio:** prueba HTTP de tres páginas (3, 3 y 2 libros), unicidad de los ocho identificadores, metadatos y página posterior vacía. Sin cambio de contrato ni dependencias.

**Origen:** prueba implementada con asistencia automatizada de IA. **Validación:** condicionada al CI del PR.

## 2026-11-23 — Composición de filtros y paginación

**Necesidad:** prevenir regresiones al combinar búsqueda por autor, género, orden descendente y paginación.

**Cambio:** prueba HTTP que exige orden previo al corte, total filtrado consistente y página posterior vacía. Sin cambios de API ni dependencias.

**Origen:** prueba preparada por automatización asistida por IA; integración condicionada al CI del commit.

## 2026-11-24 — Dirección de producto escolar y gobernanza

**Necesidad:** evolucionar el laboratorio de catálogo ficticio hacia una herramienta web útil para colegios pequeños, sin confundir capacidades existentes con promesas comerciales.

**Cambio:** README renovado, visión y validación comercial documentadas, ADR de evolución incremental, roadmap por fases y AGENTS.md con roles de revisión bajo demanda y gates de seguridad/CI. No cambia el código ni las dependencias. PR #14 previo integrado tras CI satisfactorio.

**Origen:** documentación y decisiones elaboradas con asistencia automatizada de IA y aprobación del propietario. **Validación de esta iteración:** pendiente de GitHub Actions del nuevo PR; no afirmar éxito antes de verificarlo.

## 2026-11-27 — Requisitos de inventario y circulación

**Necesidad:** evitar construir préstamos y multiinstitución con reglas ambiguas. **Cambio:** criterios de aceptación, invariantes, pruebas de concurrencia, reintentos y aislamiento, sin cambios de código o dependencias. **Origen:** documentación elaborada mediante automatización asistida por IA. **Validación:** condicionada al CI del PR.

## 2026-12-01 — Modelo inicial de amenazas multiinstitución

**Necesidad:** identificar riesgos y gates verificables antes de diseñar persistencia y autenticación. **Cambio:** modelo de amenazas con fronteras de confianza, ocho escenarios y pruebas de aislamiento, sesiones, privacidad y concurrencia; roadmap actualizado. **Origen:** análisis documental asistido por IA. **Validación:** pendiente de CI del PR; no se ha implementado seguridad ni realizado pentest.
