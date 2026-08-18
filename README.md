# 👓 DUNAMIS — E-Commerce Especializado de Óculos & Acessórios

> **📌 Showcase / Case Study Técnico (White-Label E-Commerce Platform)**  
> Este repositório é uma demonstração de arquitetura e estudo de caso do **DUNAMIS**, uma plataforma completa e moderna de e-commerce B2C especializada no segmento óptico (óculos de grau, solares, lentes e acessórios). Este documento detalha as decisões de engenharia, padrões de projeto e arquitetura de software de alta performance adotados no ecossistema de produção.

---

<p align="center">
  <img src="https://img.shields.io/badge/Next.js_15.4-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React_19.1-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js_22+-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express_5.1-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL_17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Prisma_6.17-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare_R2-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
</p>

---

## 🎯 Sobre o Projeto & Impacto de Negócio

O **DUNAMIS** foi projetado para oferecer uma experiência de compra fluida e segura para o varejo óptico, integrando regras avançadas de produto, checkout unificado e gestão de conteúdo:

### 💡 Funcionalidades de Alto Valor:
* **🛍️ Catálogo de Produtos com Variantes:** Suporte a armações de grau, óculos de sol e lentes com variações de atributos, busca textual e filtros dinâmicos por categoria.
* **🛒 Carrinho Local com Reconciliação (Guest-to-Auth):** Gestão de carrinho e favoritos anônimos com merge automático pós-login via Better Auth.
* **💳 Checkout Unificado & Pagamentos:** Integrado ao MercadoPago (PIX e Cartão de Crédito) com processamento de webhooks com validação HMAC e atualizações em tempo real via WebSockets.
* **✍️ CMS de Blog & Inbound Marketing:** Gestão completa de publicações com editor rico (Tiptap v3), SEO por slug e newsletter com confirmação *double opt-in* via Brevo SDK.
* **📊 Analytics Operational & Reviews:** Painel administrativo com métricas operacionais de vendas e avaliações de produtos verificadas por compra.

---

## 📸 Demonstração Visual (UI / UX)

| Vitrine de Produtos & Filtros | Fluxo de Checkout & Pagamento | Painel Admin & Analytics |
| :---: | :---: | :---: |
| ![Vitrine](assets/Dunamis_Store.png) | ![Checkout](assets/Dunamis_Checkout.png) | ![Admin](assets/Dunamis_Admin.png) |

---

## 🏗️ Arquitetura de Software & Diagrama do Sistema

O backend foi desenvolvido seguindo rigorosamente a **Arquitetura Hexagonal Modular (Ports & Adapters)**, garantindo desacoplamento entre os casos de uso do e-commerce, os adaptadores de transporte (REST e WebSockets) e os provedores de infraestrutura.

```mermaid
flowchart TD
    subgraph Client ["Frontend App (Next.js 15 + React 19)"]
        UI[UI Components - shadcn/ui + Radix UI]
        TQ[TanStack Query v5 + Table v8]
        MP_SDK[MercadoPago Checkout Bricks]
        WS_C[Socket.IO Client]
    end

    subgraph Edge ["Edge & Routing Layer"]
        VERCEL[Vercel / Cloudflare Tunnel]
    end

    subgraph Backend ["Backend Service (Node.js 22 + Express 5)"]
        subgraph Ports_Adapters ["Arquitetura Hexagonal Modular"]
            HTTP_A[HTTP Controllers / Better Auth]
            WS_A[WebSocket Handlers - Socket.IO]
            UC[Use Cases / Domain Logic]
            PAY_STRATEGY[Payment Provider Strategy]
            STORAGE_FAC[MediaStorageFactory]
        end
    end

    subgraph External ["Gateways & Services"]
        MP_API[MercadoPago API - PIX & Cartão]
        BREVO[Brevo Email SDK - Double Opt-In]
    end

    subgraph Persistence ["Persistence & Storage Layer"]
        PG[(PostgreSQL 17 + Prisma 6)]
        R2[Cloudflare R2 Storage - S3 API]
    end

    UI --> TQ & WS_C & MP_SDK
    TQ -->|REST API| VERCEL
    WS_C -->|WebSockets| VERCEL
    VERCEL --> HTTP_A & WS_A
    HTTP_A & WS_A --> UC
    UC --> PAY_STRATEGY & STORAGE_FAC
    PAY_STRATEGY -->|Webhooks HMAC| MP_API
    UC -->|E-mails Transacionais| BREVO
    UC -->|Prisma ORM| PG
    STORAGE_FAC -->|AWS SDK S3| R2
```
## 🛠️ Tech Stack Completa

### Frontend Ecosystem
- **Core:** Next.js 15.4 (App Router), React 19.1, TypeScript 5.8  
- **Styling & UI:** Tailwind CSS v4, shadcn/ui, Radix UI, Sonner  
- **State Management & Fetching:** TanStack Query v5, TanStack Table v8  
- **Forms & Validation:** React Hook Form v7, Zod v4  
- **Auth & Session:** Better Auth 1.4 (Google OAuth + Email/Senha com sessões)  
- **Rich Editor & Export:** Tiptap v3, `@react-pdf/renderer`, `xlsx`  
- **Payments UI:** MercadoPago Checkout Bricks (`@mercadopago/sdk-react`)  

