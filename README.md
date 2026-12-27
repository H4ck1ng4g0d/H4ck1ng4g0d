# Hi, I'm H4ck1ng4g0d 👋

**Application Security | API Security | E-commerce Business Logic**

I research API security with a focus on **Broken Object-Level Authorization (BOLA/IDOR)**, **business logic flaws**, and **race conditions (TOCTOU)**. My goal is to connect offensive security research with secure backend engineering: define the security boundary, test a falsifiable hypothesis, verify the final state independently, and explain how to fix the underlying design flaw.

🌍 **Languages:** [English](README.md) · [Español](README-ES.md)

## 🔬 Featured projects

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [Race Condition Lab](https://github.com/H4ck1ng4g0d/ecommerce-race-condition-lab) | Reproducible TOCTOU flaw, an independent database oracle, and atomic SQL remediation; 4 automated tests. | Python, FastAPI, SQLite |
| [BOLA / IDOR Lab](https://github.com/H4ck1ng4g0d/bola-idor-lab) | Cross-account read/write/delete scenarios, ownership enforcement, and regression testing; 7 automated tests. | Python, FastAPI, SQLite |
| [E-commerce Business Logic Lab](https://github.com/H4ck1ng4g0d/ecommerce-business-logic-lab) | Product–price binding, coupon stacking, and checkout-state validation; 9 automated tests. | Python, FastAPI, SQLite |
| [Hunter's Loop 11.0](https://github.com/H4ck1ng4g0d/hunters-loop-appsec-methodology) | My documented boundary-first research workflow, cycle templates, and synthetic examples. | Research methodology, Markdown |

**All three labs are educational and intentionally vulnerable.** They include secure counterparts, automated tests, and bilingual technical documentation. They are not exploits against real production systems.

## 🧭 How I approach security research

My research framework is **Hunter's Loop 11.0 — Boundary First**:

1. Identify the actor, resource, action, and **security boundary**: identity, ownership, permissions, state, value, or time.
2. Define a **falsifiable hypothesis** and capture a legitimate baseline.
3. Run a minimal, authorized test that isolates the factor under examination.
4. Check an **independent oracle**: the final persisted resource or business state.
5. Classify the result as `CONFIRMED`, `PASSED`, `INCONCLUSIVE`, or `EVIDENCE_EXHAUSTED`; report or pivot accordingly.

> **HTTP 200 ≠ verified impact. The independent oracle decides.**

Research priority: **Money → Accounts → Data** (impact prioritization, not a severity score).

## 🛠️ Tools and interests

- **Security research:** API testing, BOLA/IDOR, authorization design, e-commerce workflows, TOCTOU, business invariants.
- **Tooling:** Burp Suite, Caido, Linux, Git and GitHub Actions.
- **Development:** Python, FastAPI, SQLite, HTTP/JSON, automated regression tests.
- **Reporting:** Evidence-driven technical writeups and remediation guidance in English and Spanish.

## 🎯 Current focus

Building practical AppSec skills through reproducible labs, authorized bug bounty research, and secure implementation reviews, with the goal of moving into an **Application Security / Product Security role in 2027**.

Real-world research findings are kept private unless disclosure is explicitly authorized by the affected program.

---

*Thanks for visiting. Explore the repositories above for source code, experiments, writeups, and tests.*
