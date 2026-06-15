# 02 · Análisis de interesados (stakeholders) — Acrede

## Alcance del análisis

El parcial pide identificar interesados y perfilar al menos tres. Para Acrede distinguimos dos lecturas de "interesado" y cubrimos ambas:

- **Actores del producto:** roles a los que el producto sirve o involucra (titular, institución emisora, verificador).
- **Interesado del proyecto:** quien tiene interés/poder sobre el desarrollo (el equipo).

> **Aclaración de coherencia (MVP vs. visión):** el MVP se centra en la **cara del titular**. La institución emisora y el verificador son interesados de la **visión** (fase institucional), no usuarios del MVP. Se incluyen porque justifican hacia dónde evoluciona el producto, pero se marca explícitamente su condición para no confundir alcance.

## Matriz de interesados (poder / interés — Mendelow)

| Interesado | Poder | Interés | Cuadrante | ¿MVP o Visión? |
|---|---|---|---|---|
| Titular (usuario) | Medio | Alto | Mantener informado / involucrar | **MVP** |
| Institución emisora | Alto | Alto | Gestionar de cerca | Visión (fase 2) |
| Verificador / empleador | Bajo | Medio | Monitorear | Visión |
| Equipo de desarrollo | Alto | Alto | Gestionar de cerca | MVP (interno) |

> El titular tiene poder "medio" porque, individualmente, no condiciona el proyecto, pero **colectivamente** su adopción es la que valida o hunde el MVP: sin uso, no hay producto. Por eso se gestiona con alta prioridad pese a su poder formal acotado.

---

## Perfiles

### 1. Titular (usuario del MVP) — actor central

- **Quién es:** estudiante o profesional que acumuló certificados en varias instituciones (bootcamps, universidades, cursos online, capacitaciones).
- **Poder / Interés:** Medio / Alto.
- **Condición:** **usuario directo del MVP.**
- **Problema que vive:** sus credenciales están dispersas en silos; cuando necesita mostrarlas no las encuentra ni tiene un lugar propio y confiable para compartirlas.
- **Qué espera del producto:** reunir todo en un lugar, organizarlo, y mostrarlo/compartirlo fácil.
- **Qué aporta al proyecto:** es la fuente de validación; su adopción y uso (carga, retención, compartir) son la evidencia del experimento.
- **Estrategia de gestión:** involucramiento temprano en pruebas de usabilidad, recolección de feedback iterativo, foco en la experiencia de carga y de compartir.
- **Riesgo asociado:** si no percibe valor suficiente, no vuelve (métrica de retención) y la hipótesis de demanda se debilita.

### 2. Institución emisora — actor de la visión (fase 2)

- **Quién es:** entidad que dicta cursos y emite certificados (ej. CoderHouse, UTN, capacitadoras privadas).
- **Poder / Interés:** Alto / Alto.
- **Condición:** **no es usuaria del MVP**; es el cliente B2B de la fase institucional.
- **Problema que vive:** entrega certificados por mail o PDF, sin trazabilidad ni verificación, y está poco equipada tecnológicamente (referencia sectorial: solo 12,7% de los institutos de formación usa CRM).
- **Qué espera del producto (a futuro):** emitir credenciales verificables, dejar de mandar PDFs sueltos, ganar trazabilidad y llegar a sus egresados donde ya están.
- **Qué aporta al proyecto:** es la vía de monetización (modelo B2B) y la que habilita la verificación real.
- **Estrategia de gestión:** durante el MVP, mantenerla informada y registrar su interés a partir de los datos de uso (KR5); en fase 2, gestionarla de cerca como cliente y co-emisor.
- **Por qué se incluye pese a no ser usuaria del MVP:** la estrategia de arranque es captar titulares para luego, con evidencia de uso, convocar a las instituciones. Es interesado de la visión, no del MVP.

### 3. Verificador / empleador — actor de la visión

- **Quién es:** quien necesita confirmar que una credencial es auténtica (un empleador, un área de RRHH, otra institución).
- **Poder / Interés:** Bajo / Medio.
- **Condición:** **actor de la visión**; el MVP (carga manual) todavía no ofrece verificación.
- **Problema que vive:** hoy verificar un certificado es engorroso y poco confiable; recibe PDFs que no puede validar.
- **Qué espera del producto (a futuro):** poder verificar con un clic que una credencial es real y fue emitida por quien dice.
- **Qué aporta al proyecto:** es quien le da sentido a la verificabilidad; su necesidad justifica la fase institucional.
- **Estrategia de gestión:** fuera del MVP; se contempla en el diseño de la visión para que la arquitectura no cierre la puerta a la verificación.
- **Aclaración honesta:** en el MVP, compartir una credencial cargada manualmente **no equivale a verificarla**. El verificador recién obtiene valor real cuando las instituciones emiten (fase 2).

### 4. Equipo de desarrollo — interesado interno del proyecto

- **Quién es:** los integrantes que diseñan, construyen y gestionan Acrede.
- **Poder / Interés:** Alto / Alto.
- **Condición:** interesado del **proyecto** (no del producto).
- **Qué espera:** entregar un MVP que valide la hipótesis con el mínimo esfuerzo, y aprender de los datos de uso.
- **Qué aporta:** capacidad técnica, decisiones de diseño y alcance, ejecución de la metodología ágil.
- **Estrategia de gestión:** organización en torno al tablero y la metodología (ver documento 03), con foco en mantener el MVP acotado y evitar scope creep.

---

## Síntesis

| # | Interesado | Cuadrante | Prioridad de gestión | Alcance |
|---|---|---|---|---|
| 1 | Titular | Mantener informado / involucrar | Alta (valida el MVP) | MVP |
| 2 | Institución emisora | Gestionar de cerca | Alta (en fase 2) | Visión |
| 3 | Verificador / empleador | Monitorear | Baja (por ahora) | Visión |
| 4 | Equipo de desarrollo | Gestionar de cerca | Alta | Proyecto |

El análisis deja explícito qué interesados pertenecen al MVP y cuáles a la visión, evitando la incoherencia de perfilar usuarios que el MVP todavía no atiende.
