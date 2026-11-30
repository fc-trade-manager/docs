# FC Trade Manager — Documentação

[English](README.md) | **Português (BR)**

Documentação do projeto **FC Trade Manager**, um app de portfólio que acompanha cartas do EA SPORTS FC Ultimate Team como uma carteira de trades: catálogo de mercado com histórico de preços, watchlist com metas de compra e venda, trades com o lucro calculado após a taxa do mercado, dashboard e alertas de preço.

> **Projeto de fã, não oficial.** Não tem afiliação, endosso ou ligação com a Electronic Arts. As cartas e todos os preços são dados fictícios de demonstração.

---

## O que há aqui

| Documento | Conteúdo | Arquivos |
| --- | --- | --- |
| Requisitos (v2) | Requisitos funcionais e não funcionais, regras de negócio, histórias de usuário, modelo de dados, stack, endpoints e status do projeto | [PDF](docs/requirements/documentacao-de-requisitos-v2.pdf) · [DOCX](docs/requirements/documentacao-de-requisitos-v2.docx) |

Próximos: o plano de testes e os diagramas de arquitetura.

Os IDs dos requisitos são estáveis, porque código e testes se referem a eles: **RF** (funcional), **RNF** (não funcional), **RN** (regra de negócio) e **HU** (história de usuário).

## Estrutura

```
docs/
└── requirements/    Documento de requisitos (.docx e .pdf)
```

## Repositórios

| Repositório | Descrição |
| --- | --- |
| [backend](https://github.com/fc-trade-manager/backend) | API ASP.NET Core com PostgreSQL |
| [frontend](https://github.com/fc-trade-manager/frontend) | Interface em React |
| [price-seed-script](https://github.com/fc-trade-manager/price-seed-script) | Gerador de preços simulados (Python) |

A lista completa está na [página da organização](https://github.com/fc-trade-manager).

## Créditos

Autor: [Mysterion147](https://github.com/Mysterion147) · Licença: [MIT](LICENSE)
