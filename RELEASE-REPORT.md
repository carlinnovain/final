# RELEASE-REPORT — AICF V5.2 · FINAL DELIVERY (mandato 08)

**Fecha:** 3 de diciembre de 2026 · **Ejecutor:** Z.ai · **Base:** snapshot migración `4de387b6…` + ENTREGA + REPAIR 8/8 (informe Fase 0/1 §1)
**Gasto real:** **US$0** — cero llamadas a proveedores pagados en toda la ejecución (fronteras simuladas verificadas por conteo: 0 bloqueos externos).

---

## 1. Matriz requisito → evidencia → resultado (criterios §8 del mandato)

| # | Requisito (§8) | Evidencia | Resultado |
|---|---|---|---|
| 1 | Instalador canónico seguro, transaccional, con negativas | `apply-changes.sh` + `TEST-INSTALLER.sh` → `evidence/installer-test-report.txt` (58/58) | **PASS** |
| 2 | FIX-1/2/3 integrados y verificados | Commit A.2; FIX-1 verificado end-to-end en E2E (`localeCheck`); FIX-2 contra los 10 checks reales; FIX-3 en 4 suites (46/46) | **PASS** |
| 3 | FROZEN 8/8 + protegidos intactos | Verificación por fase (git hash-object vs `frozen-hashes.txt`): 8/8 en A, B, C, D; 4/4 protegidos SHA-256 idénticos | **PASS** |
| 4 | Curso Premium completo por pipeline real (`E2E_OFFLINE_DETERMINISTIC`) | `E2E-OfflineDeterministic.test.ts` (1 pass, 145 s): `completed`, PREMIUM_READY **96**, readiness **84** | **PASS** |
| 5 | ZIP + extracción fuera del proyecto + Viewer | E2E `extraction.ok=true` (90 archivos, 0 rutas absolutas, 0 assets faltantes, hash ZIP idéntico) + `viewer.ok=true` (previewSha256 == zipIndexSha256, CSP estricta) | **PASS** |
| 6 | MCQ + SHORT_ANSWER E2E; resto deshabilitado-honesto | MCQ intacto (player + suite delivery 109/109); SA: `ShortAnswerStudentJourney.test.ts` 34/34 (Judge REAL, persistencia, BFF, redacción sin clave). PRACTICAL/PROJECT/DESIGN/CODE_REVIEW/CASE_ANALYSIS siguen `unsupported` honestos (routing CourseWorker intacto) | **PASS** |
| 7 | Experiencia es-PE/PEN correcta | E2E `localeCheck`: brief `country:'pe'` → `{country: Peru, countryCode: pe, locale: es, currency: PEN 'S/' es-PE}` | **PASS** |
| 8 | Seguridad de endpoints sensibles | `RoutingApplyAuth.test.ts` 5/5 (DEF-8 cerrado: fail-closed total) + rutas delivery/judge con el mismo guard + Origin allowlist | **PASS** |
| 9 | DOCX/PPTX/SCORM no anunciados como funcionales | `EXPORT-FORMATS.md` viaja en el paquete (allowlist + test) declarando la naturaleza real de cada formato | **PASS** |
| 10 | Suite sin fallos no explicados | Última corrida completa: 2433/24/4 (2461 tests). Tras los 11 fixes verificados por archivo: **13 fallos restantes, todos clasificados** (tabla §3). 4 skips justificados (LiteLLM 1.84 callbacks — requieren proxy real) | **PASS WITH DOCUMENTED EXCEPTIONS** |
| 11 | Gasto real US$0 | Contadores de frontera en E2E: `blockedExternal: 0`; sin canaries ni proveedores | **PASS** |
| 12 | Paquete reproducible, íntegro, sin secretos | Este ZIP: FULL-DIFF + CHANGESET + MANIFEST_SHA256 + verificación por extracción limpia (§5) | **PASS** |

**Modalidad declarada (§2.1 P8):** el producto queda validado como **fábrica en modo determinista/offline**. El riesgo P8 (failover interno del alias hacia DeepSeek pagado) NO está técnicamente cerrado: la ruta de ejecución en vivo con proveedores queda bloqueada hasta la decisión D-4 del operador. **No se declara FREE_ONLY seguro en vivo.**

## 2. Gates del mandato

