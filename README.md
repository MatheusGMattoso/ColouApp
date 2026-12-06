# Colou

E-commerce de adesivos para universitários e empresas.

> **Status:** fase inicial. O repositório tem o scaffold do Next.js e as diretrizes do projeto. As integrações (Supabase, R2, Stripe, Melhor Envio) ainda não foram implementadas.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript (strict) |
| Estilo | Tailwind CSS v4 (configuração via `@theme` em `src/app/globals.css`) |
| Banco de dados e autenticação | Supabase (Postgres + Auth) |
| Imagens e arquivos | Cloudflare R2 |
| Pagamentos | Stripe (cartão, Pix, boleto) |
| Frete | Melhor Envio (Mini Envios) |
| Hospedagem | Vercel |

O `next.config.ts` já ativa `cacheComponents` e o React Compiler.

Os diagramas da arquitetura planejada (visão geral, dados, checkout, upload, frete) estão em [docs/arquitetura.md](docs/arquitetura.md).

## Roadmap

- [x] Scaffold Next.js + Tailwind
- [x] Diretrizes do projeto e de segurança ([AGENTS.md](AGENTS.md))
- [x] Repositório no GitHub
- [x] Proteção da `main`, secret scanning e Dependabot ativos no GitHub
- [x] CI no GitHub Actions (lint, typecheck, build, audit)
- [ ] `.env.example` com as variáveis necessárias
- [ ] Supabase: schema inicial, RLS e autenticação
- [ ] Catálogo de produtos com imagens no R2
- [ ] Upload de arte personalizada
- [ ] Carrinho e checkout com Stripe
- [ ] Cotação de frete e etiquetas com Melhor Envio
- [ ] Headers de segurança, rate limiting e CAPTCHA
- [ ] Deploy na Vercel

## Pré-requisitos

- Node.js 20.9 ou superior (o projeto está sendo desenvolvido no Node 24) e npm
- Conforme as integrações forem entrando:
  - [Supabase CLI](https://supabase.com/docs/guides/local-development) (usado via `npx supabase`), que precisa do Docker para o banco local
  - [Stripe CLI](https://docs.stripe.com/stripe-cli), para testar webhooks localmente
  - [Vercel CLI](https://vercel.com/docs/cli), para baixar as variáveis de ambiente

## Como rodar

```bash
git clone https://github.com/MatheusGMattoso/ColouApp.git
cd ColouApp
npm install
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000).

Quando o `.env.example` existir, copie para `.env.local` e preencha os valores, ou baixe da Vercel com `vercel env pull .env.local`. Nunca faça commit de arquivos `.env` com valores reais: o `.gitignore` ignora todos, exceto o `.env.example`.

## Comandos

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run start` | Roda o build de produção |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Checagem de tipos |
| `npm audit --omit=dev` | Auditoria de vulnerabilidades nas dependências |

Os comandos de Supabase e Stripe (migrations, geração de tipos, webhooks locais) estão em [AGENTS.md](AGENTS.md#commands).

## Estrutura

```
src/
  app/            rotas (App Router); páginas enxutas
  components/     componentes de UI (ui/ para primitivos)        [planejado]
  lib/            um módulo por integração, só no servidor       [planejado]
    supabase/  stripe/  r2/  melhor-envio/
  app/api/webhooks/  webhooks do Stripe e do Melhor Envio        [planejado]
supabase/
  migrations/     toda mudança de schema em SQL                  [planejado]
```

## Fluxo de trabalho

1. Não faça commit direto na `main`: todo trabalho vai em uma branch própria e entra por pull request.
2. Código, identificadores e mensagens de commit em inglês; textos da interface em português (pt-BR).
3. Antes de abrir o PR:
   - `npm run lint` e `npx tsc --noEmit` passando
   - `npm run build` passando, se a mudança mexer em rotas, configuração ou cache
   - Variável de ambiente nova adicionada ao `.env.example`
4. Mudanças em autenticação, RLS, pagamentos, webhooks, uploads, segredos ou headers HTTP passam por `/security-review` no Claude Code antes do merge.
5. Todo PR roda o CI ([.github/workflows/ci.yml](.github/workflows/ci.yml)): lint, typecheck, build e `npm audit`. O merge só acontece com o CI verde.

A lista completa está na seção *Definition of Done* do [AGENTS.md](AGENTS.md#definition-of-done).

## Segurança

As regras de segurança do projeto estão em [AGENTS.md → Security](AGENTS.md#security). Os pontos principais:

- RLS ativo em todas as tabelas do Supabase
- Preços, frete e totais sempre calculados no servidor
- Status do pedido muda apenas pelo webhook verificado do Stripe
- Dados de cartão nunca passam pelos nossos servidores
- Dados pessoais (CPF, endereço, telefone) fora de logs, conforme a LGPD

Se encontrar uma vulnerabilidade, não abra uma issue pública. Fale diretamente com o mantenedor.

## Desenvolvimento com agentes de IA

- [AGENTS.md](AGENTS.md): diretrizes para qualquer agente (Claude Code, Codex, Cursor): stack, convenções, segurança e regras.
- [CLAUDE.md](CLAUDE.md): importa o `AGENTS.md` para o Claude Code.

Ao tomar uma decisão de arquitetura ou segurança, registre no `AGENTS.md` para que todos os agentes a sigam.
