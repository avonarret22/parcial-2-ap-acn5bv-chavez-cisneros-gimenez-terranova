# 01 · Objetivo, marco estratégico y validación — Acrede

> **Proyecto:** Acrede — billetera de credenciales académicas
> **Documento:** Definición estratégica y objetivo del MVP
> **Alcance del MVP:** cara del titular · **Horizonte:** 6 meses

---

## 1. Contexto y problema

Las personas acumulan certificados de múltiples instituciones —bootcamps, universidades, cursos online, capacitaciones laborales— y esos certificados quedan **dispersos en silos**: el mail de una plataforma, el PDF de otra, la cuenta de un tercero. Cuando llega el momento de mostrarlos o compartirlos (una búsqueda laboral, una postulación), no hay un lugar único, propio y confiable donde encontrarlos.

El problema ocurre en un mercado grande y en crecimiento. Según el Observatorio de la Cámara Argentina para la Formación Profesional y la Capacitación Laboral (relevamiento 2026):

- Se proyectan **~740.000 inscripciones efectivas anuales** en formación no formal en el país.
- **~490.000 estudiantes nuevos** ingresaron a la educación no formal, con fuerte crecimiento de la modalidad virtual.
- Las instituciones del sector están **poco equipadas tecnológicamente**: solo el 12,7% usa un CRM para gestionar a sus interesados.

### Tres vacíos estructurales

| Vacío | Por qué existe | Qué habilita |
|---|---|---|
| **Fragmentación** | No hay portabilidad entre emisores; cada institución entrega en su formato y plataforma | Dolor tangible del titular: no encuentra ni reúne sus logros |
| **Ausencia de trazabilidad** | No existe un registro unificado ni un estándar común de verificación | Las credenciales no son fácilmente verificables por un tercero |
| **Ausencia de datos** | Los certificados viven en silos; nadie los cuenta de forma centralizada | No se sabe siquiera cuántas credenciales acumula una persona |

> **Nota metodológica (honestidad de datos):** no se encontró ninguna fuente pública —nacional ni internacional— que indique cuántas credenciales tiene una persona promedio. La data disponible mide el *mercado* (inscripciones, credenciales existentes), no la *tenencia individual*. Esa ausencia no es una debilidad del proyecto: es, en sí misma, una manifestación del problema que Acrede ataca.

### Qué resuelve el MVP y qué no

Para no sobrevender, distinguimos explícitamente:

- **El MVP (cara titular) resuelve:** la **fragmentación** → centralización y portabilidad de las credenciales propias.
- **La visión (fase institucional) agrega:** **trazabilidad y verificabilidad** → recién posibles cuando las instituciones emiten directamente.

La carga manual del MVP **no implica verificación**: un PDF subido por el titular es un archivo centralizado y portable, no una credencial verificada. La verificación es parte de la visión, no del MVP.

---

## 2. Marco estratégico

### Misión
Ayudar a las personas a reunir, organizar y compartir sus credenciales académicas en un único lugar propio, liberándolas de la fragmentación en la que hoy viven dispersas entre plataformas.

### Visión
Que toda persona sea dueña de su trayectoria formativa: un ecosistema donde los logros académicos de cualquier institución vivan de forma centralizada, portable y verificable, y donde las instituciones emitan y validen credenciales con confianza.

### Valores
Cada valor está atado a una decisión de producto concreta (no son enunciados decorativos):

- **Propiedad del usuario** — las credenciales son del titular, no de la plataforma ni del emisor. *(Se refleja en: wallet portable y exportable.)*
- **Privacidad por diseño** — el usuario controla qué comparte y con quién. *(Se conecta con: consentimiento explícito, Ley 25.326.)*
- **Verificabilidad y confianza** — una credencial vale por ser auténtica, no por su estética. *(Se conecta con: firma digital y fase institucional.)*
- **Portabilidad** — los logros acompañan a la persona, no quedan atrapados en un silo. *(Se refleja en: exportar y compartir libremente.)*
- **Transparencia** — reglas claras de responsabilidad: la institución emite, Acrede da soporte y verifica.

> **Coherencia visión–MVP:** la visión menciona verificabilidad e instituciones, que el MVP deliberadamente **no** cubre todavía. El MVP es el primer paso validable hacia esa visión, no su realización completa.

