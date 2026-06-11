# 📋 Tuleap QA Workflow

Entorno de gestión de proyectos con Tuleap Community Edition desplegado en Docker, con tracker de issues, Cardwall Kanban y tests E2E automatizados con Cypress contra la instancia local.

![Tuleap](https://img.shields.io/badge/Tuleap-F26322?style=flat&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-17202C?style=flat&logo=cypress&logoColor=white)

---

## ¿Qué es?

Infraestructura completa de gestión QA usando Tuleap — herramienta open source de ALM (Application Lifecycle Management). Permite gestionar proyectos, trackers de issues, boards Kanban y repositorios Git en un solo entorno, reproducible localmente con Docker Compose.

---

## Stack

| Componente | Tecnología |
|---|---|
| Gestión de proyectos | Tuleap Community Edition 17.x |
| Base de datos | MySQL 8 |
| Contenedores | Docker + Docker Compose |
| Tests automatizados | Cypress E2E |

---

## Levantar el entorno

**Requisitos:** Docker Desktop

```bash
git clone https://github.com/Angh31/tuleap-docker.git
cd tuleap-docker
docker compose up -d
```

Acceder en: `http://localhost`

---

## Proyecto — Parcial 1

Sistema de telecapacitación con migración de datos desde Excel a base de datos relacional.

### Board — Cardwall

![Cardwall Tuleap](docs/screenshots/cardwall.png)

Vista Kanban con columnas: **NEW → IN PROGRESS → UNDER REVIEW → DONE**

### Issues del proyecto

| # | Issue | Tipo | Prioridad |
|---|---|---|---|
| 1 | Planificación del proyecto | Task | Major impact |
| 2 | Diseño de arquitectura del sistema | Task | Major impact |
| 3 | Migración de datos de Excel a base de datos relacional | Task | Major impact |
| 4 | Desarrollo del sistema web de telecapacitación | Task | Major impact |
| 5 | Desarrollo del módulo de generación de certificados | Task | Major impact |
| 6 | Integración con Microsoft Word para combinación de correspondencia | Task | Major impact |
| 7 | Pruebas del sistema | Task | Major impact |
| 8 | Despliegue del sistema en la nube | Task | Major impact |

### Detalle de Issue

![Issue #1](docs/screenshots/issue-detail.png)

Cada issue incluye descripción técnica, tipo, estado, asignado y trazabilidad completa.

---

## Template — Bug Report

```
Título: [BUG] Descripción corta del problema

Entorno:
- OS: Windows 11
- Navegador: Chrome 149
- Versión del sistema: 1.0.0

Pasos para reproducir:
1. Ir a...
2. Hacer click en...
3. Observar que...

Resultado esperado:
El sistema debería...

Resultado actual:
El sistema muestra...

Prioridad: Critical / Major / Minor
Evidencia: [screenshot / video]
```

---

## Template — Test Case

```
ID: TC-001
Módulo: Autenticación
Título: Login con credenciales válidas

Precondiciones:
- Usuario registrado en el sistema
- Sistema disponible en http://localhost

Pasos:
1. Navegar a http://localhost
2. Ingresar usuario: admin
3. Ingresar contraseña: ****
4. Click en "Ingresar"

Resultado esperado:
- Redirección al dashboard
- Nombre de usuario visible en la barra superior

Resultado actual: [completar al ejecutar]
Estado: Pass / Fail
```

---

## Tests E2E automatizados

Los tests de Cypress que automatizan el login en Tuleap están en el repo:
**[tuleap-cypress-tests](https://github.com/Angh31/tuleap-cypress-tests)**

```javascript
// Login automatizado en Tuleap
cy.visit('http://localhost')
cy.get('[name="form_loginname"]').type(Cypress.env('TULEAP_USER'))
cy.get('[name="form_pw"]').type(Cypress.env('TULEAP_PASS'))
cy.get('[type="submit"]').click()
cy.contains('My Dashboard').should('be.visible')
```

---

## Estructura

```
tuleap-docker/
├── docker-compose.yml     # Tuleap + MySQL
├── .gitignore             # Excluye db-data/, tuleap-data/, .env
├── .env.example           # Variables de entorno de referencia
└── docs/
    └── screenshots/       # Evidencia visual del proyecto
```

---

> La gestión de issues en Tuleap se conecta con la automatización en
> **[cypress-e2e-suite](https://github.com/Angh31/cypress-e2e-suite)** —
> el issue #7 "Pruebas del sistema" corresponde a los tests E2E del portafolio.
