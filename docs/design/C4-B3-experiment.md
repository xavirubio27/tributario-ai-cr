# C4-B3 — Experimento de decisión: Resend (captura síncrona) vs. AWS SES→S3

> **Estado:** DISEÑO DE EXPERIMENTO APROBADO POR EL TITULAR (GO del 2026-11-13) ·
> ejecución **pendiente de insumos** (§8). **No es implementación de producción.**
> El checkpoint C4-B3 queda reformulado: antes de implementar se decide la
> arquitectura de captura durable **con datos reales**, no sobre papel.
>
> Gobierno: PR #1 en DRAFT · ADR-047/049 ACCEPTED e intactos · ADR-050/016 DRAFT ·
> cero cambios en `backend/` · `terraform apply` requiere GO explícito del titular ·
> **Mailgun queda FUERA del experimento** (decisión del titular, 2026-11-13; sigue
> siendo fallback validado de C4-B0).

## 0. Registro de auditoría — PoC AWS

**Codex dio PASS sobre `81fe67e`** (quinta ronda de remediación del spike
`spikes/c4b3-c2-ses-s3`) **para avanzar a la revisión de Terraform Plan**
(registrado aquí por instrucción del titular, 2026-11-13). El PASS cubre la PoC
local (25 tests con fakes, fail-closed, manifest estricto) y la IaC validada
sin AWS; **no** cubre C4B3-01, que sigue abierto hasta tener evidencia real
(P1–P5) y reauditoría.

## 1. Pregunta de decisión

¿Qué arquitectura garantiza mejor, con evidencia empírica, la invariante de
ADR-047 —**captura durable síncrona de la evidencia antes del ACK**— al costo
operativo que el MVP puede pagar?

- **Brazo A — AWS SES→S3** (`spikes/c4b3-c2-ses-s3`): SES escribe el MIME crudo
  en S3 propio antes de notificar; hipótesis central a probar: *sin escritura S3
  no hay aceptación SMTP* (hoy `PENDIENTE DE PRUEBA`, hallazgos H5/H6).
- **Brazo B — Resend captura síncrona pre-ACK** (`spikes/c4b3-resend-sync-capture`):
  dentro del presupuesto del webhook se descarga el RAW vía API y se persiste
  durable **antes** del 2xx; fallo → non-2xx → reintento Svix. Hipótesis: el caso
  dominante (XML fiscal, PDFs pequeños) cabe holgado en el presupuesto y el techo
  real de tamaño/retención/reintentos es operable.

## 2. Infraestructura del experimento

| | Brazo A (AWS) | Brazo B (Resend) |
|---|---|---|
| Dominio | `ses.tribuu-poc.click` (MX → SES us-east-1) | `resend.tribuu-poc.click` (inbound Resend) |
| Receptor | worker PoC (SQS long-poll) | `receiver.py` en Render efímero |
| Evidencia | S3 (`inbound-raw/` + `markers/`) | disco del servicio (`capturas/`) + descarga vía `/capturas/*` |
| IaC | Terraform del PoC (plan → revisión del titular → apply con su GO) | alta manual mínima (dominio inbound + webhook) |

`<DOMINIO>` = **tribuu-poc.click**, registrado en Porkbun el 2026-12-24 (DNS en Porkbun; nameservers verificados activos). Email de alarma de presupuesto
AWS: `facturaspixdea@gmail.com`.
**Nunca `tribuu.ai`. Solo correos sintéticos; ningún comprobante de terceros.**

### 2.1 Registro y DNS del dominio (decisión del titular, 2026-12-24)

- **Registrador: Porkbun; el DNS vive en el propio registrador** (opción B).
  Route 53 rechazó dos intentos de registro el 2026-12-22 (Operation IDs
  `b93e3ad6-…` y `ee66777f-…`, «Contact AWS Support»); causa probable: código
  postal de facturación inválido (`00506`) y/o retención de la cuenta.
- **Verificado en el código:** el Terraform del PoC **no contiene recursos
  `aws_route53`** — solo emite outputs (`dns_mx_record_required`,
  `ses_domain_verification_token`) para copiarlos a cualquier DNS. Controlar
  el DNS basta; el registrador es indiferente.
- Descartadas: **C** (hosted zone en la cuenta posiblemente retenida: +$0.50/mes
  y dependencia innecesaria) y **D** (jamás subdominios de dominios con correo
  real).
