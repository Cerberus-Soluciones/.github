<p align="center">
  <img src="./assets/cerberus-banner.svg" alt="Cerberus Soluciones — Observar. Contener. Orquestar." width="100%">
</p>

`CERBERUS SOLUCIONES SpA · SANTIAGO, CHILE`

# Ingeniería de decisión para operaciones críticas.

Física, matemática e ingeniería aplicadas.<br>
**Observar. Contener. Orquestar.**

<p>
  <a href="https://compliance.cerberus.cl/explorer"><img src="https://img.shields.io/badge/explorer-compliance.cerberus.cl-FF6B35?style=flat-square&labelColor=0B0D14" alt="Explorer"></a>
  <a href="https://cerberus.cl"><img src="https://img.shields.io/badge/sitio-cerberus.cl-00D9FF?style=flat-square&labelColor=0B0D14" alt="Sitio"></a>
  <a href="https://www.linkedin.com/company/cerberus-spa-spa-cl/"><img src="https://img.shields.io/badge/LinkedIn-Cerberus%20SpA-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0B0D14" alt="LinkedIn"></a>
  <a href="https://pypi.org/project/cerberus-compliance/"><img src="https://img.shields.io/pypi/v/cerberus-compliance?style=flat-square&label=PyPI&labelColor=0B0D14&color=00D9FF" alt="PyPI"></a>
  <a href="https://github.com/Cerberus-Soluciones/cerberus-sdk-python"><img src="https://img.shields.io/badge/SDK-MIT-00D9FF?style=flat-square&labelColor=0B0D14" alt="SDK · MIT"></a>
</p>

---

**01 · TESIS**

## Conectamos datos dispersos. Los volvemos decisiones defendibles.

> Las decisiones que más importan se toman con los peores datos: fragmentados, atrasados, dispersos en sistemas que no se hablan.<br>
> Alguien revisa a mano lo que un sistema debería vigilar solo — y encuentra el problema en el post-mortem, cuando ya es un hallazgo regulatorio.<br>
> Cerberus existe para cerrar esa brecha.

Somos un equipo multidisciplinario de físicos, matemáticos e ingenieros. Conectamos datos regulatorios, financieros y corporativos, y los volvemos decisiones **defendibles y trazables, con la fuente citada**.

Nuestra plataforma insignia, **Cerberus Compliance**, ya lo hace sobre el corpus de la CMF chilena: pregunta en lenguaje natural, responde con cita verificable o se abstiene.

---

**02 · TRIADA**

## Observar. Contener. Orquestar.

| # | Eje | Qué hace | Señales |
|:---|:---|:---|:---|
| **01** | **Observar** | Un solo estado, no cien planillas. Ingesta continua desde múltiples fuentes, normalizada y enlazada; procedencia por fila. | `estado único` · `procedencia por fila` · `normalizado y enlazado` |
| **02** | **Contener** | Cita la fuente o se abstiene *(cite-or-refuse)*. Cero fabricación; el registro que tu auditor va a pedir. | `cite-or-refuse` · `trazabilidad` · `grounding` |
| **03** | **Orquestar** | Un supervisor enruta a especialistas que coordinan las herramientas del corpus; una decisión, con flujo auditable. | `supervisor + especialistas` · `flujo auditable` · `RAG híbrido` |

---

**03 · PRODUCTO INSIGNIA · EN PRODUCCIÓN**

## Cerberus Compliance opera hoy sobre el corpus de la CMF.

Inteligencia regulatoria de la CMF chilena. Un warehouse hub-and-spoke cosecha, normaliza y enlaza datos regulatorios, financieros y corporativos; encima corre **Telar**, un copiloto multi-agente que responde con cita verificable o se abstiene. Accesible por cinco superficies.

Telar coordina **6 agentes** y **36 herramientas** sobre el corpus, con recuperación híbrida (denso + léxico) y reranking en GPU, contexto de **1M tokens** y verificación *cite-or-refuse*: cada afirmación lleva su fuente; sin base, rehúsa.

