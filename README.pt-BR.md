# FC Trade Manager — Documentação

[English](README.md) | **Português (BR)**

Documentação do projeto **FC Trade Manager**, um app de portfólio que acompanha cartas do EA SPORTS FC Ultimate Team como uma carteira de trades: catálogo de mercado com histórico de preços, watchlist com metas de compra e venda, trades com o lucro calculado após a taxa do mercado, dashboard e alertas de preço.

> **Projeto de fã, não oficial.** Não tem afiliação, endosso ou ligação com a Electronic Arts. As cartas e todos os preços são dados fictícios de demonstração.

---

## O que há aqui

| Documento | Conteúdo | Arquivos |
| --- | --- | --- |
| Requisitos (v2) | Requisitos funcionais e não funcionais, regras de negócio, histórias de usuário, modelo de dados, stack, endpoints e status do projeto | [PDF](docs/requirements/documentacao-de-requisitos-v2.pdf) · [DOCX](docs/requirements/documentacao-de-requisitos-v2.docx) |
| Plano de teste (v1) | Plano de teste completo | [PDF](docs/test-plan/plano-de-testes-v1.pdf) · [DOCX](docs/test-plan/plano-de-testes-v1.docx) |

Próximos: os diagramas de arquitetura.

## Estrutura

```
docs/
└── requirements/    Documento de requisitos (.docx e .pdf)
└── test-plan/       Plano de teste (.docx and .pdf)
```

## Repositórios

| Repositório | Descrição |
| --- | --- |
| [backend](https://github.com/fc-trade-manager/backend) | API ASP.NET Core com PostgreSQL |
| [frontend](https://github.com/fc-trade-manager/frontend) | Interface em React |
| [price-seed-script](https://github.com/fc-trade-manager/price-seed-script) | Gerador de preços simulados (Python) |
| [e2e-testing](https://github.com/fc-trade-manager/e2e-testing) | Suíte de testes E2E (Playwright) |
| [api-testing](https://github.com/fc-trade-manager/api-testing) | Suíte de testes de API (Postman) |
| [performance-testing](https://github.com/fc-trade-manager/performance-testing) | Suíte de testes de performance (k6) |

A lista completa está na [página da organização](https://github.com/fc-trade-manager).

## Créditos

Autor: [Mysterion147](https://github.com/Mysterion147) · Licença: [MIT](LICENSE)
