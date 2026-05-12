# QA E2E Challenge – Serenity BDD + Cucumber

Pruebas End-to-End sobre **SauceDemo** (https://www.saucedemo.com) usando el patrón **Screenplay** con Serenity BDD, Cucumber y Selenium WebDriver.

## Estructura del proyecto

```
ejercicio-e2e/
├── src/
│   └── test/
│       ├── java/
│       │   ├── runner/
│       │   │   └── CucumberTestRunner.java   # Runner principal
│       │   ├── stepdefs/
│       │   │   └── LoginStepDefinitions.java # Glue code Cucumber
│       │   ├── tasks/
│       │   │   ├── Login.java                # Tarea: iniciar sesión
│       │   │   └── Logout.java               # Tarea: cerrar sesión
│       │   ├── questions/
│       │   │   ├── IsOnInventoryPage.java    # Question: está en inventario
│       │   │   └── IsErrorDisplayed.java     # Question: hay mensaje de error
│       │   ├── ui/
│       │   │   ├── LoginPage.java            # Page Object: login
│       │   │   └── InventoryPage.java        # Page Object: productos
│       │   └── support/
│       │       └── CustomChromeDriverSource.java
│       └── resources/
│           └── features/
│               └── login/
│                   └── login.feature         # Escenarios de login
├── build.gradle
└── README.md
```

## Escenarios cubiertos

| Escenario | Resultado esperado |
|-----------|-------------------|
| Login exitoso con `standard_user` | Redirige a página de productos |
| Login exitoso con `performance_glitch_user` | Redirige a página de productos |
| Login con usuario bloqueado (`locked_out_user`) | Muestra mensaje de error de acceso |
| Login con credenciales vacías | Muestra mensaje de error de validación |

---

## Requisitos

| Herramienta | Versión mínima |
|-------------|---------------|
| Java JDK | 17 |
| Google Chrome | Última versión estable |
| Gradle | Incluido (Wrapper) |
| Conexión a internet | Requerida |

> **ChromeDriver** es gestionado automáticamente por **WebDriverManager** — no se necesita descargarlo manualmente.

> No se necesita instalar Gradle manualmente; el proyecto incluye **Gradle Wrapper** (`gradlew`).

## Instalación de Java 17

**Windows (Winget):**
```powershell
winget install EclipseAdoptium.Temurin.17.JDK
```

**macOS (Homebrew):**
```bash
brew install --cask temurin@17
```

**Linux:**
```bash
sudo apt-get install temurin-17-jdk
```

Verificar instalación:
```bash
java -version
```

---

## Ejecución

Desde la raíz del proyecto:

```bash
# Windows
gradlew.bat test

# macOS / Linux
./gradlew test
```

> El reporte Serenity se genera automáticamente al finalizar la ejecución.

### Limpiar resultados anteriores y ejecutar

```bash
# Windows
gradlew.bat clean test

# macOS / Linux
./gradlew clean test
```

---

## Reportes generados

| Reporte | Ruta |
|---------|------|
| Serenity HTML (principal) | `target/site/serenity/index.html` |
| Cucumber HTML | `target/cucumber-reports/Cucumber.html` |

Abrir el reporte Serenity:
```powershell
# Windows
start target\site\serenity\index.html

# macOS
open target/site/serenity/index.html

# Linux
xdg-open target/site/serenity/index.html
```

---

## Aplicación bajo prueba

| Propiedad | Valor |
|-----------|-------|
| URL | https://www.saucedemo.com |
| Usuario estándar | `standard_user` / `secret_sauce` |
| Usuario bloqueado | `locked_out_user` / `secret_sauce` |
| Usuario con glitch | `performance_glitch_user` / `secret_sauce` |