### Cinco superficies sobre el warehouse

**API `/v1`** — 116 operaciones (KYB, screening de sanciones, entidades, financieros, normativa, grafo de propiedad, monitoreo). Auth por API-key, 41 scopes, cuotas por tier. Errores RFC-7807, cursor opaco.

| Superficie | Tipo | Qué es | Acceso |
|:---|:---|:---|:---|
| **Telar** | Copiloto multi-agente | Pregunta en lenguaje natural; el supervisor enruta a los especialistas y responde con la fuente citada — o se abstiene. Tablas, series y grafos como salida, no un score opaco. | [Explorer ↗](https://compliance.cerberus.cl/explorer) |
| **Explorer** | UI web · playground | La interfaz sobre la plataforma: streaming paso a paso con las citas a la vista. Consulta pública sin login, o cuenta con Google SSO. | [compliance.cerberus.cl/explorer ↗](https://compliance.cerberus.cl/explorer) |
| **API** | REST `/v1` | REST sobre el warehouse: auth por API-key, errores RFC-7807, cursor opaco. | [/docs ↗](https://compliance.cerberus.cl/docs) |
| **SDK** | `cerberus-compliance` · Python tipado | Cliente síncrono y asíncrono, excepciones RFC-7807. Repo público. | [cerberus-sdk-python ↗](https://github.com/Cerberus-Soluciones/cerberus-sdk-python) |
| **MCP** | Model Context Protocol | Servidor que expone la superficie de lectura como herramientas: conecta tus asistentes y agentes de IA directo al corpus, con contexto y permisos. | [/docs ↗](https://compliance.cerberus.cl/docs) |

### Data-spine verificable

<sub>Números acotados a su fuente. Sin métricas inventadas.</sub>

| Volumen | Alcance (fuente) |
|:---|:---|
| **108** | tablas · warehouse hub-and-spoke |
| **22.7k** | hechos esenciales indexados |
| **3.3M** | registros SII *(RUT-joinable)* |
| **2.25M** | cuentas IFRS / XBRL |
| **32k** | sanciones OFAC · UN · UK · EU |
| **18.6k** | aristas · grafo de propiedad |
| **~45 / 73** | fuentes ingestadas / jobs de ingesta |
| **71.7k** | vectores · búsqueda híbrida |

<details>
<summary><b>Los seis agentes de Telar</b></summary>

<br>

| Agente | Rol |
|:---|:---|
| **KYB** | Debida diligencia: identidad, riesgo y vínculos de empresas y personas; screening de sanciones y PEP. |
| **Financiero** | Estados IFRS, clasificaciones de riesgo, indicadores macro y bolsa; estudios de evento. |
| **Legal** | Normativa CMF, leyes y códigos (BCN), dictámenes, OPAs y consultas — con la cita al documento. |
| **DPO** | Ley 21.719 y 19.628: ARSCO, registro de actividades de tratamiento y notificación de brechas (72 h). |
| **Monitor** | Insiders (Art. 12), ESG (NCG-461), Diario Oficial e impacto regulatorio sobre tus obligaciones. |
| **General** | Fallback: responde solo de lo recuperado del corpus, o rehúsa. |

</details>

### Open source

El SDK (`cerberus-compliance`) es público, tipado y MIT.

```bash
pip install cerberus-compliance
```

[![PyPI](https://img.shields.io/pypi/v/cerberus-compliance?style=flat-square&label=PyPI&labelColor=0B0D14&color=00D9FF)](https://pypi.org/project/cerberus-compliance/)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-00D9FF?style=flat-square&labelColor=0B0D14)](https://github.com/Cerberus-Soluciones/cerberus-sdk-python)
&nbsp;·&nbsp; Repositorio → [`Cerberus-Soluciones/cerberus-sdk-python`](https://github.com/Cerberus-Soluciones/cerberus-sdk-python)

<sub>Fundado en el corpus regulatorio público (CMF, Banco Central, Diario Oficial, SII, listas OFAC/UN/UK/EU). Cerberus no está avalado por, ni tiene relación oficial con, la CMF ni el Banco Central: es la ingeniería para operar sobre esa información y cumplir la regulación.</sub>

---

**04 · AMPLITUD**

## Una empresa de ingeniería, no un solo producto.

El producto insignia es el caso demostrado; el equipo construye a lo ancho. El mismo sustrato de tiempo real, ML y grafos se aplica al resto.

| Capacidad | Estado | Qué |
|:---|:---:|:---|
| **RegTech & compliance** | ● real | Inteligencia regulatoria CMF operacionalizada: KYB, screening AML (OFAC/UN/UK/EU), PEP, grafo societario, Ley 21.719 (DPO), NCG-461 (ESG), Art. 12/20 — con cita verificable. |
| **IA agéntica & RAG** | ● real | Sistemas multi-agente grounded: routers/supervisores, herramientas coordinadas, recuperación híbrida con reranking y verificación *cite-or-refuse*. LLMOps de extremo a extremo. |
| **Datos & tiempo real** | ● real | Warehouses hub-and-spoke, ingesta y scraping resiliente a escala, colas por origen, procedencia por fila y sustratos de estado compartido de baja latencia. |
| **ML & forecasting** | ● real | Forecasting de series macro (Banco Central) con modelos de fundación (TimesFM), ensambles con auto-calibración e inferencia cuantitativa en GPU en tiempo real. |
| **Grafos & analítica** | ● real | Grafos de propiedad y directorios cruzados, expansión de grupos empresariales, centralidad y caminos — analítica sobre entidades y personas. |
| **Infraestructura & DevOps** | ● real | Microservicios en Docker, observabilidad (Prometheus/Grafana), colas y workers, migraciones versionadas, CI/CD y despliegue reproducible tras Cloudflare. |
| **Monitoreo & observabilidad** | ● real | El mismo sustrato de tiempo real y de ML aplicado a mantenimiento predictivo y detección de anomalías sobre telemetría y señales críticas. |
| **Open Finance & frontera** | ○ roadmap | Open Finance sobre la base regulatoria chilena, y capacidad de nicho en computación cuántica para problemas específicos. Dirección, no capacidad desplegada. |

<sub>● en producción / uso real&nbsp; ·&nbsp; ○ roadmap (dirección, no capacidad desplegada).</sub>

Python + Rust + TypeScript sobre PostgreSQL, Qdrant y GPU.

<details>
<summary><b>Ver stack por capa</b></summary>

<br>

| Capa | Tecnologías |
|:---|:---|
| **API & core** | `Python 3.12` · `FastAPI` · `Pydantic v2` · `SQLAlchemy 2 (async)` · `Rust` · `uvicorn` · `nginx` |
| **IA agéntica & RAG** | `router/supervisor` · `RAG híbrido (denso+léxico)` · `bge-m3` · `reranker GPU (TEI)` · `fastembed BM25/IDF` · `MCP` · `Anthropic SDK` · `LLMOps` |
| **Datos & estado** | `PostgreSQL 15` · `pgvector` · `pgcrypto` · `Qdrant` · `Redis 7` · `MinIO` · `Alembic` · `Polars` |
| **ML & tiempo real** | `TimesFM` · `PyTorch` · `ONNX` · `burn-cuda` · `LSTM · Kalman · Ornstein–Uhlenbeck` · `SpacetimeDB` · `TimescaleDB` |
| **Ingesta & procedencia** | `httpx` · `Playwright` · `BeautifulSoup4` · `PyMuPDF` · `docling/OCR` · `Celery` · `bcchapi` · `WARC provenance` |
| **Infra & seguridad** | `Docker Compose` · `Prometheus` · `Grafana` · `Flower` · `Cloudflare Tunnel` · `GitHub Actions CI` · `Argon2id` · `JWT/Google SSO` |
| **Frontend** | `Astro` · `React 19` · `Tailwind 4` · `Lightweight Charts` · `TypeScript` |
| **Dominio** | `Corpus CMF` · `OFAC/UN/UK/EU` · `GLEIF/LEI` · `Diario Oficial` · `SII` · `Banco Central` · `Ley 21.719` · `NCG-461 ESG` · `Art. 12/20` |

</details>

---

**05 · EQUIPO**

## Físicos, matemáticos e ingenieros.

| Fundador | Rol | Disciplinas |
|:---|:---|:---|
| **Guillermo Ábel Jara** | CEO | Físico · Data Science |
| **José Ignacio Concha Araya** | CTO | Físico · Dev · AI Engineer · Tech Lead |
| **Bastián Núñez Boettiger** | COO | PhD · Modelamiento Matemático |

Detrás, un equipo multidisciplinario de físicos, matemáticos e ingenieros: data science, MLOps, LLMOps, analítica, desarrollo y DevOps.

---

**06 · DEMOSTRADOR TÉCNICO**

## `cerberus_hft` — inferencia cuantitativa en tiempo real.

84 instrumentos, ensamble de cuatro modelos (**LSTM** 2-capas h=512, **Kalman**, **Ornstein–Uhlenbeck** y **heurístico**) con auto-calibración cada **30 s** sobre GPU. `Rust + SpacetimeDB + burn-cuda`. Demuestra que construimos sistemas de baja latencia, GPU e ingesta viva de nivel producción.

| 84 | 4 | 30 s |
|:---:|:---:|:---:|
| instrumentos en vivo | modelos en ensamble | ciclo de auto-calibración |

> **`cerberus_hft` es un banco de pruebas de ingeniería.** NO es un fondo. NO gestiona dinero de terceros. NO genera señales de trading. NO predice el mercado. Es una prueba de ingeniería de baja latencia, GPU y tiempo real — nada más.

---

**07 · CONTACTO**

## Escríbenos.

| Canal | Detalle |
|:---|:---|
| **Empresa** | Cerberus Soluciones SpA — Santiago, Chile |
| **Sitio** | [cerberus.cl](https://cerberus.cl) |
| **Correo** | [contacto@cerberus.cl](mailto:contacto@cerberus.cl) |
| **LinkedIn** | [Cerberus SpA](https://www.linkedin.com/company/cerberus-spa-spa-cl/) |
| **Explorer** | [compliance.cerberus.cl/explorer](https://compliance.cerberus.cl/explorer) |
| **API docs** | [compliance.cerberus.cl/docs](https://compliance.cerberus.cl/docs) |

<details>
<summary><b>Lo que no vamos a decirte.</b></summary>

<br>

- No te diremos que tenemos clientes que no tenemos.
- No inventaremos certificaciones ni SLAs.
- No llamaremos «IA» a una caja negra: nuestro copiloto cita la fuente o se abstiene.
- No prometeremos que un modelo predice el mercado.
- Preferimos un claim menos, y que todos sean ciertos.

</details>

---

<sub>
<b>Cerberus Soluciones SpA</b> · Santiago, Chile · contacto@cerberus.cl — Cerberus <b>no está avalado por, ni tiene relación oficial con, la Comisión para el Mercado Financiero (CMF) ni el Banco Central de Chile</b>. El corpus se funda en información pública (CMF, Banco Central, Diario Oficial, SII, listas internacionales OFAC/UN/UK/EU); Cerberus es la ingeniería para operar sobre esa información y cumplir la regulación, no un aval regulatorio. Todas las cifras son verificables y están acotadas a su fuente. El demostrador <code>cerberus_hft</code> es un banco de pruebas de ingeniería: no es un fondo, no gestiona dinero de terceros, no genera señales de trading ni predice el mercado. © 2026 Cerberus Soluciones SpA.
</sub>