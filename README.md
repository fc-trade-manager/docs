# FC Trade Manager — Documentation

**English** | [Português (BR)](README.pt-BR.md)

Project documentation for **FC Trade Manager**, a portfolio app that tracks EA SPORTS FC Ultimate Team cards as a trading portfolio: market catalog with price history, watchlist with buy and sell targets, trades with profit calculated after the market fee, dashboard and price alerts.

> **Unofficial fan project.** It is not affiliated with, endorsed by or connected to Electronic Arts. The cards and all prices are fictional demo data.

---

## What is here

| Document | Content | Files |
| --- | --- | --- |
| Requirements (v2, Portuguese) | Functional and non-functional requirements, business rules, user stories, data model, stack, endpoints and project status | [PDF](docs/requirements/documentacao-de-requisitos-v2.pdf) · [DOCX](docs/requirements/documentacao-de-requisitos-v2.docx) |
| Test Plan (v1, Portuguese) | Complete test plan | [PDF](docs/test-plan/plano-de-testes-v1.pdf) · [DOCX](docs/test-plan/plano-de-testes-v1.docx) |

Next: the architecture diagrams.

## Structure

```
docs/
└── requirements/    Requirements document (.docx and .pdf)
└── test-plan/       Test plan document (.docx and .pdf)
```

## Repositories

| Repository | Description |
| --- | --- |
| [backend](https://github.com/fc-trade-manager/backend) | ASP.NET Core API with PostgreSQL |
| [frontend](https://github.com/fc-trade-manager/frontend) | React interface |
| [price-seed-script](https://github.com/fc-trade-manager/price-seed-script) | Simulated price generator (Python) |
| [e2e-testing](https://github.com/fc-trade-manager/e2e-testing) | E2E testing suite (Playwright) |
| [api-testing](https://github.com/fc-trade-manager/api-testing) | API testing suite (Postman) |
| [performance-testing](https://github.com/fc-trade-manager/performance-testing) | Performance testing suite (k6) |

The full list is on the [organization page](https://github.com/fc-trade-manager).

## Credits

Author: [Mysterion147](https://github.com/Mysterion147) · License: [MIT](LICENSE)
