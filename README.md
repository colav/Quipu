<div align="center">

# 📚 Quipu

**Documentación de la API de [quyca](https://github.com/colav/quyca), el backend de ImpactU**

[![Documentación](https://img.shields.io/badge/docs-Mintlify-0D9373)](https://help.impactu.colav.co/)
[![Hecho con Mintlify](https://img.shields.io/badge/hecho%20con-Mintlify-0D9373)](https://mintlify.com)
[![Licencia](https://img.shields.io/badge/licencia-BSD--3--Clause-blue)](#-licencia)

[Ver la documentación](https://help.impactu.colav.co/) · [Repositorio de quyca](https://github.com/colav/quyca) · [Colav](http://colav.udea.edu.co/)

</div>

---

## ✨ ¿Qué es Quipu?

Quipu reúne la documentación de los endpoints de **quyca**, la API en Python (Flask + Pydantic + MongoDB) que sirve a la plataforma ImpactU de Colav.

Está construida con [Mintlify](https://mintlify.com) y escrita **a mano en MDX**, a partir del código real de quyca y de respuestas reales de la API. Esto es intencional: varios comentarios `apidoc` del código estaban desactualizados (por ejemplo, usaban `limit` en lugar de `max`, o rutas sin el prefijo `/search`), así que la fuente de verdad es el comportamiento actual de la API.

## 🗂️ Cobertura

| Grupo                      | Estado         | Endpoints | Indicadores |
| -------------------------- | -------------- | --------- | ----------- |
| **Search**                 | ✅ Documentado | 10        | —           |
| **Affiliation**            | ✅ Documentado | 9         | 30          |
| **Person**                 | ✅ Documentado | 8         | 16          |
| **Source**                 | ✅ Documentado | 5         | 1           |
| **Work**                   | ✅ Documentado | 3         | —           |
| **Patent**                 | ✅ Documentado | 2         | —           |
| **Project**                | ✅ Documentado | 2         | —           |
| **Geo**                    | ✅ Documentado | 3         | —           |
| **APC**                    | ✅ Documentado | 3         | —           |
| **Completer**              | ✅ Documentado | 3         | —           |
| **Autenticación**          | ✅ Documentado | 3         | —           |
| **Usuarios**               | ✅ Documentado | 9         | —           |
| **Submit**                 | ✅ Documentado | 4         | —           |
| **Observatorios**          | ✅ Documentado | 2         | —           |
| **Datos abiertos**         | ✅ Documentado | 9         | —           |
| **Sistema**                | ✅ Documentado | 3         | —           |

### 🔍 Endpoints del grupo Search

| Página                              | Endpoint                                              |
| ----------------------------------- | ----------------------------------------------------- |
| Buscar personas                     | `GET /search/person`                                  |
| Buscar productos                    | `GET /search/works`                                   |
| Filtros disponibles de productos    | `GET /search/works/filters`                           |
| Buscar afiliaciones                 | `GET /search/affiliations/{affiliation_type}`         |
| Filtros disponibles de afiliaciones | `GET /search/affiliations/{affiliation_type}/filters` |
| Buscar fuentes                      | `GET /search/sources`                                 |
| Filtros disponibles de fuentes      | `GET /search/sources/filters`                         |
| Buscar patentes                     | `GET /search/patents`                                 |
| Buscar proyectos                    | `GET /search/projects`                                |
| Buscar entidades geográficas        | `GET /search/geo/{geo_type}`                          |

### 🏛️ Endpoints del grupo Affiliation

| Página                     | Endpoint                                                                         |
| -------------------------- | -------------------------------------------------------------------------------- |
| Obtener una afiliación     | `GET /affiliation/{affiliation_type}/{affiliation_id}`                           |
| Afiliaciones relacionadas  | `GET /affiliation/{affiliation_type}/{affiliation_id}/affiliations`              |
| Productos de investigación | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/products`         |
| Filtros de productos       | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/products/filters` |
| Exportar productos a CSV   | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/products/csv`     |
| Exportar productos a Excel | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/products/excel`   |
| Patentes                   | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/patents`          |
| Proyectos                  | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/projects`         |
| Noticias                   | `GET /affiliation/{affiliation_type}/{affiliation_id}/research/news`             |

El endpoint de productos acepta el parámetro `plot` para devolver uno de los **30 indicadores** del [catálogo de indicadores de afiliación](https://help.impactu.colav.co/api-reference/affiliation/plots/overview).

### 👤 Endpoints del grupo Person

| Página                     | Endpoint                                            |
| -------------------------- | --------------------------------------------------- |
| Obtener un autor           | `GET /person/{person_id}`                           |
| Productos de investigación | `GET /person/{person_id}/research/products`         |
| Filtros de productos       | `GET /person/{person_id}/research/products/filters` |
| Exportar productos a CSV   | `GET /person/{person_id}/research/products/csv`     |
| Exportar productos a Excel | `GET /person/{person_id}/research/products/excel`   |
| Patentes                   | `GET /person/{person_id}/research/patents`          |
| Proyectos                  | `GET /person/{person_id}/research/projects`         |
| Noticias                   | `GET /person/{person_id}/research/news`             |

El endpoint de productos acepta el parámetro `plot` para devolver uno de los **16 indicadores** del [catálogo de indicadores de autores](https://help.impactu.colav.co/api-reference/person/plots/overview).

### 🗞️ Endpoints del grupo Source

| Página                     | Endpoint                                   |
| -------------------------- | ------------------------------------------ |
| Obtener una fuente         | `GET /source/{source_id}`                  |
| Productos de investigación | `GET /source/{source_id}/products`         |
| Filtros de productos       | `GET /source/{source_id}/products/filters` |
| Exportar productos a CSV   | `GET /source/{source_id}/products/csv`     |
| Exportar productos a Excel | `GET /source/{source_id}/products/excel`   |

El CSV y el Excel tienen la misma estructura de columnas que la exportación de afiliación, con la columna adicional `scimago_quartile`.

El endpoint de productos acepta el parámetro `plot` para devolver el **1 indicador** del [catálogo de indicadores de fuentes](https://help.impactu.colav.co/api-reference/source/plots/overview).

### 📄 Endpoints del grupo Work

| Página                 | Endpoint                      |
| ---------------------- | ----------------------------- |
| Obtener un producto    | `GET /work/{work_id}`         |
| Buscar por DOI         | `GET /work?doi=<doi>`         |
| Autores de un producto | `GET /work/{work_id}/authors` |

El `work_id` es el primer identificador externo del producto (DOI, OpenAlex, ScienTI, Minciencias, handle…), con sus `/` sin codificar. Ver [Identificador del producto](https://help.impactu.colav.co/api-reference/work/get-work#identificador-del-producto).

### 🔭 Endpoints del grupo Observatorios

| Página                             | Endpoint                                          |
| ---------------------------------- | ------------------------------------------------- |
| Datos de un tablero                | `GET /observatories/{slug}/boards/{board}/bundle` |
| Fechas de corte de un observatorio | `GET /observatories/{slug}/cut`                   |

El observatorio que existe hoy es `atlas-udea` (el slug anterior, `vri-udea`, sigue funcionando). Sus tableros son `1`, `2`, `3` y `agendas`.

### 📊 Endpoints del grupo Datos abiertos

El visor de tablas lee la copia relacional de ImpactU en ClickHouse y tiene sus propias convenciones (parámetros en español, límites por visitante, descarga CSV). Está en `api.dev.impactu.colav.co` y todavía no en producción, así que sus páginas apuntan a esa URL. Ver la [introducción del grupo](https://help.impactu.colav.co/api-reference/datos/introduction).

| Página                          | Endpoint                        |
| ------------------------------- | ------------------------------- |
| Versión de los datos            | `GET /datos/version`            |
| Catálogo del visor              | `GET /datos/catalogo`           |
| Filas de un tema                | `GET /datos/{tema}`             |
| Conteos de un tema              | `GET /datos/{tema}/conteos`     |
| Sugerencias para los buscadores | `GET /datos/{tema}/sugerir`     |
| Detalle de un registro          | `GET /datos/{tema}/detalle`     |
| Descargar en CSV                | `GET /datos/{tema}/csv`         |
| Estimar una descarga            | `GET /datos/{tema}/csv/estimar` |
| Archivos de una consulta        | `GET /datos/{tema}/descargas`   |

### 🚧 Cambios que todavía no están en producción

Las páginas marcan con un aviso «todavía no en producción» lo que ya está en `api.dev.impactu.colav.co` pero no en `api.impactu.colav.co`: el grupo `/datos`, el tablero `agendas`, el tipo geográfico `country`, los filtros `h_index_range` y `subjects` y el orden `h` de las fuentes, el nuevo `open_access_status` de las fuentes, los campos nuevos de las patentes, la vista `summary` de un producto y los productos de una afiliación que incluyen los de sus dependencias. Cuando quyca se despliegue en producción, busca esa frase (`todavía no en producción` y, en inglés, `not yet in production`) y quita los avisos.

## 📁 Estructura del repositorio

```
Quipu/
├── docs.json                        # Configuración y navegación de Mintlify (español e inglés)
├── index.mdx                        # Página de inicio
├── api-reference/
│   ├── introduction.mdx             # URL base, formato de respuestas, sesión y errores
│   ├── search/                      # Endpoints de búsqueda global
│   ├── affiliation/                 # Endpoints de la entidad Affiliation
│   │   └── plots/                   # 30 indicadores con ?plot=
│   ├── person/                      # Endpoints de la entidad Person (autores)
│   │   └── plots/                   # 16 indicadores con ?plot=
│   ├── source/                      # Endpoints de la entidad Source (revistas)
│   │   └── plots/                   # 1 indicador con ?plot=
│   ├── work/                        # Endpoints de la entidad Work (productos)
│   ├── patent/                      # Endpoints de la entidad Patent
│   ├── project/                     # Endpoints de la entidad Project
│   ├── geo/                         # Entidades geográficas
│   ├── apc/                         # Gastos de APC (CSV)
│   ├── completer/                   # Autocompletado
│   ├── auth/                        # Inicio y cierre de sesión, estado de sesión
│   ├── users/                       # Administración de usuarios y API Key
│   ├── submit/                      # Carga de archivos (Staff, CIARP, SCIENTI, proyectos)
│   ├── observatory/                 # Tableros de observatorios (bundle y fechas de corte)
│   ├── datos/                       # Datos abiertos: visor de tablas sobre la copia relacional (ClickHouse)
│   └── system/                      # ping, info y calidad de datos
├── guides/                          # Guías transversales (filtros, búsqueda semántica, autoría)
├── en/                              # Versión en inglés: index.mdx, guides/ y api-reference/ con la misma estructura
├── snippets/                        # Fragmentos MDX reutilizables
│   ├── pagination-params.mdx        # Parámetros max y page
│   ├── meta-response.mdx            # Objeto meta de respuestas paginadas
│   ├── works-filter-params.mdx      # Filtros de productos de investigación
│   ├── works-filters-response.mdx   # Estructura de respuesta de los filtros
│   ├── works-list-response.mdx      # Campos de cada producto en los listados de una entidad
│   ├── works-export-columns.mdx     # Columnas de las exportaciones CSV y Excel
│   ├── view-param.mdx               # Parámetro view (full o summary)
│   ├── fields-param.mdx             # Parámetro fields de los listados de productos
│   ├── filters-note.mdx             # Nota sobre filtros con varios valores
│   ├── sort-alphabetical.mdx        # Parámetro sort alfabético
│   ├── entity-meta.mdx              # Objeto meta de los detalles de una entidad
│   ├── datos-environment.mdx        # Aviso de entorno de las páginas de /datos
│   └── datos-filter-params.mdx      # Filtros por columna de /datos
├── scripts/                         # Scripts de automatización
│   ├── validate_docs.py             # Valida completitud de docs.json
│   ├── generate_examples.py         # Regenera los ejemplos de respuesta desde la API
│   ├── generate_plot_pages.py       # Regenera indicadores de Affiliation
│   ├── generate_person_plot_pages.py# Regenera indicadores de Person
│   └── generate_source_plot_pages.py# Regenera indicadores de Source
└── .github/workflows/
    ├── validate-docs.yml            # CI: valida en cada push/PR a main
    ├── generate-examples.yml        # Semanal y manual: regenera los ejemplos de respuesta
    └── generate-plots.yml           # Manual: regenera indicadores desde la API
```

Cada carpeta de `api-reference/` corresponde a un blueprint del `router.py` de quyca.

## 🚀 Desarrollo local

**Requisitos:** [Node.js](https://nodejs.org/) y la CLI de Mintlify.

```bash
# Instalar la CLI
npm i -g mint

# Clonar el repositorio
git clone https://github.com/colav/Quipu.git
cd Quipu

# Previsualizar en http://localhost:3000
mint dev
```

Antes de abrir un pull request, revisa que no haya enlaces rotos:

```bash
mint broken-links
```

## ⚙️ Scripts de automatización

### Validación

Verifica que cada página de `docs.json` tenga su `.mdx`, detecta huérfanos y comprueba links internos:

```bash
python -X utf8 scripts/validate_docs.py
```

El workflow `validate-docs.yml` ejecuta este script automáticamente en cada push o PR a `main`.

### Ejemplos de respuesta y códigos HTTP

`scripts/generate_examples.py` consulta `api.impactu.colav.co` y reescribe los bloques `<ResponseExample>` de `api-reference`:

- **Códigos HTTP reales.** El título de cada bloque es el código que devolvió la API, por ejemplo `json 404` o `json 200 — Institución`. Si un endpoint cambia de código, el ejemplo cambia con él.
- **Casos declarados en el script.** `PAGES` define por página qué solicitudes se hacen: el caso exitoso y los errores (parámetro inválido, entidad inexistente, sin sesión).
- **Datos ficticios.** Las respuestas se recortan y se anonimizan con la convención de esta guía: personas, afiliaciones, identificadores externos y BibTeX.
- **Páginas con sesión.** En autenticación, usuarios y cargas solo se regeneran las respuestas que no necesitan sesión ni escriben en la base (`401`, `400`). Las demás se escriben a mano y el script las conserva.
- **Español e inglés.** Cada página se actualiza en `api-reference/` y en su versión de `en/api-reference/`, con los mismos bloques y la variante del título en inglés (`json 200 — Institution`).

```bash
# Todas las páginas
python scripts/generate_examples.py

# Solo algunas
python scripts/generate_examples.py person/get-person work/get-work

# Sin escribir: sale con 1 si algún ejemplo difiere de la API
python scripts/generate_examples.py --check
```

El workflow `generate-examples.yml` lo ejecuta cada lunes y a demanda (_Actions_ → _Generate response examples_ → _Run workflow_). Si algún ejemplo cambió, abre un PR con los archivos actualizados. Cuando cambie un código o un campo, revisa también el texto de la página.

### Regeneración de indicadores

Los indicadores (`?plot=`) se generan consultando la API desplegada en `api.impactu.colav.co`:

```bash
# Indicadores de Affiliation (30 plots)
python scripts/generate_plot_pages.py

# Indicadores de Person (16 plots)
python scripts/generate_person_plot_pages.py

# Indicadores de Source (1 plot)
python scripts/generate_source_plot_pages.py
```

También puedes disparar la regeneración desde GitHub Actions con el workflow `generate-plots.yml` (pestaña _Actions_ → _Generate plot pages_ → _Run workflow_). Se abre un PR automáticamente con los archivos actualizados.

Estos scripts solo escriben las páginas en español. Si cambian los títulos o el texto de un indicador, actualiza también su versión en `en/api-reference/.../plots/`.

## ✍️ Cómo documentar un endpoint

1. **Parte del código real.** Toma la ruta del `router.py` (con su `url_prefix`) y el modelo Pydantic de los parámetros (`QueryParams` u otro). No copies el comentario `apidoc` sin verificarlo.
2. **Verifica con la API.** Usa `curl` o el navegador contra `api.impactu.colav.co` para confirmar nombres de campos y estructura real. Si el endpoint todavía no está en producción, usa `api.dev.impactu.colav.co`.
3. **Crea la página** en la carpeta del grupo (por ejemplo, `api-reference/search/nuevo.mdx`).
4. **Agrégala a `docs.json`** dentro de su grupo.
5. **Valida** con `python -X utf8 scripts/validate_docs.py`.
6. **Previsualiza** con `mint dev` y abre un pull request.

### Plantilla de página

````mdx
---
title: "Buscar algo"
api: "GET https://api.impactu.colav.co/search/algo"
description: "Descripción corta del endpoint."
---

import PaginationParams from "/snippets/pagination-params.mdx";
import MetaResponse from "/snippets/meta-response.mdx";

## Parámetros de consulta

<ParamField query="keywords" type="string">
  Texto de búsqueda.
</ParamField>

<PaginationParams />

## Respuesta

<ResponseField name="data" type="array">
  Lista de resultados.
</ResponseField>

<MetaResponse />

<ResponseExample>
```json 200
{ "data": [], "meta": { "count": 0, "page": 1, "size": 0 } }
```

```json 400
{ "error": "mensaje de error de validación" }
```

</ResponseExample>
````

## 📐 Convenciones

- **URL base:** `https://api.impactu.colav.co`. En quyca, `API_URL_PREFIX` está vacío, así que las rutas son por ejemplo `/search/person`.
- **Paginación:** `max` (1 a 250) y `page`. Se documentan con el snippet `pagination-params`.
- **Ordenamiento:** `sort` con el formato `campo_direccion` (`asc` o `desc`). Los campos válidos dependen de la entidad y se documentan en cada página.
- **Filtros con varios valores:** se separan por coma (por ejemplo, `years=2020,2026`).
- **Fechas:** se expresan en segundos Unix; un `-1` en una fecha final indica vigente.
- **Opciones de los filtros:** cada listado enlaza a su endpoint de filtros disponibles, de donde salen los valores válidos.
- **Ejemplos de respuesta:** recortados y con datos ficticios. No uses nombres, edades, ORCID ni identificadores que correspondan a personas reales. Usa `0000000001`, `0000000002`… para `person_id` y `example-institution-id`, `COL0000000`… para afiliaciones.
- **Idioma:** español, con una versión en inglés en `en/` (`en/index.mdx`, `en/guides/`, `en/api-reference/`) y sus snippets en `snippets/en/`. Cada página nueva o modificada debe tener su versión en `en/` con la misma ruta, registrada en el idioma `en` de `docs.json`; `validate_docs.py` avisa de las que faltan. Los enlaces internos de las páginas en inglés llevan el prefijo `/en/` y los snippets se importan desde `/snippets/en/`. Los mensajes de la API (`error`, `msg`) se dejan tal como los devuelve, en español.

## 🌐 Publicación

La documentación se despliega con Mintlify:

1. Mintlify está conectado a este repositorio mediante su GitHub App.
2. Cada push a la rama principal redespliega el sitio automáticamente.
3. Los cambios se proponen mediante pull request y se revisan antes de publicarse.

Sitio publicado: https://help.impactu.colav.co/index

## 🤝 Contribuir

### Traducción al inglés con Claude Code

Los cambios de contenido se hacen **siempre en la versión en español**. La versión en inglés (`en/`, `snippets/en/`) solo recibe la traducción de esos cambios: no se edita por su cuenta, salvo para corregir la traducción misma (un término, una errata), y solo cuando la página no tiene cambios del español pendientes de traducir. Así `status.py` puede saber qué falta traducir: un commit que solo toque el inglés haría que la página se diera por sincronizada aunque tuviera cambios del español sin traducir.

El repositorio incluye la skill de Claude Code [`quipu-translation`](.claude/skills/quipu-translation/SKILL.md), que mantiene `en/` al día con las páginas en español. Desde una copia del repositorio, pídele a Claude Code, por ejemplo, «actualiza la traducción al inglés». La skill busca las páginas en español nuevas, modificadas o borradas desde el último commit de su versión en inglés, las traduce, actualiza la navegación `en` de `docs.json`, revisa el resultado y abre un pull request (desde un fork si no tienes permiso de escritura). Necesita `git` y Python 3.8 o posterior; `gh` y Node.js son opcionales. Sus scripts también se pueden usar sin Claude Code: `python3 .claude/skills/quipu-translation/scripts/status.py --diff` lista lo que falta traducir.

```bash
git checkout -b docs/nombre-del-cambio
# ...edita las páginas y previsualiza con mint dev...
git add .
git commit -m "docs: descripción del cambio"
git push -u origin docs/nombre-del-cambio
```

Abre un pull request hacia la rama principal.

## 🔗 Enlaces

- [Documentación publicada](https://help.impactu.colav.co/)
- [quyca, el backend de ImpactU](https://github.com/colav/quyca)
- [Colav](http://colav.udea.edu.co/)
- [Documentación de Mintlify](https://mintlify.com/docs)

## 📄 Licencia

BSD-3-Clause License
