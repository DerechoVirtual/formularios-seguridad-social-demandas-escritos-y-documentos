---
name: indice
description: "Índice de los 14 formularios de Seguridad Social: demandas y recursos ante lo social — Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Seguridad Social: demandas y recursos ante lo social — Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas: índice de formularios

> Plugin `formularios-seguridad-social-demandas-escritos-y-documentos` · 14 formularios · normativa revisada el 25-11-2026.

## Qué es

Para reclamar prestaciones ante la Sección de lo Social: demandas de incapacidad permanente e incapacidad temporal, altas médicas, desempleo, cese de actividad de autónomos, recargo de prestaciones, responsabilidad empresarial, mejoras voluntarias, recurso de suplicación y escritos de trámite.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-seguridad-social-demandas-escritos-y-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-seguridad-social-demandas`: Demandas y solicitudes I
- `formularios-seguridad-social-demandas-demandas-2`: Demandas y solicitudes II

### Contestaciones, oposiciones y alegaciones (2)

| Código | Formulario | Skill |
|---|---|---|
| SS-012 | Alegaciones al acta de infracción de Seguridad Social a empresarios, formadores y autónomos | `alegaciones-acta-infraccion-seguridad-social-empresarios-ss-012` |
| SS-025 | Reconvención ante lo Social por no haberse citado al demandado a la conciliación previa en el SMAC | `reconvencion-ante-lo-social-no-haberse-citado-demandado-ss-025` |
### Recursos (1)

| Código | Formulario | Skill |
|---|---|---|
| SS-037 | Recurso de queja contra el auto que inadmite el anuncio del recurso de suplicación | `recurso-queja-contra-auto-inadmite-anuncio-recurso-ss-037` |
### Comunicaciones, requerimientos y cartas (2)

| Código | Formulario | Skill |
|---|---|---|
| SS-031 | Solicitud de audiencia al demandado rebelde (art. 185 LRJS) | `solicitud-audiencia-demandado-rebelde-art-185-lrjs-ss-031` |
| SS-036 | Solicitud de revisión de sentencia firme ante la Sala de lo Social del Tribunal Supremo | `solicitud-revision-sentencia-firme-ante-sala-lo-social-ss-036` |
### Escritos de trámite y otros (9)

| Código | Formulario | Skill |
|---|---|---|
| SS-013 | Escrito de formalización del recurso de suplicación | `escrito-formalizacion-recurso-suplicacion-ss-013` |
| SS-015 | Escrito pidiendo acumular procesos en el mismo tribunal o en otro | `escrito-pidiendo-acumular-procesos-mismo-tribunal-otro-ss-015` |
| SS-023 | Incidente de nulidad de la providencia que confirma el decreto que termina el monitorio | `incidente-nulidad-providencia-confirma-decreto-termina-ss-023` |
| SS-026 | Escrito que acredita el intento de celebrar la conciliación previa | `escrito-acredita-intento-celebrar-conciliacion-previa-ss-026` |
| SS-030 | Escrito de impugnación del recurso de suplicación | `escrito-impugnacion-recurso-suplicacion-ss-030` |
| SS-032 | Escrito de impugnación del recurso de reposición | `escrito-impugnacion-recurso-reposicion-ss-032` |
| SS-035 | Petición de acumulación de recursos de suplicación (art. 234 LRJS) | `peticion-acumulacion-recursos-suplicacion-art-234-lrjs-ss-035` |
| SS-071 | Escrito del beneficiario que pide poner fin a la suplicación porque no se le abona la prestación | `escrito-beneficiario-pide-poner-fin-suplicacion-porque-ss-071` |
| SS-097 | Petición de ejecución de la sentencia que condena a un ente público a pagar prestaciones periódicas | `peticion-ejecucion-sentencia-condena-ente-publico-pagar-ss-097` |
