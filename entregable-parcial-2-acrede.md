# Acrede — Entregable unificado del Parcial 2

> Proyecto: **Acrede** — billetera de credenciales académicas
> 
> Alcance del MVP: **cara del titular**
> 
> Horizonte de trabajo: **6 meses**

## 0. Propósito del documento

Este documento unifica y ordena en una sola versión los puntos 1 al 5 del Parcial 2:

1. Objetivo general del proyecto con marco estratégico y validación.
2. Análisis de interesados y perfiles de stakeholders.
3. Metodología ágil elegida y justificación.
4. Requerimientos e historias de usuario.
5. Tablero de seguimiento en GitHub / versión pública / invitación al docente.

La intención es que este archivo funcione como **documento maestro del proyecto** y como base para versionar el avance del parcial.

---

## 1. Objetivo general, marco estratégico y validación

### 1.1 Contexto y problema

Las personas acumulan certificados de múltiples instituciones —bootcamps, universidades, cursos online y capacitaciones laborales— pero esos certificados quedan dispersos en distintos silos: mail, PDF, plataformas cerradas o cuentas de terceros.

Cuando llega el momento de mostrarlos o compartirlos, no existe un lugar único, propio y confiable donde reunirlos.

### 1.2 Vacíos estructurales detectados

| Vacío | Descripción | Impacto |
|---|---|---|
| Fragmentación | Cada emisor entrega credenciales en su propio formato y plataforma | El titular no reúne sus logros en un solo lugar |
| Falta de trazabilidad | No existe un estándar común de verificación para todo el recorrido | Las credenciales no se validan fácilmente por terceros |
| Falta de datos | Las credenciales viven dispersas y no se agregan de forma centralizada | No se sabe cuántas credenciales acumula una persona |

### 1.3 Alcance real del MVP

El MVP del proyecto resuelve **fragmentación**: permite centralizar, organizar y compartir credenciales propias.

La **verificación real** y la emisión institucional pertenecen a la **visión / fase 2**, no al MVP.

### 1.4 Misión

Ayudar a las personas a reunir, organizar y compartir sus credenciales académicas en un único lugar propio, liberándolas de la fragmentación en la que hoy viven dispersas entre plataformas.

### 1.5 Visión

Que toda persona sea dueña de su trayectoria formativa: un ecosistema donde los logros académicos de cualquier institución vivan de forma centralizada, portable y verificable, y donde las instituciones emitan y validen credenciales con confianza.

### 1.6 Valores del producto

- **Propiedad del usuario:** las credenciales pertenecen al titular.
- **Privacidad por diseño:** el usuario decide qué comparte y con quién.
- **Verificabilidad y confianza:** una credencial vale por ser auténtica.
- **Portabilidad:** los logros acompañan a la persona.
- **Transparencia:** reglas claras para titulares, instituciones y verificadores.

### 1.7 Hipótesis a validar

- **H1 — Demanda:** las personas tienen suficientes credenciales dispersas como para valorar centralizarlas.
- **H2 — Valor núcleo:** la función de compartir / mostrar es el corazón del valor percibido.

### 1.8 Criterio de validación

Se considera que la hipótesis de valor núcleo se valida si al menos el **30%** de los usuarios que cargan credenciales comparte al menos una.

Si el valor cae por debajo de ese umbral, la hipótesis se debilita y la propuesta debe revisarse.

### 1.9 Objetivo general

**Validar Acrede como billetera de credenciales académicas del titular, demostrando mediante adopción y uso medible que centralizar, mostrar y compartir certificados resuelve un dolor real, en un plazo de 6 meses.**

### 1.10 Criterios SMART

| Criterio | Cumplimiento |
|---|---|
| Specific | Billetera del titular: cargar, organizar, mostrar y compartir credenciales |
| Measurable | Se mide con adopción, densidad de uso, retención y uso de compartir |
| Achievable | Alcance acotado al titular, sin depender de instituciones en el MVP |
| Relevant | Resuelve un dolor tangible y prepara la fase institucional |
| Time-bound | 6 meses |

### 1.11 Key Results

| KR | Resultado clave | Meta de 6 meses |
|---|---|---|
| KR1 | Usuarios que crean su wallet y cargan credenciales | Al menos 150 usuarios con 1 credencial cargada |
| KR2 | Densidad de uso | Promedio mínimo de 3 credenciales por usuario activo |
| KR3 | Retención | Al menos 35% de usuarios activos a las 4 semanas |
| KR4 | Activación del valor núcleo | Al menos 30% de quienes cargan credenciales comparte una |
| KR5 | Validación comercial | Al menos 5 instituciones muestran interés a partir de la evidencia de uso |

---

## 2. Análisis de interesados (stakeholders)

### 2.1 Alcance del análisis

Se distinguen dos lecturas:

- **Actores del producto:** roles a los que el producto sirve o involucra.
- **Interesado del proyecto:** quien tiene interés/poder sobre el desarrollo.