- **En paralelo (A):** caso a AWS Support con los Operation IDs — necesario de
  todos modos, porque una cuenta retenida también bloquearía el
  `terraform apply`; corregir además el código postal en Billing.
- Reconfirmado (§10 del estudio SES): el **modo sandbox de SES limita envío,
  no recepción** — no afecta a este experimento, que solo recibe.

## 3. Matriz de casos (idéntica en ambos brazos)

| Caso | Correo sintético | Qué se mide |
|---|---|---|
| **T1** | XML fiscal sintético ~50 KB | t(SMTP→durable) p50/p95 · hash reproducible |
| **T2** | XML + PDF ~5 MB | ídem · presupuesto síncrono del brazo B |
| **T3** | adjuntos ~20 MB · ~35 MB · ~45 MB | techo real por proveedor (SES: rebote >40 MB esperado; Resend: comportamiento NO documentado — se mide) · ¿cabe 35 MB pre-ACK? |
| **T4** | duplicados (reenvío + reintento forzado) | una sola captura; idempotencia por `messageId` / marker `email_id` |
| **T5** | **fallo inducido en la captura** — A: revocar permiso S3 / romper KMS → **código SMTP real observado** (¿rebote o aceptación silenciosa?) · B: `SPIKE_FAIL_MODE=http500` → calendario real de reintentos; `hang200` → timeout efectivo (¿15 s o 30 s?) | la garantía central de cada arquitectura |
| **T6** | dos buzones + MIME `To:` falsificado · pérdida de notificación — A: borrar mensaje SQS → `poc_reconcile.py` → cuarentena · B: endpoint caído y luego **Replay/Recover Failed** del portal Svix + `GET /emails/receiving` como backstop | autoridad del sobre · recuperación sin autoridad |

**Sonda de retención (solo brazo B, en paralelo):** correo en día 0 →
`probe_retention.py` diario → acota la retención efectiva (observado ≥17 d en
C4-B0; contractual NO VERIFICADO) y si `raw.download_url` es re-emitible tras
caducar. Duración: 2–3 semanas calendario; no bloquea el resto de casos.

## 4. Métricas y registro

