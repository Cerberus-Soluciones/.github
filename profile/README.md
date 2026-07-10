<p align="center">
  <img src="./assets/cerberus-wordmark.svg" alt="Cerberus" width="440">
</p>

<h3 align="center">Ingeniería de decisión para operaciones críticas.</h3>
<p align="center"><em>Observar · Contener · Orquestar</em></p>

<p align="center">
  <a href="https://cerberus.cl">cerberus.cl</a> ·
  <a href="https://compliance.cerberus.cl/explorer">Explorer</a> ·
  <a href="https://compliance.cerberus.cl/docs">API Docs</a> ·
  <a href="https://www.linkedin.com/company/cerberus-spa-spa-cl/">LinkedIn</a>
</p>

---

Conectamos datos dispersos —**regulatorios, financieros y corporativos**— y los volvemos **decisiones defendibles, con la fuente citada**. Física, matemática e ingeniería aplicadas a la decisión.

## Producto insignia — Cerberus Compliance

**Inteligencia regulatoria de la CMF chilena, con la fuente citada.** Un *warehouse* de **108 tablas** que cosecha, normaliza y enlaza datos regulatorios, financieros y corporativos, con **Telar** —un copiloto multi-agente— encima: pregunta en lenguaje natural y responde con **cita verificable o se abstiene**.

| | |
|---|---|
| **108** | tablas · warehouse regulatorio |
| **6 + 36** | agentes · herramientas (Telar) |
| **116** | operaciones · API `/v1` |
| **cite-or-refuse** | cero fabricación |

### Cómo razona

| | | |
|---|---|---|
| **01 · Observar** | *Un solo estado, no cien planillas.* | Ingesta continua desde ~45 fuentes fragmentadas, normalizada y enlazada en un warehouse vivo. Cada fila con su procedencia. |
| **02 · Contener** | *Cita la fuente o se abstiene.* | Cada respuesta se acepta solo si está fundada en el corpus y al menos una cita mapea a un documento real. Sin base suficiente, se rehúsa. |
| **03 · Orquestar** | *Seis agentes, una decisión.* | Un supervisor enruta a agentes especializados (KYB, financiero, legal, protección de datos, monitoreo) que coordinan 36 herramientas sobre el warehouse. Un flujo auditable. |

### Cinco superficies de acceso

| Superficie | Qué es | Acceso |
|---|---|---|
| **Telar** | Copiloto multi-agente *grounded* | [Explorer](https://compliance.cerberus.cl/explorer) |
| **Explorer** | UI web · playground (SSO + consulta pública) | [Explorer](https://compliance.cerberus.cl/explorer) |
| **API** | REST `/v1` · 116 operaciones · errores RFC-7807 | [Docs](https://compliance.cerberus.cl/docs) |
| **SDK** | `cerberus-compliance` · cliente Python tipado | [Repo](https://github.com/Cerberus-Soluciones/cerberus-sdk-python) · `pip install cerberus-compliance` |
| **MCP** | Superficie de lectura como herramientas para agentes de IA | [Docs](https://compliance.cerberus.cl/docs) |

## Open source

Nuestra ingeniería es auditable: el SDK es público. Léelo antes de creernos.

- **[cerberus-sdk-python](https://github.com/Cerberus-Soluciones/cerberus-sdk-python)** — cliente Python tipado (síncrono + asíncrono, modelos Pydantic v2, jerarquía de errores RFC-7807, `py.typed`). Instalación: [`pip install cerberus-compliance`](https://pypi.org/project/cerberus-compliance/)

## Contacto

**Cerberus Soluciones SpA** · Santiago, Chile · [contacto@cerberus.cl](mailto:contacto@cerberus.cl)

---

<sub>Fundado en el corpus regulatorio público (CMF, Banco Central, Diario Oficial, SII, listas internacionales). Cerberus no está avalado por, ni tiene relación oficial con, la CMF ni el Banco Central: es la ingeniería para operar sobre esa información y cumplir la regulación.</sub>