El MVP se centra en la **cara del titular**. Institución emisora y verificador pertenecen a la visión.

### 2.2 Matriz poder / interés

| Interesado | Poder | Interés | Cuadrante | Alcance |
|---|---|---|---|---|
| Titular (usuario) | Medio | Alto | Mantener informado / involucrar | MVP |
| Institución emisora | Alto | Alto | Gestionar de cerca | Visión |
| Verificador / empleador | Bajo | Medio | Monitorear | Visión |
| Equipo de desarrollo | Alto | Alto | Gestionar de cerca | Proyecto |

### 2.3 Stakeholder 1: Titular

- **Quién es:** estudiante o profesional que acumula certificados en varias instituciones.
- **Condición:** usuario directo del MVP.
- **Problema:** sus credenciales están dispersas y no las encuentra fácilmente.
- **Qué espera:** reunir, organizar y compartir su trayectoria en un solo lugar.
- **Qué aporta:** valida la hipótesis del producto con uso real.
- **Riesgo:** si no percibe valor suficiente, no vuelve.

### 2.4 Stakeholder 2: Institución emisora

- **Quién es:** entidad que dicta cursos y emite certificados.
- **Condición:** actor de la visión, no usuario del MVP.
- **Problema:** emite credenciales aisladas, sin trazabilidad ni verificación robusta.
- **Qué espera a futuro:** emisión verificable y trazable.
- **Qué aporta:** habilita monetización y la fase institucional.

### 2.5 Stakeholder 3: Verificador / empleador

- **Quién es:** quien necesita confirmar autenticidad de una credencial.
- **Condición:** actor de la visión.
- **Problema:** hoy verificar un certificado es engorroso y poco confiable.
- **Qué espera a futuro:** validación rápida y confiable.

### 2.6 Stakeholder 4: Equipo de desarrollo

- **Quién es:** los integrantes que diseñan, construyen y gestionan el proyecto.
- **Condición:** interesado del proyecto.
- **Objetivo:** entregar un MVP acotado y aprender de los datos.
- **Gestión:** tablero, metodología y control de alcance.

---

## 3. Metodología ágil elegida

### 3.1 Metodología: Scrumban

Para el MVP de Acrede se adopta **Scrumban**: una cadencia iterativa ligera inspirada en Scrum, aplicada sobre un tablero Kanban con límite de trabajo en curso (WIP).

### 3.2 Justificación

El proyecto necesita:

1. Validar un experimento, no cerrar un alcance fijo.
2. Trabajar con un equipo pequeño.
3. Mantener un horizonte corto y flexible.

Scrumban equilibra:

- la cadencia de aprendizaje de Scrum,
- el flujo continuo de Kanban,
- y la flexibilidad necesaria para ajustar el backlog según lo que se aprende.

### 3.3 Características de Kanban que se aplican

- Tablero visual con columnas: Backlog → To Do → In Progress → Review/QA → Done.
- Límite de WIP para evitar dispersión.
- Flujo continuo.
- Métricas de lead time y cycle time.

### 3.4 Características de Scrum que se conservan

- Iteraciones cortas de 2 semanas.
- Revisión y retrospectiva por iteración.
- Backlog priorizado por valor.
- Sincronización breve del equipo.

### 3.5 Roles livianos

- **Facilitador / coordinador:** mantiene el tablero y remueve impedimentos.
- **Responsable de producto:** prioriza el backlog.
- **Equipo de desarrollo:** ejecuta y participa en decisiones de alcance.

### 3.6 Herramientas de trabajo

- **Tablero:** GitHub Projects.
- **Versionado:** Git / GitHub.

---

## 4. Requerimientos e historias de usuario

### 4.1 Alcance

Todas las historias están dentro del MVP: **cargar, organizar y compartir** credenciales.

La verificación y la cara institucional quedan fuera del alcance inmediato.

### 4.2 Épica

**E1 — Billetera de credenciales del titular:** que una persona reúna, organice y comparta sus credenciales académicas en un lugar propio.

### 4.3 Milestones

| Milestone | Foco | KR que valida |
|---|---|---|
| M1 — Fundaciones | La wallet existe y guarda credenciales | KR1 |
| M2 — Organización y experiencia | La wallet es usable, no un depósito de PDFs | KR2 y KR3 |
| M3 — Mostrar y compartir | El corazón del valor: exhibir y compartir | KR4 |

### 4.4 Historias de usuario — M1 Fundaciones

| ID | Historia | Criterios de aceptación | Est. |
|---|---|---|---|
| HU-01 | Como titular quiero registrarme e iniciar sesión para tener mi wallet personal y privada. | Alta de cuenta, acceso seguro, sesión persistente y recuperación de acceso. | 5 |
| HU-02 | Como titular quiero cargar manualmente una credencial para incorporarla a mi wallet. | Subida de archivo y campos obligatorios. | 8 |
| HU-03 | Como titular quiero ver el detalle de una credencial para revisar su información y su archivo. | Vista de detalle con datos completos. | 3 |
| HU-04 | Como titular quiero editar o eliminar una credencial para mantener mi wallet actualizada. | Edición y eliminación con confirmación. | 3 |

