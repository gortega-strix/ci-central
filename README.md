# ci-central

Plantillas corporativas de CI para los 50 microservicios.

## Contenido

- `setup-ambiente/action.yml` — Composite Action: checkout + Node 26 + caché npm (`actions/cache`) + `npm ci` + typecheck + tests (si hay script `coverage`, corre los umbrales de 90%).
- `.github/workflows/ci-template.yml` — Workflow reutilizable (`workflow_call`):
  recibe `image-name`, buildea local, escanea con Trivy (frena en CRITICAL),
  corre un smoke test del contenedor, publica en GHCR con tag por SHA,
  provenance/SBOM y firma keyless con cosign.

## Supply chain

- Actions de terceros pineadas por SHA de commit con comentario de versión.
- Build con `provenance: mode=max` y `sbom: true`; caché de capas Docker `type=gha`.
- Firma keyless de la imagen por digest (`cosign sign --yes`) → requiere
  `id-token: write` en el workflow consumidor (además de `packages: write`).

## Uso desde un microservicio

```yaml
permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  ci:
    uses: gortega-strix/ci-central/.github/workflows/ci-template.yml@main
    with:
      image-name: api-demo
    permissions:
      contents: read
      packages: write
      id-token: write
```

Nota: la plantilla referencia la composite por ruta absoluta
(`gortega-strix/ci-central/setup-ambiente@main`) porque un `uses: ./...`
dentro de un workflow reutilizable resolvería contra el repo consumidor.

## Aprobación manual (bonus)

El job `despliegue-simulado` vive en el repo consumidor (`api-demo`)
con `environment: produccion`. Creá el Environment en GitHub:

`api-demo > Settings > Environments > New environment: produccion`
+ `Required reviewers: tu usuario`.
