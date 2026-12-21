# ci-central

Plantillas corporativas de CI para los 50 microservicios.

## Contenido

- `setup-ambiente/action.yml` — Composite Action: checkout + Node 26 + caché npm (`actions/cache`) + `npm ci` + tests.
- `.github/workflows/ci-template.yml` — Workflow reutilizable (`workflow_call`):
  recibe `image-name`, buildea local, escanea con Trivy (frena en CRITICAL),
  publica en GHCR con tag por SHA.

## Uso desde un microservicio

```yaml
jobs:
  ci:
    uses: gortega-strix/ci-central/.github/workflows/ci-template.yml@main
    with:
      image-name: api-demo
```

Nota: la plantilla referencia la composite por ruta absoluta
(`gortega-strix/ci-central/setup-ambiente@main`) porque un `uses: ./...`
dentro de un workflow reutilizable resolvería contra el repo consumidor.

## Aprobación manual (bonus)

El job `despliegue-simulado` vive en el repo consumidor (`api-demo`)
con `environment: produccion`. Creá el Environment en GitHub:

`api-demo > Settings > Environments > New environment: produccion`
+ `Required reviewers: tu usuario`.
