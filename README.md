# GatoFlix Workflows

Repositório central de **GitHub Actions Reusable Workflows** (`workflow_call`) compartilhados entre todos os microsserviços da plataforma **GatoFlix**.

## Workflows disponíveis (`@v1`)

| Workflow | Descrição |
| --- | --- |
| `.github/workflows/java-gradle-ci.yml` | Build Java + Gradle (cache, Dependency Graph, `unitTests`, `integrationTests`, `e2eTests`, relatório agregado JaCoCo, `bootJar` e Trivy FS scan com SARIF) |
| `.github/workflows/docker-build-scan.yml` | Build multi-stage com Docker Buildx + cache GHA, tags semânticas, publicação opcional no GHCR (`ghcr.io`) e Trivy Image scan com SARIF |

*(Workflows de Node.js/TypeScript serão adicionados aqui no mesmo repositório sob o prefixo `node-*.yml` conforme os novos serviços forem criados.)*

## Exemplo de uso (Caller CI)

```yaml
jobs:
  java-ci:
    uses: HarolGyver/gatoflix-workflows/.github/workflows/java-gradle-ci.yml@v1
    with:
      java-version: '27'
      run-e2e: true

  docker-ci:
    needs: java-ci
    uses: HarolGyver/gatoflix-workflows/.github/workflows/docker-build-scan.yml@v1
    with:
      image-name: ${{ github.repository }}
      push: false
```

## Versionamento

- Tags imutáveis por release: `v1.0.0`, `v1.1.0`, etc.
- Tag major flutuante (`v1`) apontando sempre para a versão compatível mais recente da linha `1.x`.
