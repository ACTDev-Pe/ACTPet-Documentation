# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

## 4.1. Software Configuration Management

### 4.1.1. Software Development Environment Configuration

### 4.1.2. Source Code Management

Git registra las modificaciones y GitHub aloja los repositorios de la organización del equipo. El repositorio de los Web Services conserva el código y las pruebas unitarias y de integración. La [Tabla 4.2](#tabla-4-2) identifica el repositorio de cada producto.

<a id="tabla-4-2"></a>

**Tabla 4.2**

*Repositorios de los productos de la solución*

| Producto | Repositorio | Contenido relevante |
|:---|:---|:---|
| Landing Page | []() |  |
| Web Services | []() |  |

El equipo aplica GitFlow (Driessen, 2010). La [Tabla 4.3](#tabla-4-3) define las ramas, su origen, su integración y la convención de nombres.

<a id="tabla-4-3"></a>

**Tabla 4.3**

*Ramas de GitFlow y convenciones de nombre*

<div style="font-size: 12px; line-height: 1.45;">

| Rama | Propósito | Origen | Integración | Convención de nombre |
|:---|:---|:---|:---|:---|
| main | Versiones publicadas | Inicialización | Recibe release y hotfix | `main` |
| develop | Integración del desarrollo | main | Recibe feature y correcciones | `develop` |
| feature | Una funcionalidad por rama | develop | develop | `feature/<story-id>-<short-description>` |
| release | Preparación de una versión | develop | main y develop | `release/<MAJOR.MINOR.PATCH>` |
| hotfix | Corrección de una versión publicada | main | main y develop | `hotfix/<MAJOR.MINOR.PATCH>` |

</div>

Los mensajes de commit siguen Conventional Commits con la estructura `<type>[optional scope][!]: <description>`, por ejemplo `docs(chapter-1): add problem statement` y `fix(reservations): reject unavailable lots`. Las versiones siguen Semantic Versioning con el formato `MAJOR.MINOR.PATCH`, que distingue cambios incompatibles, funcionalidades compatibles y correcciones compatibles.


### 4.1.3. Source Code Style Guide & Conventions

### 4.1.4. Software Deployment Configuration