### Backend & Infrastructure
- **Runtime & Framework:** Node.js 22+, Express 5.1 (Arquitetura Hexagonal Modular)  
- **Database & ORM:** PostgreSQL 17, Prisma ORM 6.17  
- **Payments Engine:** MercadoPago SDK Node v2 via Strategy Pattern  
- **Transactional Email:** Brevo SDK v5 (`@getbrevo/brevo`) com Double Opt-in  
- **Media Engine:** MediaStorageFactory (Local / Cloudflare R2), Sharp (WebP síncrono) e FFmpeg (H.264)  
- **Real-Time Protocol:** Socket.IO v4.8 (Status de pedidos e pagamentos em tempo real)  
- **Testing:** Vitest 3.2, Supertest, `fast-check` (Property-Based Testing)  
- **Containerization:** Docker & Docker Compose  

---

## ⚡ Destaques da Engenharia & Decisões Técnicas

1. **Padrão Strategy para Processamento de Pagamentos**  
   Interface agnóstica de pagamentos permitindo transacionar via MercadoPago (PIX e Cartão de Crédito) com verificação de webhooks via HMAC, pronta para expansão para novos provedores sem impacto no módulo de pedidos.  

2. **Reconciliação Inteligente de Carrinho e Favoritos (Merge Pós-Login)**  
   Mecanismo de mescla automática do estado mantido no navegador durante a navegação anônima com os dados persistidos no PostgreSQL assim que o usuário autentica via Better Auth.  

3. **Arquitetura de Mídia Flexível com Presigned URLs**  
   Utilização do padrão Factory (`MediaStorageFactory`) para isolar o ambiente de desenvolvimento (disco local) do ambiente de produção (Cloudflare R2 via API S3). As imagens são otimizadas via Sharp e as URLs de upload geradas via Presigned URLs.  

4. **Testes de Integração & Property-Based Testing com `fast-check`**  
   Estratégia de testes abrangendo unidades e integrações sobre um container dedicado do banco de dados (`postgres_test`) combinado com testes de propriedades para garantir consistência financeira de carrinhos e cupons.

---

## 📂 Estrutura Modular do Projeto

```text
dunamis/
├── app/
│   ├── backend/                        # API Node.js + Express 5 (Hexagonal Modular)
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── modules/            # Módulos Isolados de Domínio
│   │   │   │   │   ├── addresses/      # Endereços de entrega
│   │   │   │   │   ├── analytics/      # Dashboard e métricas de vendas
│   │   │   │   │   ├── blog/           # Inbound marketing e artigos
│   │   │   │   │   ├── ecommerce/      # Produtos, variantes e categorias
│   │   │   │   │   ├── orders/         # Gestão de pedidos e checkout
│   │   │   │   │   ├── payments/       # Engine de pagamentos (Strategy)
│   │   │   │   │   └── reviews/        # Avaliações verificadas de produtos
│   │   │   └── infrastructure/         # Adaptadores (DB, Storage, HTTP, WS)
│   │   └── prisma/                     # Schema e migrações do PostgreSQL
│   ├── frontend/                       # Next.js 15 App Router + React 19
│   │   └── src/
│   │       ├── app/
│   │       │   ├── (auth)/             # Autenticação e recuperação de acesso
│   │       │   ├── (dashboard)/        # Painel Administrativo de Gestão
│   │       │   └── (public)/           # Loja, Catálogo, Blog e Checkout
│   │       ├── _components/            # Componentes visuais modulares
│   │       └── _contexts/              # Estado global do carrinho e favoritos
│   └── docker-compose.yml              # Containers PostgreSQL (Dev & Test)
```
## 🧪 Suíte de Testes

O projeto conta com testes unitários e de integração focados na camada de domínio e casos de uso:

```bash
# Execução dos testes via Vitest
pnpm vitest run --reporter=verbose "newsletter"
pnpm vitest run --reporter=verbose "payments"
pnpm vitest run --reporter=verbose "integration"
```
## 📄 Licença & Direitos Autorais

> **Proprietário — Todos os direitos reservados.**  
> Este repositório é publicado exclusivamente para fins de demonstração de arquitetura de software e portfólio técnico de um sistema desenvolvido sob encomenda para cliente privado.

- **Propriedade Intelectual:** Todo o código-fonte, estrutura de banco de dados, regras de negócio e marcas registradas são de propriedade privada e confidencial do cliente.
- **Restrição de Uso:** É estritamente proibida qualquer cópia, distribuição, modificação, reprodução ou exploração comercial deste código, no todo ou em parte, sem autorização prévia e expressa por escrito.
- **Finalidade:** Exposição de decisões de engenharia, padrões de projeto (*Design Patterns*) e domínio de stack tecnológica para avaliação de senioridade técnica.

## ✉️ Contato & Soluções Corporativas

Interessado em arquitetar ou desenvolver uma plataforma SaaS/Full Stack escalável para a sua empresa? Vamos conversar:

- 🌐 **Portfólio:** [endersonmillan.com](https://endersonmillan.com)
- 💼 **LinkedIn:** [linkedin.com/in/enderson-millan](https://www.linkedin.com/in/enderson-millan)
- ✉️ **E-mail:** [millanendersondev@gmail.com](mailto:millanendersondev@gmail.com)
