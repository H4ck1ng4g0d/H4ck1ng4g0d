# ¡Hola! Soy H4ck1ng4g0d 👋

**Application Security | Seguridad de APIs | Lógica de negocio en e-commerce**

Investigo la seguridad de APIs, especialmente **Broken Object-Level Authorization (BOLA/IDOR)**, **fallos de lógica de negocio** y **condiciones de carrera (TOCTOU)**. Mi objetivo es conectar la investigación ofensiva con la ingeniería de backend seguro: identificar la frontera de seguridad, plantear una hipótesis falsable, comprobar el estado final mediante un Oracle independiente y explicar cómo corregir el problema de diseño.

🌍 **Idiomas:** [English](README.md) · [Español](README-ES.md)

## 🔬 Proyectos destacados

| Proyecto | Qué demuestra | Tecnologías |
| --- | --- | --- |
| [Race Condition Lab](https://github.com/H4ck1ng4g0d/ecommerce-race-condition-lab) | TOCTOU reproducible, Oracle independiente de base de datos y corrección con SQL atómico; 4 tests automatizados. | Python, FastAPI, SQLite |
| [BOLA / IDOR Lab](https://github.com/H4ck1ng4g0d/bola-idor-lab) | Lecturas, modificaciones y eliminaciones entre cuentas, comprobaciones de ownership y tests de regresión; 7 tests. | Python, FastAPI, SQLite |
| [E-commerce Business Logic Lab](https://github.com/H4ck1ng4g0d/ecommerce-business-logic-lab) | Asociación producto-precio, acumulación de cupones y validación de estados de checkout; 9 tests. | Python, FastAPI, SQLite |
| [Hunter's Loop 11.0](https://github.com/H4ck1ng4g0d/hunters-loop-appsec-methodology) | Metodología Boundary First, plantillas de ciclos y ejemplos ficticios. | Metodología, Markdown |

**Los tres laboratorios son educativos y contienen vulnerabilidades intencionadas.** Incluyen versiones protegidas, pruebas automatizadas y documentación técnica en español e inglés. No reproducen exploits contra sistemas reales en producción.

## 🧭 Cómo investigo

Mi metodología es **Hunter's Loop 11.0 — Boundary First**:

1. Identifico actor, recurso, operación y **frontera de seguridad**: identidad, ownership, permisos, estado, valor o tiempo.
2. Formulo una **hipótesis falsable** y documento el baseline legítimo.
3. Ejecuto una prueba mínima autorizada, aislando el factor que se investiga.
4. Verifico un **Oracle independiente**: el estado final persistido del recurso o del negocio.
5. Clasifico el resultado como `CONFIRMED`, `PASSED`, `INCONCLUSIVE` o `EVIDENCE_EXHAUSTED`, y decido si reportar o pivotar.

> **HTTP 200 ≠ impacto demostrado. El Oracle independiente decide.**

Prioridad de investigación: **Money → Accounts → Data** (priorización por impacto, no puntuación de severidad).

## 🛠️ Herramientas e intereses

- **Investigación:** seguridad de APIs, BOLA/IDOR, diseño de autorización, flujos de e-commerce, TOCTOU e invariantes de negocio.
- **Herramientas:** Burp Suite, Caido, Linux, Git y GitHub Actions.
- **Desarrollo:** Python, FastAPI, SQLite, HTTP/JSON y pruebas automatizadas de regresión.
- **Reporting:** writeups técnicos basados en evidencias y propuestas de remediación en español e inglés.

## 🎯 Objetivo profesional

Desarrollar competencias prácticas en AppSec mediante laboratorios reproducibles, investigación Bug Bounty autorizada y revisión de implementaciones seguras, con el objetivo de trabajar en **Application Security / Product Security durante 2027**.

Los hallazgos de investigaciones reales permanecen privados salvo autorización expresa de divulgación por parte del programa afectado.

---

*Gracias por visitar mi perfil. En los repositorios encontrarás código, experimentos, documentación y pruebas.*
