# 04 · Análisis de requerimientos e historias de usuario — Acrede

## Alcance

Todas las historias viven dentro del MVP (cara del titular): **cargar, organizar y compartir** credenciales. La verificación y la cara institucional quedan fuera (visión / fase 2).

## Épica

**E1 — Billetera de credenciales del titular:** que una persona reúna, organice y comparta sus credenciales académicas en un lugar propio.

## Milestones

La estructura mapea directo con los Key Results del objetivo (documento 01), de modo que cada milestone valida una parte del experimento:

| Milestone | Foco | KR que valida |
|---|---|---|
| **M1 — Fundaciones** | La wallet existe y guarda credenciales | KR1 (adopción) |
| **M2 — Organización y experiencia** | La wallet es usable, no un depósito de PDFs | KR2 (densidad) y KR3 (retención) |
| **M3 — Mostrar y compartir** | El corazón del valor: exhibir y compartir | KR4 (uso de compartir) |

## Convenciones

- Formato: *Como [rol] quiero [acción] para [beneficio]*.
- Rol único en el MVP: **titular**.
- Estimación en **story points** (Fibonacci: 1, 2, 3, 5, 8).

---

## Milestone 1 — Fundaciones

| ID | Historia de usuario | Criterios de aceptación | Est. |
|---|---|---|---|
| HU-01 | Como titular quiero registrarme e iniciar sesión para tener mi wallet personal y privada. | Alta de cuenta con email; acceso seguro; sesión persistente; recuperación de acceso. | 5 |
| HU-02 | Como titular quiero cargar manualmente una credencial (archivo + datos) para incorporarla a mi wallet. | Subida de archivo (PDF/imagen) con campos: institución, nombre del curso, fecha, descripción; validación de campos obligatorios; credencial persistida. | 8 |
| HU-03 | Como titular quiero ver el detalle de una credencial para revisar su información y su archivo. | Vista de detalle con todos los campos y previsualización/descarga del archivo. | 3 |
| HU-04 | Como titular quiero editar o eliminar una credencial para mantener mi wallet correcta y actualizada. | Edición de campos; eliminación con confirmación; cambios reflejados en la lista. | 3 |

**Subtotal M1: 19 SP**

---

## Milestone 2 — Organización y experiencia

| ID | Historia de usuario | Criterios de aceptación | Est. |
|---|---|---|---|
| HU-05 | Como titular quiero ver todas mis credenciales en una vista de colección para tener el panorama completo de mi trayectoria. | Listado/grilla con datos clave por credencial; orden por fecha; contador total. | 5 |
| HU-06 | Como titular quiero etiquetar o categorizar mis credenciales (por tema, institución) para organizarlas a mi manera. | Asignar una o más etiquetas; etiquetas visibles en la colección. | 3 |
| HU-07 | Como titular quiero filtrar y buscar dentro de mi colección para encontrar rápido una credencial. | Filtro por etiqueta/institución/fecha y búsqueda por texto; resultados en tiempo real. | 5 |
| HU-08 | Como titular nuevo quiero una guía clara cuando mi wallet está vacía para entender qué hacer primero. | Estado vacío con call-to-action a cargar la primera credencial; desaparece al cargar una. | 2 |

**Subtotal M2: 15 SP**

---

## Milestone 3 — Mostrar y compartir

| ID | Historia de usuario | Criterios de aceptación | Est. |
|---|---|---|---|
| HU-09 | Como titular quiero generar un perfil público compartible con mis credenciales para mostrar mi trayectoria con un solo enlace. | Generación de URL pública; render del perfil con las credenciales elegidas; accesible sin login por quien recibe el enlace. | 8 |
| HU-10 | Como titular quiero compartir una credencial individual para enviar solo la que me interesa. | Enlace o exportación por credencial; vista pública de esa credencial. | 5 |
| HU-11 | Como titular quiero controlar qué credenciales son públicas y cuáles privadas para decidir qué muestro. | Toggle público/privado por credencial y por perfil; lo privado no aparece en el enlace público. | 5 |
| HU-12 | Como titular quiero ver cuántas veces se compartió o visitó mi perfil para saber si mi trayectoria está siendo vista. | Registro de compartidos y/o visitas al perfil público; visible para el titular. | 3 |

**Subtotal M3: 21 SP**

---

## Resumen de estimaciones

| Milestone | Historias | Story points |
|---|---|---|
| M1 — Fundaciones | 4 | 19 |
| M2 — Organización y experiencia | 4 | 15 |
| M3 — Mostrar y compartir | 4 | 21 |
| **Total** | **12** | **55** |

> Con una velocidad estimada de ~18 SP por iteración de 2 semanas, el MVP se completaría en aproximadamente 3 iteraciones (6 semanas de desarrollo), dejando margen dentro del horizonte de 6 meses para la fase de medición y aprendizaje del experimento.

## Trazabilidad objetivo → milestone → historia

- **KR1 (adopción)** ← M1 (registro + carga) → HU-01, HU-02.
- **KR2 (densidad) / KR3 (retención)** ← M2 (organización y experiencia usable) → HU-05 a HU-08.
- **KR4 (uso de compartir)** ← M3 (mostrar y compartir) → HU-09 a HU-12.

Esta trazabilidad muestra que las historias no son una lista arbitraria: cada milestone existe para validar una parte concreta del experimento.

## Nota de honestidad sobre el alcance

Las 12 historias agotan el alcance razonable del MVP (cargar, organizar, compartir). No se agregan historias de verificación, emisión institucional ni recomendación porque pertenecen a la visión y forzarlas dentro del MVP rompería la coherencia del experimento.