Por caso y brazo: timestamp de envío SMTP · instante de evidencia durable ·
latencias parciales (brazo B: `timings_ms` api/download/total del marker) ·
código SMTP o HTTP observado · bytes y SHA-256 · filas de reintento
(`attempts.jsonl` / redrives SQS) · resultado PASS/FAIL/**PENDIENTE** (nunca se
declara PASS lo no probado — regla del PoC AWS, se mantiene). Evidencia en JSONL
descargada antes de cualquier teardown; resumen en este doc al cierre.

## 5. Criterios de decisión (pactados antes de medir)

1. **Si T5-A demuestra** que sin S3 no hay aceptación SMTP → C2 resuelve C4B3-01
   de raíz; la decisión pasa a costo/complejidad/ADR-011 contra los números de B.
2. **Si T5-A muestra aceptación silenciosa**, la ventaja estructural de C2 cae y
   pesa su complejidad → favorece B si T1–T3-B caben en presupuesto.
3. **Si T1/T2-B caben con margen** (p95 ≪ presupuesto) y T3-B da un techo
   operable con contrato honesto para la cola grande (Híbrido A+B de
   `C4-B3-01-evidence-durability.md`) → B es suficiente para el MVP.
4. Retención/replay de Resend sin respuesta documental ni empírica aceptable →
   punto para A (independencia de retención externa).
5. El resultado alimenta ADR-050 (backend de evidencia) y, si gana A, la
   revisión formal de ADR-047 — **ninguno se toca sin decisión del titular**.

## 5.1 Hallazgos empíricos del humo del brazo B (SMOKE-T0, 2026-12-29)

Brazo B desplegado (`spike-c4b3-resend` en Render, dominio Verified) y probado
con un correo sintético real. Resultados verificados contra el ledger:

- **Firma Svix, API key, routing del evento y fail-closed: todos ✓** al primer
  correo real. La captura se negó (500) por allowlist — comportamiento correcto.
- **El `raw.download_url` vive en `cdn.resend.app`**, no en `*.cloudfront.net`
  como dice la doc; es un **alias CNAME de CloudFront**
  (`dcdmr7iqo0b77.cloudfront.net`, verificado por DNS). La allowlist evalúa el
  host de la URL (como debe), así que el default documental era inoperante:
  corregido al host observado.
- **Reintentos de Svix observados en vivo:** +0 s · +4,4 s · +37,5 min —
  consistentes con el calendario publicado (inmediato/5 s/5 min/30 min, con
  jitter; la fila de +5 min se perdió por el punto siguiente).
- **El disco de Render es efímero y cada deploy borra `capturas/`** (ya
  advertido en el README del spike): el ledger pre-deploy sobrevive solo si se
  descarga antes. Regla operativa para T1–T6: **descargar evidencia antes de
  cada redeploy**; durante la matriz no se despliega.
- Latencia webhook→fallo (verificación + API fetch + validación): 158–238 ms.

**Cierre del humo (mismo día): PASS.** Con la allowlist corregida, el reintento
de +2 h 45 min capturó el correo original completo: 77 525 bytes, SHA-256 del
servidor **igual** al recalculado localmente tras descargar el blob
(`e730…3d86`), marca y adjunto presentes en el RAW. Timings de la captura:
API 206 ms + descarga 518 ms = **726 ms total** (≈7 % del presupuesto de 10 s).
Semántica demostrada en vivo: tres rechazos non-2xx → el proveedor reintiene y
reintenta → 2xx solo con evidencia durable propia; **cero pérdida**. Empírico
adicional: `expires_at` del `download_url` = 1 h exacta desde su emisión.
El correo del humo (`email_id b0aaf694-…`) queda como **día 0 de la sonda de
retención**. Evidencia descargada a `capturas/` local (gitignorado).

## 5.2 Matriz del brazo B — resultados T1/T4 (2026-12-29, noche CR)

Mismo servicio y mismo deploy que el humo (sin redeploys: la evidencia del humo
sigue en disco). Remitente: xavirubio27@gmail.com vía conector Gmail. Vehículo:
**reenvío (forward) del correo del humo** — su adjunto sintético (~50 KB) viaja
por el SMTP real de Gmail — más, en cada T1-N, un XML sintético único (~1 KB)
con `Marca`/`Clave` propias. RAW resultante ≈ 80 KB por correo. (Motivo: el
agente no puede emitir adjuntos grandes inline por el conector — límite de la
sesión, no del proveedor; el puerto 25 saliente está bloqueado por el ISP, así
que tampoco hay entrega SMTP directa desde esta máquina.)

**T1 — PASS (n=5, buzones `t1-1`…`t1-5@resend.tribuu-poc.click`):**

| caso | email_id | bytes RAW | api ms | download ms | captura total ms | SMTP→durable s |
|---|---|---|---|---|---|---|
| T1-1 | `d658ebd6-…` | 80 435 | 175,4 | 453,8 | 631,9 | 6,148 |
| T1-2 | `64cb5acf-…` | 80 431 | 169,1 | 478,5 | 649,9 | 5,569 |
| T1-3 | `38a3cf8c-…` | 80 430 | 147,0 | 382,2 | 531,4 | 5,480 |
| T1-4 | `2b4c2e2f-…` | 80 437 | 196,9 | 455,4 | 654,4 | 5,744 |
| T1-5 | `6f435642-…` | 80 454 | 144,7 | 404,5 | 550,7 | 5,385 |

- **Captura total: p50 = 632 ms · p95 = 654 ms** (máx 654 ms ≈ **6,5 % del
  presupuesto de 10 s**). Desglose p50: API 169 ms + descarga 454 ms.
- **SMTP→durable: p50 = 5,57 s · p95 = 6,07 s** — dominado por el tránsito
  Gmail→Resend→webhook, no por la captura.
- **5/5 capturados al primer intento del webhook; cero reintentos.**
- **Hash reproducible: ✓ en los 7 correos de la tanda** — SHA-256 del servidor
  = SHA-256 recalculado localmente tras descargar cada blob, y bytes iguales.
- `download_url_host` = `cdn.resend.app` en los 7 markers (consistente con §5.1).

**T4 — duplicados, resultado parcial (buzón `t4-dup@`):** dos reenvíos del
mismo correo (mismo adjunto, mismo asunto, remitente y destino) produjeron
**dos `email_id` distintos y dos capturas** (`fc351bc5-…`, `4ee20850-…`;
78 733/78 738 bytes). Hallazgo: **Resend no deduplica reenvíos a nivel SMTP**
— cada entrega es un email nuevo; la idempotencia por `email_id` del receptor
cubre solo reentregas de Svix del mismo evento. Consecuencia de diseño: la
deduplicación fiscal (p. ej. por `Clave`) tendrá que vivir en el backend de
C4-B3, en cualquiera de los dos brazos. La rama «reintento forzado» de T4
(reentrega Svix del mismo `email_id` → respuesta `duplicado` sin re-fetch)
queda **PENDIENTE**: exige *Replay* desde el portal Svix/Resend (acceso del
titular) o los modos de fallo de T5.

**T2 — BLOQUEADO (insumo):** el PDF sintético de ~5 MB no puede salir de esta
sesión (límites del conector/agente y puerto 25 bloqueado). Artefactos listos y
verificados en `capturas/outbox-t2/` (gitignorado): `t2-1.xml`
(sha `e4fd09df…`) y `t2-1.pdf` (5 243 399 bytes, sha `4f4aebe2…`). Opciones:
(a) el titular los envía desde su Gmail a `t2-1@resend.tribuu-poc.click`, o
(b) `RESEND_API_KEY` en `.env.local` y se evalúa el envío vía API de Resend.

**Sonda de retención — día 1 PENDIENTE:** `probe_retention.py` necesita
`RESEND_API_KEY`, que solo vive en Render. Insumo: añadirla a
`spikes/c4b3-resend-sync-capture/.env.local` (gitignorado).

Evidencia descargada a `capturas/matrix-20261229/` local (ledger completo,
7 markers, 7 blobs) **antes** de cualquier redeploy, según regla de §5.1.

## 6. Verificación documental de Resend (2026-11-13)

Fuentes oficiales consultadas hoy; lo no documentado queda **NO VERIFICADO** y
pasa a §6.1.

| Pregunta | Resultado | Fuente |
|---|---|---|
| ¿RAW MIME completo disponible? | **VERIFICADO**: `GET /emails/receiving/{id}` → `raw.download_url` (URL firmada CloudFront, «todos los adjuntos») + `expires_at` (ejemplo ≈1 h) | [Retrieve Received Email](https://resend.com/docs/api-reference/emails/retrieve-received-email) |
| ¿El webhook trae el cuerpo? | **VERIFICADO**: no; webhooks excluyen cuerpo y adjuntos; se obtienen por API (modelo de 2 pasos confirmado) | [Get Email Content](https://resend.com/docs/dashboard/receiving/get-email-content) |
| Calendario de reintentos | **VERIFICADO (Svix)**: inmediato · 5 s · 5 min · 30 min · 2 h · 5 h · 10 h · 10 h (ventana ≈ 28 h) | [Svix Retries](https://docs.svix.com/retries) |
| Timeout de entrega | **DISCREPANCIA**: Svix publica «30 s»; la evidencia previa del repo (C4-B3-01) registra 15 s verificados. **Se mide en T5 (`hang200`)** y se pregunta a soporte | [Svix Retries](https://docs.svix.com/retries) · docs/design/C4-B3-01 §2 |
| Auto-deshabilitado del endpoint | **VERIFICADO (Svix)**: solo tras ~5 días de fallos sostenidos (con condiciones), con evento operacional `EndpointDisabledEvent` — la estrategia non-2xx del brazo B no muere por unas horas de fallo | [Svix Retries](https://docs.svix.com/retries) |
| Replay manual | **VERIFICADO**: «Replay any webhook event»; portal Svix: *Recover Failed* y *Replay Missing* | [Webhooks Introduction](https://resend.com/docs/dashboard/webhooks/introduction) · [Svix Retries](https://docs.svix.com/retries) |
| Backstop por listado | **VERIFICADO**: `GET /emails/receiving` (paginación por cursor) lista lo recibido por el equipo → reconciliación posible ante webhook perdido | [List Received Emails](https://resend.com/docs/api-reference/emails/list-received-emails) |
| Rate limit API | **VERIFICADO**: 10 req/s por equipo (todas las keys), 429 al exceder, ampliable a petición — cota para el fetch síncrono bajo ráfaga | [API Introduction](https://resend.com/docs/api-reference/introduction) |
| **Retención del correo entrante** | **NO VERIFICADO** (ninguna cifra pública) → soporte + sonda | — |
| **Techo de tamaño inbound** | **NO VERIFICADO** (el 40 MB conocido es de envío; solo hay una nota de HTML inline >100 MB) → soporte + T3 | — |
| **¿`download_url` re-emitible tras caducar?** | **NO VERIFICADO** → soporte + sonda | — |
| **¿RAW = RFC822 original byte a byte (hash estable)?** | **NO VERIFICADO** → T1/T4 + sonda `--full` | — |
| **Región/ubicación del almacenamiento; API de borrado; keys de solo-lectura** | **NO VERIFICADO** (endpoint único `api.resend.com`, sin doc regional) → soporte | — |

### 6.1 Preguntas para soporte de Resend (respuesta por escrito)

1. ¿Cuál es el **período de retención** de un correo entrante y sus adjuntos?
   ¿Es contractual o best-effort? ¿Puede ampliarse?
2. ¿Cuál es el **tamaño máximo** de un correo entrante (incl. adjuntos)? ¿Qué
   ocurre exactamente al excederlo (rebote SMTP, truncado, descarte)?
3. ¿El `raw.download_url` caducado se **re-emite** con cada `GET
   /emails/receiving/{id}`? ¿Hasta cuándo?
4. ¿El fichero RAW descargado es el **RFC822 original sin modificar** (hash
   estable entre descargas)?
5. ¿Cuál es el **timeout** exacto para responder 2xx al webhook (15 s vs 30 s)?
6. ¿**Dónde** (región/proveedor) se almacena el correo entrante? ¿Existe API de
   **borrado** de un correo recibido?
7. ¿Existen API keys de **solo lectura** (scope Receiving) para no desplegar una
   key de acceso total en el receptor?

## 7. Teardown del spike viejo de Render (C4-B0) — previo al despliegue del brazo B

- [ ] Descargar la evidencia restante (`/capturas/*.jsonl`, cuerpos) si queda alguna.
- [ ] Borrar el servicio `tribuu-spike-inbound` en Render.
- [ ] Revocar/invalidar el `RESEND_WEBHOOK_SECRET` del spike viejo (ya rotado
      tras el incidente; confirmar que el valor viejo no sigue configurado en
      ningún endpoint de Resend) y eliminar el endpoint de webhook antiguo.
- [ ] Registrar fecha de teardown en este doc.

## 8. Insumos pendientes del titular (bloquean la ejecución, no la preparación)

| # | Insumo | Estado |
|---|---|---|
| 1 | Dominio desechable: **tribuu-poc.click** (Porkbun, §2.1) | ✅ 2026-12-24 |
| 2 | Credenciales sandbox para `terraform plan` (el plan completo se le muestra; **apply solo con su GO aparte**) | ⏳ |
| 3 | API key de Resend dedicada + `RESEND_WEBHOOK_SECRET` nuevo | ⏳ |
| 4 | GO de despliegue del brazo B en Render (tras teardown §7) | ⏳ |

## 9. Estado de ejecución

| Hito | Estado |
|---|---|
| Spike brazo B escrito y probado localmente (18/18, fakes) | ✅ 2026-11-13 |
| Verificación documental Resend | ✅ 2026-11-13 (§6) |
| Preguntas a soporte de Resend | REDACTADAS (§6.1) — envío pendiente |
| `terraform plan` del brazo A | ⏳ bloqueado por §8.2 |
| Humo del brazo B (SMOKE-T0) | ✅ PASS 2026-12-29 (§5.1) |
| T1 brazo B (XML ~50 KB ×5) | ✅ PASS 2026-12-29 (§5.2) — captura p95 654 ms |
| T2 brazo B (XML + PDF ~5 MB) | ⏳ BLOQUEADO — insumo del titular (§5.2) |
| T4 brazo B (duplicados) | PARCIAL 2026-12-29 (§5.2) — falta reentrega Svix (Replay o T5) |
| T3 / T5 / T6 brazo B | NO EJECUTADOS — T3/T5 esperan GO del titular (T5 exige redeploy) |
| Casos T1–T6 brazo A | NO EJECUTADOS — bloqueados por Soporte AWS |
| Sonda de retención | Día 0 ✅ (`b0aaf694-…`) · día 1 ⏳ falta `RESEND_API_KEY` local |
| Decisión final + ADR-050/047 | PENDIENTE del experimento |
