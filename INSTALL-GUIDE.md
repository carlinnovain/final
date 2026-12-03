# INSTALL-GUIDE — AICF V5.2 FINAL DELIVERY (operador Windows)

## 0. Qué es este paquete

Entrega final del mandato 08: proyecto completo actualizado + evidencias. El árbol
`PROYECTO/` es el estado final verificado; `FULL-DIFF.patch` y `CHANGESET.tsv`
documentan cada cambio respecto del snapshot de entrada (migración 4de387b6 + REPAIR).

## 1. Instalación desde cero (entorno nuevo)

```powershell
# 1) Copiar PROYECTO/ a tu ruta de trabajo (ej. C:\ai-course-factory-v3)
# 2) Dependencias
cd C:\ai-course-factory-v3
bun install --frozen-lockfile
# 3) Configurar entorno (NUNCA incluyas .env en el repo)
copy .env.example .env   # y completa los valores de tu operador
# 4) Verificación offline (US$0)
bun test
bun run lint
```

## 2. Actualización de tu repositorio existente

SI tu repositorio Windows está en el estado del snapshot de entrada (migración +
ENTREGA + REPAIR), puedes aplicar los cambios con el instalador canónico:

1. Extrae este ZIP en una carpeta temporal (ej. `C:\aicf-final-delivery`).
2. Desde la RAÍZ de tu repositorio AICF (donde está `package.json`):

```bash
bash /c/aicf-final-delivery/PROYECTO-installer/apply-changes.sh /c/aicf-final-delivery/changeset-pkg
```

El instalador: valida contención realpath (rechaza `..`, rutas absolutas, symlinks),
verifica SHA-256 de cada payload contra el manifiesto, respalda y re-verifica cada
archivo contra su hash BASE, aplica transaccionalmente y restaura con verificación
si algo falla. Ante cualquier CONFLICTO (tu árbol divergió del estado base), NO
modifica nada y te lo reporta.

> Nota: el changeset-pkg (CHANGESET.tsv + SHA256SUMS.txt + payload src/) se genera
> desde CHANGESET.tsv de este paquete con el mismo formato del REPAIR anterior. Si
> prefieres no usar el instalador, aplica `FULL-DIFF.patch` con tu herramienta
> habitual tras verificar que tu árbol coincide con los hashes BASE de CHANGESET.tsv.

## 3. Rollback

- El instalador conserva backups `.bak-<timestamp>` de cada archivo modificado y
  restaura automáticamente (con verificación de hash) si la aplicación falla a mitad.
- Para revertir manualmente la actualización completa: restaura desde los backups
  `.bak-*` conservados, o aplica `git apply -R FULL-DIFF.patch` si usas git.
- Siempre verifica tras cualquier operación: `bun test` (los pines FROZEN detectan
  cualquier divergencia).

## 4. Verificación post-instalación (offline, US$0)

```bash
bun test src/lib/runtime/course/delivery/          # 109 pass (builder + delivery + preview)
bun test "src/app/api/course/[id]/delivery/short-answer/judge/__tests__/"  # 34 comprobaciones SA
bun test src/app/api/generate-course/__tests__/E2E-OfflineDeterministic.test.ts  # ~145 s, curso completo
bash installer/TEST-INSTALLER.sh                   # 58/58
bun test                                           # suite completa (ver RELEASE-REPORT §3)
```

## 5. Invariantes que tu entorno debe respetar

- FROZEN 8/8 (verificados por la propia suite con `MIGRATION-METADATA/frozen-hashes.txt`).
- Protegidos: `free-only-approval.json`, `FreeOnlyRoutingGuard.ts`, `PoolMutationGuard.ts`,
  `litellm-config.yaml`, `.env`, `spend-authorization.json` (ausente = estado US$0).
- FREE_ONLY/US$0: ninguna llamada a proveedores pagados; el E2E usa fronteras deterministas.
- El modo con proveedores en vivo queda bloqueado hasta resolver P8 (decisión D-4).