---

## 3. El MVP como experimento de validación

El MVP no es "una versión chica por falta de tiempo": es un **experimento deliberado de validación de mercado y aceptación de la solución** (enfoque Lean Startup). La pregunta que responde no es "¿podemos construirlo?", sino **"¿le importa a alguien?"**.

### Hipótesis a validar

- **H1 (demanda):** las personas tienen suficientes credenciales dispersas como para valorar centralizarlas en un solo lugar propio.
- **H2 (valor núcleo):** la función de **compartir/mostrar** credenciales es el corazón del valor percibido, no solo el almacenamiento.

> Ambas se formulan como hipótesis, no como hechos: H1 es justamente lo que la ausencia de datos nos impide afirmar de antemano.

### Cómo se valida
A través de los Key Results de adopción y uso (sección 4). Las métricas son la evidencia del experimento.

### Criterios de éxito / fracaso
Un experimento serio debe poder fallar. Definimos un umbral explícito:

- **Validación de H2:** ≥ 30% de los usuarios que cargan al menos una credencial usan la función de compartir.
- **Señal de fracaso:** si **menos del 30%** comparte, la hipótesis de valor núcleo se considera **debilitada** y obliga a revisar la propuesta (no a seguir sumando features).

---

## 4. Objetivo (OKR + SMART)

### Enfoque
OKR estructurado con criterios SMART: SMART da rigor a la redacción del Objective; OKR separa la aspiración de los resultados clave que la traccionan. Son complementarios, no excluyentes.

### Objective

> **Validar Acrede como billetera de credenciales académicas del titular, demostrando mediante adopción y uso medible que centralizar, mostrar y compartir certificados resuelve un dolor real, en un plazo de 6 meses.**

| Criterio SMART | Cómo se cumple |
|---|---|
| **S**pecific | Billetera del titular: cargar, organizar, mostrar y compartir credenciales. |
| **M**easurable | Vía los Key Results de adopción, uso y retención. |
| **A**chievable | Alcance acotado al titular; sin dependencia de instituciones para el MVP. |
| **R**elevant | Ataca un dolor verificado; genera la evidencia para la fase institucional. |
| **T**ime-bound | 6 meses. |

### Key Results

> Las metas numéricas son **hipotéticas**: al no existir datos históricos ni benchmarks públicos de tenencia individual de credenciales, se declaran como objetivos a validar por el propio experimento, no como cifras derivadas de un estudio.

| KR | Resultado clave | Métrica objetivo (6 meses) | Tipo |
|---|---|---|---|
| **KR1** | Adopción: usuarios que crean su wallet y cargan credenciales | ≥ 150 usuarios con al menos 1 credencial cargada | Hipotética |
| **KR2** | Densidad de uso: que la wallet no quede vacía | Promedio ≥ 3 credenciales por usuario activo | Hipotética — *genera un dato hoy inexistente* |
| **KR3** | Retención: que los usuarios vuelvan (valor real, no vanidad) | ≥ 35% de usuarios activos a las 4 semanas | Hipotética |
| **KR4** | Activación del valor núcleo: uso de compartir | ≥ 30% de quienes cargan credenciales comparten al menos una (umbral de validación de H2) | Criterio de validación |
| **KR5** | Validación comercial (puente a fase 2) | ≥ 5 instituciones manifiestan interés a partir de los datos de uso | Validación comercial |

### Aclaraciones de diseño de los KR

- **KR1** es deliberadamente conservador (150, no 300): el proyecto no cuenta con presupuesto de marketing, por lo que una meta alta contradiría el criterio "Achievable" de SMART.
- **KR2** no se apoya en ningún estudio (no existe el dato): se asume como hipótesis y, de hecho, el producto sería de los primeros en generarlo.
- **KR3 (retención)** es el resultado más relevante: registrar usuarios es fácil y es una métrica de vanidad; que **vuelvan** es lo que prueba aceptación real.
- **KR4** coincide con el criterio de fracaso del experimento (sección 3): por debajo del 30% la hipótesis de valor se debilita.
- **KR5** no implica desarrollo de la cara institucional (fuera del alcance del MVP): es **validación comercial** usando la evidencia de uso, coherente con la estrategia de arranque de dos lados.
