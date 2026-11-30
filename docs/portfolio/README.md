# Transjap Horímetros

Aplicação para registrar e revisar horímetros e odômetros de equipamentos e veículos. O projeto combina leitura de campo, evidência fotográfica e acompanhamento das divergências pela equipe.

## O que o projeto mostra

- Registro de leituras com evidências e revisão humana dos resultados de OCR.
- Captura offline com IndexedDB e sincronização idempotente.
- Interface Next.js e backend ASP.NET Core com Entity Framework Core e SQL Server.

## Onde encontrar o código

| Pasta | Conteúdo |
| --- | --- |
| [src/](../../src/) | Interface, rotas web e implementação offline. |
| [apps/api/src/](../../apps/api/src/) | API e camadas de domínio, aplicação e infraestrutura. |
| [apps/api/tests/](../../apps/api/tests/) | Testes do backend. |
| [docs/](../../docs/) | Documentação técnica do projeto. |

## Verificações do frontend

Com Node.js e npm instalados:

```bash
npm ci
npm run lint
npm test
```

A validação de PR no GitHub também executa os testes do backend.
