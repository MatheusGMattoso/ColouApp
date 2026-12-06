# Arquitetura do Colou

Diagramas da arquitetura **planejada**, derivados do [AGENTS.md](../AGENTS.md) e do [README.md](../README.md). As integrações ainda não estão implementadas: quando o código divergir destes diagramas, o código e o AGENTS.md prevalecem. Atualize este arquivo junto com a mudança.

Os diagramas usam [Mermaid](https://mermaid.js.org/), que o GitHub e o VS Code (com extensão) renderizam.

1. [Visão geral do sistema](#1-visão-geral-do-sistema)
2. [Camadas do código](#2-camadas-do-código)
3. [Autenticação e autorização](#3-autenticação-e-autorização)
4. [Modelo de dados (proposta)](#4-modelo-de-dados-proposta)
5. [Ciclo de vida do pedido](#5-ciclo-de-vida-do-pedido)
6. [Checkout e webhook do Stripe](#6-checkout-e-webhook-do-stripe)
7. [Upload de arte personalizada](#7-upload-de-arte-personalizada)
8. [Cotação de frete (Melhor Envio)](#8-cotação-de-frete-melhor-envio)
9. [Fluxo de desenvolvimento e deploy](#9-fluxo-de-desenvolvimento-e-deploy)

---

## 1. Visão geral do sistema

Quem fala com quem, e onde ficam as fronteiras de confiança. Tudo que vem do navegador, de webhooks ou da chave anon do Supabase é tratado como hostil.

```mermaid
flowchart LR
    subgraph untrusted["Não confiável"]
        browser["Navegador<br/>(cliente: universitário / empresa)"]
    end

    subgraph vercel["Vercel"]
        proxy["proxy.ts<br/>(refresh de sessão)"]
        rsc["Server Components<br/>(páginas)"]
        actions["Server Actions<br/>(mutações + Zod)"]
        webhooks["Route Handlers<br/>/api/webhooks/*"]
        libs["src/lib/*<br/>(server-only)"]
    end

    subgraph supabase["Supabase"]
        auth["Auth<br/>(+ Turnstile)"]
        db[("Postgres<br/>RLS em todas as tabelas")]
    end

    subgraph r2["Cloudflare R2"]
        pub[("Bucket público<br/>imagens de produto")]
        priv[("Bucket privado<br/>artes de clientes")]
    end

    stripe["Stripe<br/>(Checkout: cartão, Pix, boleto)"]
    me["Melhor Envio<br/>(Mini Envios)"]
    turnstile["Cloudflare Turnstile"]

    browser -->|HTTPS| proxy --> rsc
    browser -->|"form / RPC"| actions
    browser -->|"PUT com URL pré-assinada"| priv
    browser -->|"imagens (domínio separado)"| pub
    browser -->|"pagamento (dados de cartão)"| stripe
    browser -.->|CAPTCHA| turnstile

    rsc --> libs
    actions --> libs
    webhooks --> libs

    libs -->|"cliente via cookie (anon + JWT)"| db
    libs -->|"service role (só webhooks/admin)"| db
    libs --> auth
    libs -->|"S3 API / presign"| r2
    libs -->|"API (secret key)"| stripe
    libs -->|"OAuth + cotação/etiquetas"| me

    stripe -->|"webhook assinado"| webhooks
    me -->|"webhook (autenticado + reconsulta)"| webhooks
    auth -.->|valida token| turnstile
```

## 2. Camadas do código

Como as pastas planejadas se organizam. Páginas ficam enxutas; a lógica de integração fica em `src/lib/`, marcada com `import "server-only"`.

```mermaid
flowchart TB
    subgraph app["src/app/ (rotas)"]
        pages["page.tsx / layout.tsx<br/>Server Components"]
        sa["actions.ts<br/>Server Actions ('use server')"]
        wh["api/webhooks/stripe<br/>api/webhooks/melhor-envio"]
    end

    subgraph components["src/components/"]
        ui["ui/<br/>primitivos genéricos"]
        feat["componentes de feature<br/>('use client' só onde precisa)"]
    end

    subgraph lib["src/lib/ (server-only)"]
        sb["supabase/<br/>server.ts · client.ts · database.types.ts"]
        st["stripe/"]
        r2m["r2/"]
        mem["melhor-envio/<br/>(refresh de token OAuth)"]
    end

    mig["supabase/migrations/<br/>schema + RLS em SQL"]

    pages --> components
    pages --> sb
    sa --> sb & st & r2m & mem
    wh --> sb & st & mem
    feat -->|chama| sa
    feat -.->|"client.ts (anon)"| sb
    mig -->|"gen types"| sb
```

## 3. Autenticação e autorização

Cada Server Action e Route Handler é um endpoint público: verifica autenticação **e** autorização por conta própria. O `proxy.ts` só renova a sessão; a barreira real é o `getUser()` no servidor mais o RLS no banco.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant B as Navegador
    participant T as Turnstile
    participant P as proxy.ts
    participant A as Server Action
    participant SA as Supabase Auth
    participant DB as Postgres (RLS)

    U->>B: Login / cadastro
    B->>T: Resolve CAPTCHA
    T-->>B: token
    B->>A: credenciais + token Turnstile
    A->>A: rate limit + Zod
    A->>SA: signIn (captchaToken)
    SA-->>A: sessão
    A-->>B: cookies httpOnly (@supabase/ssr)

    Note over B,DB: Requisições seguintes
    B->>P: request + cookies
    P->>SA: renova sessão se expirada
    P-->>A: segue para a rota
    A->>SA: auth.getUser() (nunca getSession)
    SA-->>A: user.id + app_metadata (papéis)
    A->>A: autorização (dono? admin? empresa?)
    A->>DB: query com JWT do usuário
    DB->>DB: políticas RLS (auth.uid())
    DB-->>A: só as linhas permitidas
    A-->>B: resposta com campos mínimos / erro genérico
```

## 4. Modelo de dados (proposta)

Ponto de partida para as primeiras migrations, não um schema definido. Regras que ele segue: dinheiro em centavos inteiros (`*_cents`), só a chave do objeto do R2 no banco, peso e dimensões no produto para o frete, papéis fora de `user_metadata` e IDs de eventos do Stripe guardados para idempotência.

```mermaid
erDiagram
    auth_users ||--|| profiles : "1:1"
    auth_users ||--o{ user_roles : "tem"
    auth_users ||--o{ addresses : "cadastra"
    auth_users ||--o{ artworks : "envia"
    auth_users ||--o{ orders : "faz"
    products ||--o{ product_images : "tem"
    products ||--o{ order_items : "vendido em"
    orders ||--|{ order_items : "contém"
    artworks ||--o{ order_items : "usada em"
    addresses ||--o{ orders : "entrega em"
    orders ||--o| shipments : "gera"
    coupons ||--o{ orders : "aplicado em"

    profiles {
        uuid id PK "= auth.users.id"
        text full_name
        text cpf_cnpj "PII"
        text phone "PII"
        timestamptz created_at
    }
    user_roles {
        uuid user_id FK
        text role "admin | company"
    }
    addresses {
        uuid id PK
        uuid user_id FK
        text cep
        text street
        text number
        text city
        text state
    }
    products {
        uuid id PK
        text slug UK
        text name
        int price_cents
        int weight_g
        int height_cm
        int width_cm
        int length_cm
        int stock
        bool active
    }
    product_images {
        uuid id PK
        uuid product_id FK
        text r2_key "bucket público"
        int position
    }
    artworks {
        uuid id PK
        uuid user_id FK
        text r2_key "bucket privado, UUID"
        text mime_type "png | jpeg | webp | pdf"
        int size_bytes
        text status "pending | verified | rejected"
    }
    orders {
        uuid id PK
        uuid user_id FK
        uuid address_id FK
        uuid coupon_id FK
        text status
        int subtotal_cents
        int discount_cents
        int shipping_cents
        int total_cents
        text currency "brl"
        text shipping_service_id
        text stripe_checkout_session_id UK
        timestamptz paid_at
    }
    order_items {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        uuid artwork_id FK "opcional"
        int quantity
        int unit_price_cents "snapshot do preço"
    }
    coupons {
        uuid id PK
        text code UK
        int percent_off
        int amount_off_cents
        int max_redemptions
        timestamptz expires_at
    }
    shipments {
        uuid id PK
        uuid order_id FK
        text melhor_envio_id
        text tracking_code
        text status
    }
    stripe_events {
        text event_id PK "idempotência"
        text type
        timestamptz processed_at
    }
```

Pela regra de RLS: o cliente lê e escreve só as próprias linhas de `profiles`, `addresses`, `artworks` e `orders`. Colunas sensíveis (`status`, totais, `role`, preços) só mudam pelo servidor, com service role nos webhooks ou com papel admin. `stripe_events` e `user_roles` não ficam expostos ao cliente.

## 5. Ciclo de vida do pedido

O status de pagamento muda **somente** pelo webhook verificado do Stripe, nunca pelo redirecionamento para a `success_url`.

```mermaid
stateDiagram-v2
    [*] --> pending: Checkout criado<br/>(totais calculados no servidor)

    pending --> paid: checkout.session.completed<br/>(cartão, payment_status = paid)
    pending --> awaiting_payment: checkout.session.completed<br/>(Pix/boleto, unpaid)
    pending --> expired: checkout.session.expired

    awaiting_payment --> paid: async_payment_succeeded
    awaiting_payment --> payment_failed: async_payment_failed

    paid --> in_production: admin aprova a arte
    in_production --> shipped: etiqueta Melhor Envio gerada
    shipped --> delivered: webhook/consulta Melhor Envio

    paid --> refunded: charge.refunded
    in_production --> canceled: cancelamento + reembolso

    expired --> [*]
    payment_failed --> [*]
    delivered --> [*]
    refunded --> [*]
    canceled --> [*]
```

## 6. Checkout e webhook do Stripe

Preço, frete, cupom e estoque são validados no servidor, atomicamente. O webhook confere assinatura, idempotência, valor e moeda antes de mudar o pedido.

```mermaid
sequenceDiagram
    autonumber
    participant B as Navegador
    participant A as Server Action<br/>createCheckout
    participant DB as Postgres
    participant ME as Melhor Envio
    participant S as Stripe
    participant W as /api/webhooks/stripe

    B->>A: itens (ids + qtd), endereço, serviço de frete, cupom
    A->>A: getUser() + rate limit + Zod
    A->>DB: preços, estoque, cupom (do banco, nunca do cliente)
    A->>ME: recota o frete do serviço escolhido
    A->>DB: transação: cria order "pending" + order_items<br/>(reserva estoque, aplica cupom)
    A->>S: checkout.sessions.create<br/>(amount_cents, brl, metadata.order_id)
    S-->>A: session.url
    A->>DB: grava stripe_checkout_session_id
    A-->>B: redirect para o Stripe Checkout
    B->>S: paga (cartão / Pix / boleto)
    S-->>B: redirect success_url (só mostra "processando")

    S->>W: evento + Stripe-Signature
    W->>W: constructEvent(await req.text(), assinatura)
    W->>DB: INSERT stripe_events (event_id)<br/>ON CONFLICT DO NOTHING
    alt evento já processado
        W-->>S: 200 (ignora)
    else evento novo
        W->>DB: busca order por metadata.order_id
        W->>W: confere amount_total e currency
        W->>DB: atualiza status (service role)
        W-->>S: 200
    end

    Note over S,W: Pix/boleto: o completed chega como unpaid,<br/>depois async_payment_succeeded ou async_payment_failed
```

## 7. Upload de arte personalizada

Os bytes vão direto do navegador para o bucket privado. O servidor gera a chave, fixa tipo e tamanho e confere os magic bytes antes de aceitar o arquivo.

```mermaid
sequenceDiagram
    autonumber
    participant B as Navegador
    participant A as Server Action
    participant DB as Postgres
    participant R2 as R2 (bucket privado)

    B->>A: requestUpload(mime, size)
    A->>A: getUser() + Zod<br/>(png/jpeg/webp/pdf, tamanho máximo)
    A->>A: gera chave = UUID (ignora o nome do arquivo)
    A->>DB: INSERT artworks (status = pending)
    A->>R2: presign PUT (≤ 5 min, Content-Type e Content-Length fixos)
    A-->>B: URL pré-assinada + artwork_id
    B->>R2: PUT do arquivo
    B->>A: confirmUpload(artwork_id)
    A->>DB: confere se a arte é do usuário (anti-IDOR)
    A->>R2: HEAD (tamanho) + GET Range 0-15 (magic bytes)
    alt tipo e tamanho válidos
        A->>DB: status = verified
    else inválido
        A->>R2: DELETE objeto
        A->>DB: status = rejected
    end
    A-->>B: resultado (erro genérico se falhar)

    Note over B,R2: Visualização: URL assinada de curta duração,<br/>servida de domínio separado do app
```

## 8. Cotação de frete (Melhor Envio)

A cotação roda no servidor, a partir do CEP e do peso e das dimensões que estão no banco. Usa o sandbox fora de produção e cai para outro serviço quando o pacote passa dos limites do Mini Envios.

```mermaid
flowchart TD
    start(["Cliente informa o CEP"]) --> validate{"Zod: CEP com 8 dígitos?<br/>Rate limit ok?"}
    validate -- não --> err["Erro genérico"]
    validate -- sim --> load["Carrega peso e dimensões<br/>dos produtos no banco"]
    load --> pack["Monta o pacote<br/>(soma peso, calcula volume)"]
    pack --> token{"Token OAuth<br/>válido?"}
    token -- não --> refresh["Refresh do token<br/>(src/lib/melhor-envio)"] --> env
    token -- sim --> env{"Ambiente?"}
    env -- "dev / preview" --> sandbox["API sandbox"]
    env -- produção --> prod["API de produção"]
    sandbox --> limits
    prod --> limits{"Pacote dentro dos<br/>limites do Mini Envios?"}
    limits -- sim --> mini["Oferece Mini Envios<br/>+ outras opções"]
    limits -- não --> fallback["Fallback: outros serviços<br/>(PAC, SEDEX, transportadoras)"]
    mini --> show["Mostra opções ao cliente"]
    fallback --> show
    show --> note["No checkout o servidor recota<br/>o serviço escolhido (o preço vindo do cliente não vale)"]
```

## 9. Fluxo de desenvolvimento e deploy

Conforme a seção *Fluxo de trabalho* do README e a *Definition of Done* do AGENTS.md.

```mermaid
flowchart LR
    branch["Branch própria<br/>(nunca direto na main)"] --> dev["Desenvolvimento local<br/>npm run dev · supabase local · stripe listen"]
    dev --> checks["lint · tsc · build<br/>(+ db lint e gen types se houver migration)"]
    checks --> sec{"Mexe em auth, RLS,<br/>pagamentos, uploads,<br/>webhooks ou headers?"}
    sec -- sim --> review["Rodar /security-review"] --> pr
    sec -- não --> pr["Pull request"]
    pr --> ci["GitHub Actions CI<br/>lint · typecheck · build · npm audit"]
    ci -- vermelho --> dev
    ci -- verde --> merge["Merge na main<br/>(branch protegida)"]
    merge --> vercel["Deploy na Vercel"]
    pr -.-> preview["Preview na Vercel<br/>(Stripe test, ME sandbox)"]
    dependabot["Dependabot"] -.-> pr
```