### 4.5 Historias de usuario — M2 Organización y experiencia

| ID | Historia | Criterios de aceptación | Est. |
|---|---|---|---|
| HU-05 | Como titular quiero ver todas mis credenciales en una vista de colección para tener el panorama completo. | Listado/grilla con datos clave y contador total. | 5 |
| HU-06 | Como titular quiero etiquetar o categorizar mis credenciales para organizarlas a mi manera. | Asignar una o más etiquetas visibles. | 3 |
| HU-07 | Como titular quiero filtrar y buscar dentro de mi colección para encontrar rápido una credencial. | Filtro por etiqueta/institución/fecha y búsqueda por texto. | 5 |
| HU-08 | Como titular nuevo quiero una guía clara cuando mi wallet está vacía para entender qué hacer primero. | Estado vacío con CTA a cargar la primera credencial. | 2 |

### 4.6 Historias de usuario — M3 Mostrar y compartir

| ID | Historia | Criterios de aceptación | Est. |
|---|---|---|---|
| HU-09 | Como titular quiero generar un perfil público compartible con mis credenciales para mostrar mi trayectoria con un solo enlace. | URL pública y acceso sin login. | 8 |
| HU-10 | Como titular quiero compartir una credencial individual para enviar solo la que me interesa. | Enlace o exportación por credencial. | 5 |
| HU-11 | Como titular quiero controlar qué credenciales son públicas y cuáles privadas para decidir qué muestro. | Toggle público/privado por credencial y por perfil. | 5 |
| HU-12 | Como titular quiero ver cuántas veces se compartió o visitó mi perfil para saber si mi trayectoria está siendo vista. | Registro de compartidos y/o visitas. | 3 |

### 4.7 Resumen de estimaciones

| Milestone | Historias | Story points |
|---|---|---|
| M1 | 4 | 19 |
| M2 | 4 | 15 |
| M3 | 4 | 21 |
| **Total** | **12** | **55** |

### 4.8 Trazabilidad objetivo → milestone → historia

- **KR1** ← M1 → HU-01 y HU-02.
- **KR2 / KR3** ← M2 → HU-05 a HU-08.
- **KR4** ← M3 → HU-09 a HU-12.

---

## 5. Tablero de seguimiento y repositorio GitHub

### 5.1 Lo que exige la consigna

El punto 5 pide crear un tablero de seguimiento y dejarlo público, incluyendo:

- a cada miembro del equipo,
- al usuario **sergiod.medina@davinci.edu.ar**,
- el enlace público al tablero,
- y la actualización del documento con ese vínculo.

### 5.2 Estructura propuesta

Se recomienda usar **GitHub** como sistema de versionado y **GitHub Projects** como tablero público.

### 5.3 Nombre del repositorio

Formato solicitado por la consigna:

`parcial-2-ap-acn5bv-[apellido1]-[apellido2]`

Reglas:

- todo en minúsculas,
- usar guión medio como separador,
- apellidos en orden alfabético,
- no dejar corchetes ni caracteres extra.

### 5.4 Estado de cumplimiento del punto 5

| Requisito | Estado |
|---|---|
| Crear repositorio en GitHub | Repositorio definido: `git@github.com:avonarret22/parcial-2-ap-acn5bv-chavez-cisneros-gimenez-terranova.git` |
| Nombrarlo según el formato pedido | Pendiente de definición de apellidos |
| Agregar a cada integrante | Pendiente de miembros finales |
| Invitar al usuario del docente | Pendiente de acceso / publicación |
| Crear tablero público | Pendiente de publicación |
| Incluir enlace en este documento | Pendiente del URL final |

### 5.5 Checklist operativo para completar la consigna 5

1. Crear el repositorio con el nombre correcto.
2. Configurar el tablero como público.
3. Agregar a los integrantes del equipo.
4. Invitar al docente.
5. Copiar el enlace público del tablero.
6. Insertar el enlace en esta sección y versionar el documento.

### 5.6 Enlace del tablero

**Repositorio GitHub:** `git@github.com:avonarret22/parcial-2-ap-acn5bv-chavez-cisneros-gimenez-terranova.git`

**URL pública del tablero:** `PENDIENTE_DE_PUBLICACION`

---

## 6. Evaluación global del parcial

### 6.1 Qué queda cubierto

- Objetivo general con SMART / OKR.
- Análisis de stakeholders con al menos 3 perfiles.
- Metodología ágil justificada.
- Requerimientos e historias de usuario.
- Base documental para cumplir el punto 5.

### 6.2 Qué falta para cerrar completamente el punto 5

- Publicar el repo en GitHub.
- Crear el tablero público.
- Agregar participantes e invitación al docente.
- Reemplazar el enlace pendiente por el URL real.

### 6.3 Versión del documento

**Versión 1.0 — Integración base del Parcial 2**