- **Gate A (instalador + FIX-1/2/3):** SUPERADO — 58/58 negativas del instalador (traversal, symlink fuera y en padre, protegidos por ruta resuelta, backup corrupto, BASE incorrecto/ausente ×2, colisiones ×2, origen ausente, contrabando, rollback completo verificado, rollback no verificable, integridad ×2, idempotencia); suite 2428 pass en el corte (22 fallos con plan); FROZEN 8/8.
- **Gate B (E2E_OFFLINE_DETERMINISTIC):** SUPERADO — curso completo de 3 módulos × 4 lecciones (36 objetivos, 36 MCQ + 15 SA) por la ruta productiva real (`POST /api/generate-course` con guards reales, CourseWorker FROZEN sin mocks); gates reales: PremiumQualityGate 96/PREMIUM_READY (Gate B de profundidad 99 — se corrigió el defecto real que lo cegaba), V32-6 grounding 51.5% ≥ 50%, PremiumRubric16 + CommercialReadiness 84; ZIP r1 PACKAGED con SHA-256; extracción verificada fuera del proyecto; Viewer byte-idéntico.
- **Gate C (SHORT_ANSWER estudiante):** SUPERADO — 34/34: respuesta → envío autenticado (directa 403/403/400/422/422/404 + BFF 401/200) → Judge REAL (FASE 28B intacto) → feedback/criterios → persistencia (`student-progress.json`, respuesta solo como SHA-256) → visualización restaurable; doble envío contabilizado; fallo del juez → 502 honesto; MCQ intacto; sin clave de calificación en el navegador.
- **Gate D (seguridad/honestidad):** SUPERADO — D.1 auth fail-closed en `/api/providers/routing/apply` (5/5); D.2 ruta legacy documentada como huérfana/no soportada; D.3 EXPORT-FORMATS.md honesto (+ colisión SCORM 1.2/2004 documentada como bloqueo: el mapeo de nombres vive en CourseWorker.ts FROZEN #7); D.4 CSP intacta (limitación documentada: imágenes no renderizan en preview; ZIP extraído funciona); D.5 es-PE/PEN verificado E2E; D.6 estados reales del Dashboard (releases.tsx + gate F4B.4, sin éxito sin ZIP validado).
- **Gate de regresión (§7):** 11 fallos resueltos con evidencia (7 re-pines D-5 documentados, 2 children al contrato D.1, 2 LM transformados a estado PAUSADO/FREE_ONLY). 13 clasificados sin maquillar (§3).

## 3. Tabla nominal de los 13 fallos restantes (clasificados)

| Test | Archivo | Causa raíz | Acción | Estado |
|---|---|---|---|---|
| PremiumRubric16 real-course ×5 (missing_required_metadata, empty_placeholder_content, critical_assessment_failure, critical_alignment_failure, broken_delivery_package) | `commercial/__tests__/PremiumRubric16.test.ts` | Requieren el curso real `course-mug4zhpq-sqaj` (era sep-24) cuyo `experiments/` no viajó en la migración (informe Fase 0/1 §3.3) | Los validadores reales se ejercen con curso completo REAL en el E2E (Gate B). Resolución pendiente: fixture dorado determinista con los defectos conocidos (18 objetivos sin cubrir, quiz sin objectiveId) | **CLASIFICADO — datos históricos ausentes** |
| FASE 30.5B 5.5 + FASE 32 ×3 + 32.1 ×3 + 32.2 ×2 (gates con cursos reales) | `__tests__/Fase30-5B…`, `Fase32…`, `Fase32-1…`, `Fase32-2…` | Ídem: fixtures que requieren cursos generados con proveedor (histórico no migrado) | Ídem — el E2E genera y valida un curso completo de verdad a través de estos mismos gates | **CLASIFICADO — datos históricos ausentes** |
| WP1 R1–R10 (route guards child) | `generate-course/__tests__/WP1-RouteGuards.test.ts` | El child espera la configuración de entorno del repo Windows del operador (claves/vars específicas) | Bloqueo de entorno, no de código; el equivalente aislado ya se valida en WP7-E2E + DeliveryOriginAndChain (109/109) | **CLASIFICADO — entorno del operador** |

**Política aplicada:** nada se borró, silenció ni debilitó para mejorar el conteo. Los 4 skips (T-FREE-28) están justificados: requieren el proxy LiteLLM 1.84.0 real en loopback.

## 4. Defectos REALES del producto corregidos en esta ejecución

1. **CourseArtifactRegistry cegaba el gate de profundidad** (siempre `lessonContents` vacío → "0 words" en toda generación): ahora preserva el tipo del caller; el PremiumQualityGate ve el contenido real (10 → 99).
2. **Contrato cognitivo EVALUATE solo inglés** (toda tarea de evaluación en español fallaba "No stimulus/criteria/alternatives"): patrones es-PE añadidos a los 5 grupos.
3. **Clave de calificación viajaba al navegador**: `assessments/short-answer.json` redactado (sin referenceAnswer/pesos/indicadores/umbral).
4. **Lectura de `/api/providers/routing/apply` sin autenticación** (DEF-8): fail-closed total.

## 5. Contenido y verificación del paquete

```
AICF_V5.2_FINAL_DELIVERY_20261202.zip
├── PROYECTO/                     # árbol completo del proyecto (sin node_modules/.env/secretos/caches)
├── apply-changes.sh              # instalador canónico (para futuros changesets)
├── TEST-INSTALLER.sh             # suite del instalador (58/58)
├── FULL-DIFF.patch               # 63 archivos vs snapshot de entrada (9.399 inserciones)
├── CHANGESET.tsv                 # path/operación/fase/BASE/FINAL por archivo
├── MANIFEST_SHA256.txt           # todos los archivos de la entrega
├── RELEASE-REPORT.md             # este documento
├── INSTALL-GUIDE.md              # instalación/actualización/rollback para Windows
└── evidence/
    ├── installer-test-report.txt # 58/58
    ├── suite-run-full.log        # corrida completa (2433/24/4 — 2461 tests)
    ├── suite-baseline.log        # baseline de entrada (2314/33/4 + 6 errores)
    └── e2e/                      # EVIDENCE.json + ZIP del curso + reportes + manifiestos
```

Verificación: extracción limpia + `sha256sum -c MANIFEST_SHA256.txt` ejecutados tras construir el ZIP.

## 6. Limitaciones restantes (declaradas sin maquillar)

1. **P8 (failover a DeepSeek pagado dentro del alias):** ABIERTO — decisión D-4 del operador. El modo vivo con proveedores queda bloqueado; la fábrica se entrega validada en modo determinista/offline.
2. **Colisión SCORM 1.2/2004:** el mapeo de nombres vive en CourseWorker.ts (FROZEN #7) — documentada, no corregida.
3. **13 fallos de suite clasificados** (§3): requieren datos históricos no migrados o el entorno del operador.
4. **Preview de imágenes en dashboard:** CSP estricta por diseño; el ZIP extraído funciona (verificado).
5. **Progreso de estudiante:** un estudiante anónimo por curso (sin cuentas de usuario) — documentado en la ruta del juez.
6. **Resume durable:** BLOCKED_BY_INVARIANT (FROZEN #7) — sin cambios.
