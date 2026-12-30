# Proyecto Base: Pruebas de Regresión Visual (VRT) con Pixelmatch

[pixelmatch](https://github.com/mapbox/pixelmatch) es una librería pequeña y rápida que compara dos
imágenes píxel a píxel, detecta el _antialiasing_ y genera una imagen con las diferencias. En este
módulo se combina con [Playwright Test](https://playwright.dev), que toma las capturas de pantalla.

Este módulo contiene la configuración base y un ejemplo de regresión visual que pueden usar como
punto de partida para comparar versiones de la aplicación del proyecto.

## Requisitos

- Node.js 24 (`lts/krypton`). El módulo incluye un `.nvmrc`, por lo que pueden usar `nvm use`.
- npm (incluido con Node.js).
- Navegador: `prepare` descarga Chromium para Playwright. En Linux (por ejemplo, en un servidor de
  CI) también se necesitan librerías del sistema: `npx playwright install --with-deps chromium`.

## Instalación

Desde la **raíz del repositorio** del proyecto:

```bash
npm run pixelmatch:install
npm run pixelmatch:prepare
```

> [!IMPORTANT]
> Instalen siempre desde la raíz. `pixelmatch:install` deja las dependencias del módulo en su propia
> carpeta `node_modules`, aisladas de los demás módulos. Un `npm install` dentro de la carpeta del
> módulo instala en la raíz del repositorio y modifica el `package-lock.json` raíz sin ese aislamiento.

## Ejecución

| Acción | Desde la raíz | Desde `vrt/misw-4103-pixelmatch` |
|---|---|---|
| Tomar las capturas y compararlas | `npm run pixelmatch:test` | `npm test` |
| Generar el reporte de imágenes (después de `test`) | `npm run pixelmatch:report` | `npm run report` |
| Ver el reporte HTML de Playwright | — | `npx playwright show-report` |

El reporte de imágenes queda en `test-results/<carpeta-de-la-prueba>/index.html` dentro del módulo,
junto a las capturas `before-*.png`, `after-*.png` y la diferencia `compare-*.png`.

## Estructura

```plaintext
misw-4103-pixelmatch/
├── .nvmrc
├── package.json
├── abp.cjs                # lee la configuración de la aplicación bajo pruebas (.env y .env.sesion)
├── playwright.config.js   # configuración de Playwright Test
├── vrt.config.js          # opciones de pixelmatch
├── index.js               # genera el reporte HTML de imágenes
├── public/index.css       # estilos del reporte
└── e2e/
    └── example.spec.js    # ejemplo incluido
```

`test-results/` y `playwright-report/` están en el `.gitignore`, igual que todos los `*.png` y
`*.html` del módulo.

## Configuración

La URL de las dos versiones de la aplicación bajo pruebas (ABP) está en el archivo `.env` de la raíz
del repositorio, y su administrador, en `.env.sesion`, los mismos que usa `npm run abp:up` para
desplegar Ghost. No los copien en el módulo: `abp.cjs` lee esos archivos. Las variables disponibles
son `ABP_URL` (versión base), `ABP_RC_URL` (versión nueva), `ABP_ADMIN_NAME`, `ABP_ADMIN_EMAIL` y
`ABP_ADMIN_PASSWORD`. Una variable de entorno con el mismo nombre tiene prioridad sobre esos
archivos; fuera de un repositorio del proyecto (sin `.env` ni `.env.sesion`) se usan los valores por
defecto de `abp.cjs`. Las pruebas importan las variables así:

```javascript
import abp from "../abp.cjs";

await page.goto(`${abp.ABP_RC_URL}/ghost/`);
```

Las llaves propias del equipo (por ejemplo, `DIN_KEY` y `ALE_SEED`, de la generación de datos) van
en `.env.secrets`, en la raíz del repositorio: no se versiona, y `abp.cjs` lo carga en las variables
de entorno si existe.

- **`playwright.config.js`**: `use.baseURL` es `ABP_URL`, la versión base de la aplicación
  (`page.goto("/ghost/")`); `outputDir` es `./test-results`; solo se usa Chromium.
- **`vrt.config.js`**: opciones que se pasan a `pixelmatch`:
  - `threshold` (0 a 1): sensibilidad por píxel; valores menores detectan diferencias más pequeñas.
  - `includeAA`: si es `true`, los píxeles de _antialiasing_ también cuentan como diferencia.
  - `alpha`: opacidad de la imagen original en el fondo de la imagen de diferencias.
  - `aaColor` y `diffColor`: colores con los que se pintan el _antialiasing_ y las diferencias.

## Ejemplo incluido

`e2e/example.spec.js` abre la página de registro del demo
[angular-6-registration-login-example](https://angular-6-registration-login-example.stackblitz.io) alojado en StackBlitz (no la ABP), inicia el proyecto
y toma una captura; llena el formulario con el nombre, el correo y la contraseña de `ABP_ADMIN_*`,
toma otra captura y las compara con `pixelmatch`. En la carpeta del navegador, en `test-results/`,
deja las tres imágenes y un `resultados.json` con un elemento de la misma forma que el de la
[comparación del proyecto](#comparación-del-proyecto). `report` arma una página con las tres imágenes
y el porcentaje.
Muestra cómo usar las credenciales de `.env.sesion` sin resolver las pruebas del proyecto.

El ejemplo **no tiene aserciones**: siempre pasa y sirve para ver el flujo completo. El valor que
retorna `pixelmatch` es la cantidad de píxeles distintos; dividido por el total de píxeles de la
imagen da el porcentaje de diferencia.

## Comparación del proyecto

En el proyecto, los escenarios E2E toman una captura después de cada paso en las dos versiones de la
aplicación, y `npm run pixelmatch:test`, desde la raíz del repositorio y sin intervención manual, las
compara. Todo queda en la carpeta `screenshots/` de la raíz del repositorio, que está en el
`.gitignore`:

```plaintext
screenshots/
├── base/<herramienta>/ESC-##/NN.png   # captura del paso NN en la versión base
├── rc/<herramienta>/ESC-##/NN.png     # captura del mismo paso en la versión rc
└── reporte/
    ├── index.html                     # reporte de la comparación
    └── resultados.json                # un elemento por paso comparado
```

`<herramienta>` es el módulo E2E que tomó la captura (`cypress`, `playwright`, `puppeteer` o
`kraken`). `resultados.json` es una lista con un elemento por paso comparado:

```json
[
  {
    "herramienta": "kraken",
    "escenario": "ESC-21",
    "paso": 3,
    "porcentaje": 12.5,
    "base": "../base/kraken/ESC-21/03.png",
    "rc": "../rc/kraken/ESC-21/03.png",
    "diferencias": "kraken/ESC-21/03.png"
  }
]
```

`porcentaje` es la diferencia entre las dos capturas, de 0 a 100, y `base`, `rc` y `diferencias` son
las rutas de las tres imágenes, relativas a `screenshots/reporte/`. Si las dos capturas son
idénticas, `porcentaje` es 0 y `diferencias` puede ser `null`. `index.html` muestra, para cada
paso, las imágenes y el porcentaje, agrupados por herramienta y escenario. El ejemplo incluido
compara dos capturas de otra página: el script `test` de `package.json` es el que debe ejecutar la
comparación del proyecto.

## Solución de problemas

- **`Executable doesn't exist at …`**: falta el navegador; ejecuten `npm run pixelmatch:prepare`.
- **`Image sizes do not match`**: pixelmatch solo compara imágenes del mismo tamaño; usen el mismo
  _viewport_ (y `fullPage` igual) en las dos capturas.
- **`No test result folders found`** al generar el reporte: ejecuten antes `pixelmatch:test`. Si
  cambian el nombre del archivo, del `describe` o de la prueba, actualicen `OUTPUT_FOLDER_PREFIX` en
  `index.js`, porque Playwright nombra la carpeta de resultados con ellos.
- **Al fallar una prueba la terminal se queda esperando**: Playwright abrió su reporte HTML; usen
  `Ctrl+C` o definan `PW_TEST_HTML_REPORT_OPEN=never`.
- **Advertencia `EBADENGINE`**: están usando una versión de Node.js anterior a la 24.

## Referencias

- [pixelmatch](https://github.com/mapbox/pixelmatch)
- [Capturas de pantalla en Playwright](https://playwright.dev/docs/screenshots)
- [Documentación de Playwright Test](https://playwright.dev/docs/intro)
