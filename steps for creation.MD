Hier is het volledige, stap-voor-stap draaiboek om een polyglot Nx.dev-monorepo op te zetten met:

Angular frontend (apps/angular-web)
React frontend (apps/react-web)
Spring Boot backend (apps/backend)
Gedeelde OpenAPI-contractlibrary (libs/api-contract) die de bron is voor backend- en frontend-types/clients
Één gedeeld Playwright E2E-project (apps/e2e) voor zowel React als Angular
Framework-onafhankelijke shared libraries (libs/shared/*) + TypeScript path mappings (tsconfig.base.json)
package.json scripts zodat je geen Nx-commando's hoeft te onthouden

Let op: In Nx-versies van 2025/2026 gebruiken workspaces doorgaans tsconfig.base.json (root path aliases) in combinatie met project.json of inferred targets via plugins (@nx/angular/plugin, @nx/react/plugin, @nx/playwright/plugin en eventueel @nx/gradle / Maven project.json voor Spring Boot).

Stap 1: Lokale Nx-workspace aanmaken & GitHub-repo koppelen

# 1. Maak de workspace (lege/preset-basis voor polyglot setups)
npx create-nx-workspace@latest platform-monorepo --preset=apps --nxCloud=skip
cd platform-monorepo

# 2. Installeer de benodigde Nx-plugins (houd versies synchroon met nx)
npm install -D @nx/angular @nx/react @nx/js @nx/playwright @nx/eslint-plugin openapi-typescript-codegen
# Optioneel voor OpenAPI generator CLI via npm of gebruik een Docker/Java OpenAPI Generator

Koppel daarna je GitHub repository (maak eerst een lege repo aan op GitHub, bijv. jouw-org/platform-monorepo):

## Stap 2: Frontend-apps & framework-onafhankelijke shared libraries genereren
```Bash
git branch -M main
git remote add origin https://github.com/jouw-org/platform-monorepo.git
git add .
git commit -m "chore: init nx monorepo"
git push -u origin main
```

```Bash
# Angular frontend (zonder aparte e2e-app, we gebruiken 1 gedeeld Playwright-project)
npx nx g @nx/angular:app apps/angular-web --routing --style=scss --e2eTestRunner=none

# React frontend (Vite/bundlers via @nx/react)
npx nx g @nx/react:app apps/react-web --routing --style=scss --e2eTestRunner=none

# Framework-onafhankelijke shared libraries (geen Angular/React-dependency!)
npx nx g @nx/js:lib libs/shared/utils --bundler=tsc --unitTestRunner=vitest
npx nx g @nx/js:lib libs/shared/types --bundler=tsc --unitTestRunner=none

# OpenAPI contract library (bevat openapi.yaml + gegenereerde TS-clients)
npx nx g @nx/js:lib libs/api-contract --bundler=tsc --unitTestRunner=none
```

## Stap 3: Spring Boot backend in apps/backend plaatsen

Plaats je Maven- of Gradle-project in apps/backend (bijv. met pom.xml of build.gradle.kts) en geef het een project.json zodat Nx het herkent in de dependency graph en caching kan toepassen:

```Bash
mkdir -p apps/backend/src/main/resources/openapi
```

Maak apps/backend/project.json:

```json
{
  "name": "backend",
  "$schema": "../../node_modules/nx/schemas/project-schema.json",
  "projectType": "application",
  "sourceRoot": "apps/backend/src",
  "tags": ["scope:backend", "type:app"],
  "targets": {
    "build": {
      "executor": "nx:run-commands",
      "outputs": ["{projectRoot}/target"],
      "options": {
        "command": "mvn -f apps/backend/pom.xml -DskipTests package"
      }
    },
    "serve": {
      "executor": "nx:run-commands",
      "continuous": true,
      "options": {
        "command": "mvn -f apps/backend/pom.xml spring-boot:run"
      }
    },
    "test": {
      "executor": "nx:run-commands",
      "options": {
        "command": "mvn -f apps/backend/pom.xml test"
      }
    }
  }
}

```

## Stap 4: Één gedeeld Playwright E2E-project voor React én Angular

Genereer één Playwright-project op apps/e2e:

```Bash
npx nx g @nx/playwright:project apps/e2e --project=angular-web
```

Configureer apps/e2e/playwright.config.ts met Playwright projects voor zowel react als angular, zodat je met één framework/runner beide apps kunt testen:

```Typescript
import { defineConfig, devices } from '@playwright/test';

const target = process.env.E2E_TARGET ?? 'react';
const port = target === 'angular' ? 4200 : 4201;
const baseURL = process.env.E2E_BASE_URL ?? `http://localhost:${port}`;

export default defineConfig({
  testDir: './src',
  fullyParallel: true,
  use: {
    baseURL,
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'react-chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'angular-chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});

```

## Stap 5: OpenAPI contract-first workflow (Spring Boot + React + Angular)

1. Single source of truth: bewaar je specificatie op libs/api-contract/openapi.yaml.
2. Backend (Spring Boot): gebruik openapi-generator-maven-plugin (of Gradle equivalent) in apps/backend/pom.xml om API-interfaces en DTO's te genereren vanuit ../../libs/api-contract/openapi.yaml.
3. Frontend (React & Angular): genereer TypeScript-modellen en fetch/Axios-clients in libs/api-contract/src/generated (via openapi-typescript of openapi-typescript-codegen), en importeer die via het workspace-alias @platform/api-contract.

Voorbeeld libs/api-contract/project.json target:

```json
{
  "targets": {
    "codegen": {
      "executor": "nx:run-commands",
      "inputs": ["{projectRoot}/openapi.yaml"],
      "outputs": ["{projectRoot}/src/generated"],
      "options": {
        "commands": [
          "npx openapi-typescript-codegen --input libs/api-contract/openapi.yaml --output libs/api-contract/src/generated --client fetch"
        ],
        "parallel": false
      }
    }
  }
}


```

## Stap 6: tsconfig.base.json, module boundaries & nx.json tsconfig.base.json (centrale path mappings)



```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "rootDir": ".",
    "sourceMap": true,
    "declaration": false,
    "moduleResolution": "bundler",
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "importHelpers": true,
    "target": "es2022",
    "module": "esnext",
    "lib": ["es2022", "dom"],
    "skipLibCheck": true,
    "skipDefaultLibCheck": true,
    "baseUrl": ".",
    "paths": {
      "@platform/api-contract": ["libs/api-contract/src/index.ts"],
      "@platform/shared-types": ["libs/shared/types/src/index.ts"],
      "@platform/shared-utils": ["libs/shared/utils/src/index.ts"]
    }
  }
}


```

Module boundaries afdwingen in nx.json / ESLint

Geef elke lib en app expliciete tags in zijn project.json (bijv. scope:shared, scope:angular, scope:react, scope:backend) en activeer @nx/enforce-module-boundaries in eslint.config.mjs:

- scope:shared mag geen imports hebben uit apps/*, @angular/* of react.
- libs/api-contract blijft framework-agnostisch.

Stap 7: package.json scripts (geen Nx-commando's meer onthouden)

Zet deze scripts in de root package.json:

```json
{
  "scripts": {
    "dev:backend": "nx serve backend",
    "dev:angular": "nx serve angular-web",
    "dev:react": "nx serve react-web",
    "dev:all": "nx run-many -t serve --projects=backend,angular-web,react-web --parallel=3",
    "api:generate": "nx run api-contract:codegen && mvn -f apps/backend/pom.xml generate-sources",
    "build:all": "nx run-many -t build --all",
    "build:affected": "nx affected -t build",
    "test:all": "nx run-many -t test --all",
    "test:affected": "nx affected -t test",
    "lint:all": "nx run-many -t lint --all",
    "e2e:react": "E2E_TARGET=react E2E_BASE_URL=http://localhost:4201 nx e2e e2e -- --project=react-chromium",
    "e2e:angular": "E2E_TARGET=angular E2E_BASE_URL=http://localhost:4200 nx e2e e2e -- --project=angular-chromium",
    "e2e:all": "npm run e2e:react && npm run e2e:angular",
    "graph": "nx graph",
    "deps:fix": "nx sync"
  }
}


```

## Stap 8: GitHub Actions CI (affected targets)

Maak .github/workflows/ci.yml zodat PR's enkel geraakte projecten bouwen en testen:

```yaml
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  nx-ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
          cache: maven
      - run: npm ci
      - run: npx nx affected -t lint test build --base=origin/main~1 --head=HEAD

```



```Bash

```



```Bash

```


```Bash

```


```Bash

```


```Bash

```


```Bash

```


```Bash

```


