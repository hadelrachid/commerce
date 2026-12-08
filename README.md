# DomainCommerce (`v2.10.7`)

> Extensão oficial **Estável e Homologada** para o ecossistema **[Domain-System OS](https://github.com/hadelrachid/domain-system)**.

Motor de comércio eletrônico, checkout desacoplado e liquidação financeira multigateway com arquitetura **SOLID** e zero dependências externas.

---

## ✨ Principais Recursos (`v2.10.7`)

- **Reembolso 1-Clique & Ledger Transacional (`commerce_refunds`):**
  - Contrato segregado `RefundablePaymentGatewayInterface` (ISP), reembolsos totais e parciais via Mercado Pago em 1 clique, ledger transacional com `FOR UPDATE` + `idempotency_key`, estados explícitos (`requested`, `pending`, `approved`, `rejected`, `failed`) e reconciliação automática (`reconcilePendingRefunds()`).
- **Liquidação Financeira Multigateway:**
  - **Mercado Pago:** Pix Instantâneo (QR Code e Copia-e-Cola direto na tela), Cartão de Crédito até 12x, Boleto e Checkout Pro, resolução absoluta automática de `notification_url` (mesmo com `BASE_URL` relativo), Webhook Secret (`x-signature` HMAC), seleção de ambiente Produção/Sandbox e validação em tempo real de credenciais.
  - **PayPal:** Integração oficial Orders v2 para pagamentos globais com validação estrita de certificados SSL (`CURLOPT_SSL_VERIFYPEER => true`, `CURLOPT_SSL_VERIFYHOST => 2`) e teste OAuth2 ao vivo.
  - **Stripe:** Checkout seguro para cartões nacionais/internacionais e Apple Pay com suporte a chaves restritas (`rk_live_`) e SSL estrito.
  - **Webhooks de Afiliados:** Suporte a notificações idempotentes de Hotmart, Eduzz, Monetizze e ClickBank.
- **📧 Alertas de Vendas por E-mail para o Lojista:**
  - Notificações instantâneas para qualquer e-mail cadastrado (ex.: Gmail) a cada **tentativa de compra** (Pix gerado, checkout iniciado ou pagamento recusado) e a cada **venda aprovada** (com link direto para despacho/pedidos).
  - Configuração SMTP integrada (Hostinger SSL `465`, Gmail STARTTLS `587` ou fallback `.env`) e botão **Testar Envio e Recebimento** com código de confirmação (`TEST-XXXXXX`).
- **Segurança Financeira & Arquitetura SOLID:**
  - **Cálculo 100% no Servidor:** Preços, quantidades e fretes são resolvidos exclusivamente no backend — imune a adulteração via cliente.
  - **Webhooks Idempotentes & Tipados:** `WebhookController` com injeção tipada via `CommerceSettingsInterface`, validação de divergência de valor (`amount_mismatch`), proteção contra duplicidade e bloqueio automático quando um gateway está desativado.
  - **Proteção contra IDOR e CSRF:** Validação estrita de posse de pedido (`canAccessOrder`) e tokens CSRF via `hash_equals()`.
- **Integração Nativa via Eventos:**
  - Conecta-se de forma desacoplada ao **DomainDrop** (produtos físicos/dropshipping) e ao **Academy LMS** (matrículas automáticas em cursos) através do barramento de eventos (`payment.approved`, `payment.refunded`).
- **Alta Performance:**
  - Pacote ultraleve (100% PHP 8.2 nativo), contribuindo para pontuações de **100/100/100/100 no Mobile e 100 no Desktop** no Google PageSpeed Insights.

---

## 📌 Requisitos

- **Domain-System OS (CockPit)** versão 2.9 ou superior.
- **PHP 8.2+** com extensões nativas `pdo`, `curl`, `json` e `zip` habilitadas.

---

## 🚀 Como Instalar no Domain-System (CockPit)

1. Baixe o pacote compactado `commerce.zip` na seção de [Releases](https://github.com/hadelrachid/domain-system-plugins/releases/latest) do Hub Oficial ou deste repositório.
2. Acesse o painel administrativo do seu site Domain-System (`/admin`).
3. No menu lateral, vá até a seção **Módulos (Plugins)**.
4. Clique no botão **Adicionar Novo** localizado no topo da página.
5. Selecione o arquivo `commerce.zip` e clique em **Instalar Agora**.
6. Configure suas chaves de pagamento em **E-commerce → Configurações** (`/admin/commerce/settings`).

---

## ⚙️ Atualizações Automáticas

Quando uma nova versão estável é disponibilizada, o painel do Domain-System avisa automaticamente com atualização atômica em 1 clique e verificação de integridade SHA-256.

---

## 📄 Licença

Este projeto é distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais informações.
