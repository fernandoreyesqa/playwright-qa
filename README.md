# Playwright + Cucumber (Gherkin) - Framework de Automatización

Framework de automatización E2E sobre [SauceDemo](https://www.saucedemo.com/) con Playwright, Cucumber (BDD en español) y Page Object Model, integrado en CI/CD con **GitHub Actions** y **Jenkins**.

## Tecnologías utilizadas
- [Playwright](https://playwright.dev/) - Automatización de browsers
- [Cucumber](https://cucumber.io/) - Framework BDD
- [TypeScript](https://www.typescriptlang.org/) - Lenguaje de programación
- [Allure](https://allurereport.org/) - Reportes de ejecución
- [GitHub Actions](https://docs.github.com/actions) - CI en cada Pull Request
- [Jenkins](https://www.jenkins.io/) + [Docker](https://www.docker.com/) - Ejecución por módulo y regresión programada

---

## Instalación

```bash
npm install
npx playwright install
```

---

## Estructura del proyecto
```
playwright-qa/
├── .github/workflows/      ← Pipeline de GitHub Actions
├── jenkins/                ← Docker Compose para levantar Jenkins local
├── features/               ← Escenarios en Gherkin (.feature)
│   ├── login/
│   ├── inventory/
│   ├── carro/
│   └── checkout/
├── step-definitions/       ← Implementación de los pasos
├── pageobjesct/            ← Page Object Model
├── support/                ← Hooks y configuración
│   ├── hooks.ts
│   └── env.ts
├── config/                 ← Configuración de entorno
├── allure-results/         ← Resultados de ejecución (generado automáticamente)
├── allure-report/          ← Reporte HTML (generado automáticamente)
├── evidencia/              ← Screenshots
├── Jenkinsfile             ← Pipeline de Jenkins (parametrizado por tags)
├── cucumber.json
├── playwright.config.ts
└── tsconfig.json
```

---

## Ejecutar tests

### Todos los features
```bash
npm run test:bdd
```

### Por módulo (tag)
```bash
# Login
npx cucumber-js --tags "@login"

# Inventario
npx cucumber-js --tags "@inventario"

# Carro de compras
npx cucumber-js --tags "@carro"

# Checkout
npx cucumber-js --tags "@checkout"
```

> **PowerShell:** los tags siempre van entre comillas (`"@login"`); sin ellas PowerShell interpreta `@login` como una variable.

### Combinar tags
```bash
# Varios módulos
npx cucumber-js --tags "@login or @inventario"

# Excluir un módulo
npx cucumber-js --tags "not @checkout"
```

### Validar steps sin ejecutar el browser
```bash
npx cucumber-js --dry-run
```

---

## Tags disponibles

| Tag | Descripción |
|-----|-------------|
| `@login` | Tests del módulo de login |
| `@inventario` | Tests del módulo de inventario |
| `@carro` | Tests del módulo de carro de compras |
| `@checkout` | Tests del módulo de checkout |

---

## Reporte Allure

```bash
# Generar y abrir el reporte
npm run allure:report

# Solo generar
npm run allure:generate

# Solo abrir
npm run allure:open
```

---

## Ambientes disponibles

| Ambiente | Archivo |
|----------|---------|
| QA | `.env.qa` |
| Pre-producción | `.env.preprod` |

Para cambiar de ambiente:
```bash
# QA (por defecto)
npm run test:bdd

# Pre-producción (bash)
ENV=preprod npm run test:bdd
```
```powershell
# Pre-producción (PowerShell)
$env:ENV="preprod"; npm run test:bdd
```

---

## CI/CD

### GitHub Actions — validación de Pull Requests

Workflow: `.github/workflows/playwright-tests.yml`

- Se ejecuta en cada **push** y **pull request** hacia `main` y `develop`.
- Detecta qué carpetas de `features/` cambiaron y ejecuta **solo los tags afectados** (por ejemplo, un cambio en `features/login` ejecuta `@login`). Si cambian varios módulos, los combina (`@login or @carro`); si el cambio no toca features, ejecuta la suite completa.
- El job falla si falla cualquier escenario (`set -o pipefail`), por lo que actúa como filtro antes del merge.
- Sube el log y `allure-results` como artifact, incluso cuando el build falla.

Flujo de ramas: `feature/*` → `develop` → `main`, siempre mediante Pull Request.

### Jenkins — ejecución por módulo y regresión

Jenkins corre en Docker y cada build se ejecuta dentro de la imagen oficial `mcr.microsoft.com/playwright`, por lo que no requiere instalar Node ni navegadores en el servidor.

Un único `Jenkinsfile` sirve para todos los jobs: el parámetro `TAGS` (por defecto `auto`) resuelve el tag a partir del nombre del job.

| Job | Ejecuta | Disparo |
|-----|---------|---------|
| `qa-login` | `@login` | Manual |
| `qa-inventario` | `@inventario` | Manual |
| `qa-carro` | `@carro` | Manual |
| `qa-checkout` | `@checkout` | Manual |
| `qa-regresion` | Suite completa | Nuevos commits en `develop` + lunes a viernes ~02:00 |

Esto permite ejecutar solo el módulo en el que se está trabajando y reservar la regresión completa para la ejecución programada.

#### Levantar Jenkins en local

Requisitos: Docker Desktop (backend WSL2 en Windows).

```bash
cd jenkins
docker compose up -d --build
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

1. Abrir `http://localhost:9090`, ingresar la clave inicial e instalar los plugins sugeridos.
2. Instalar los plugins **Docker Pipeline** y **HTML Publisher**.
3. Crear el job `qa-regresion` de tipo **Pipeline** → *Pipeline script from SCM* → Git → este repositorio, rama `*/develop`, Script Path `Jenkinsfile`. En *Triggers*, activar *Consultar repositorio (SCM)* con `H/5 * * * *`.
4. Crear `qa-login`, `qa-inventario`, `qa-carro` y `qa-checkout` con **Copy from** `qa-regresion`, desactivando el polling en cada uno.
5. Ejecutar cada job una vez para que Jenkins registre el parámetro `TAGS` y el cron.

> Si `.env.qa` no está en el repositorio, crear en Jenkins una credencial **Secret file** con ID `ENV_QA` que contenga ese archivo; el pipeline la copia antes de ejecutar los tests.

---

## Palabras clave Gherkin en español

Agregar `# language: es` al inicio del archivo `.feature` para usar las palabras clave en español.

| Inglés | Español |
|--------|---------|
| `Feature` | `Característica` |
| `Scenario` | `Escenario` |
| `Given` | `Dado` / `Dada` |
| `When` | `Cuando` |
| `Then` | `Entonces` |
| `And` | `Y` |
| `But` | `Pero` |
| `Scenario Outline` | `Esquema del escenario` |
| `Examples` | `Ejemplos` |

> **Importante:** Las palabras clave en español solo aplican en los archivos `.feature`.
> Los step definitions en TypeScript siempre usan `Given`, `When`, `Then`.