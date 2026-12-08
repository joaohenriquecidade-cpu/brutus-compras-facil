select * from auth.users;# Brutus Compras Fácil — starter MVP

Este repositório é uma **base inicial funcional**, não um produto pronto para venda. Inclui:
- Frontend React + Vite responsivo/PWA básico.
- Login/cadastro via Supabase Auth.
- Lista pessoal de compras.
- Registro comunitário de preços.
- Envio de relatos de possíveis fraudes.
- Tela de assinatura Premium de R$ 28/mês.
- SQL com Row Level Security.
- Edge Function inicial para criar checkout recorrente no Mercado Pago.

## 1. Requisitos
- Node.js LTS e npm.
- Conta Supabase.
- Conta de vendedor/desenvolvedor Mercado Pago para ativar assinatura.
- Git (opcional).

## 2. Rodar localmente
```bash
npm install
cp .env.example .env.local
```
Edite `.env.local` com a URL e a chave pública/anon do Supabase. Nunca coloque `service_role` ou Access Token do Mercado Pago em variáveis `VITE_`.

No Supabase, abra SQL Editor e execute os arquivos em ordem: `supabase/migrations/0001_initial.sql` e depois `supabase/migrations/0002_profile_trigger.sql`.

O cadastro aceita nome, e-mail e senha; o Supabase Auth gerencia as credenciais. A tela também oferece recuperação de senha por e-mail. Configure em **Authentication → URL Configuration** a URL local e, depois, o domínio publicado em Site URL e Redirect URLs. Configure o provedor de e-mail/SMTP antes de abrir ao público.

Depois:
```bash
npm run dev
```
Abra o endereço local mostrado pelo Vite.

## 3. Configurar assinatura
No projeto Supabase, configure os secrets da Edge Function:
```bash
supabase secrets set MERCADOPAGO_ACCESS_TOKEN=SEU_ACCESS_TOKEN
supabase secrets set APP_BASE_URL=https://SEU-DOMINIO
```
Faça deploy:
```bash
supabase functions deploy create-subscription
```
A função cria uma autorização recorrente mensal de R$ 28,00 e devolve o `init_point` do Mercado Pago.

**Atenção:** este starter ainda não implementa o webhook de confirmação/renovação/cancelamento nem a liberação automática segura do Premium. Não venda o plano como plenamente automatizado até implementar e testar webhooks assinados, reconciliação do status no servidor e fluxo de cancelamento. A tela atual não desbloqueia funcionalidades pagas.

## 4. Administrador
O painel administrativo mostrado é apenas demonstrativo e usa comparação de e-mail no navegador. Isso NÃO é segurança suficiente. Antes de produção, implemente papel `admin` validado no servidor (por exemplo, tabela de papéis com políticas RLS ou Supabase custom claims) e endpoints administrativos protegidos. Não coloque dados sensíveis no painel atual.

## 5. Limitações importantes do MVP
- Comparação de preços usa registros informados pela comunidade; não consulta supermercados automaticamente.
- O leitor de código de barras ainda não foi integrado.
- O módulo antifraude recebe relatos, mas não classifica automaticamente lojas ou confirma fraudes.
- Não há integração de IA nesta versão.
- O orçamento é local à tela e os itens ainda não têm preço estimado editável.
- Não há ainda gestão de comerciantes, notificações push ou relatórios financeiros.
- A lista e os preços não são sincronizados em tempo real.
- Antes de publicar, faça revisão de segurança, LGPD, acessibilidade, testes e termos de uso.

## 6. Próximas etapas de produção
1. Configurar domínio e hospedagem.
2. Implementar webhook Mercado Pago com validação de assinatura e consulta server-to-server.
3. Criar verificação de assinatura ativa no backend e proteção das funções Premium.
4. Criar papel administrativo seguro.
5. Integrar fontes autorizadas de preços, CNPJ e reputação; mostrar origem e data.
6. Implementar scanner de código de barras.
7. Criar política de privacidade, termos, canal de suporte e processo de exclusão de conta/dados.
8. Testar pagamentos em ambiente de teste antes de ativar produção.

## Documentação oficial
- Supabase React: https://supabase.com/docs/guides/auth/quickstarts/react
- Supabase RLS: https://supabase.com/docs/guides/database/postgres/row-level-security
- Mercado Pago criar assinatura: https://www.mercadopago.com.br/developers/pt/reference/online-payments/subscriptions/create-preapproval/post
- Mercado Pago webhooks: https://www.mercadopago.com.br/developers/pt/docs/subscriptions/additional-content/your-integrations/notifications/webhooks


## 7. Conexão real do banco — dados necessários
Para conectar este código a um projeto real, o proprietário precisa criar o projeto Supabase e inserir no arquivo `.env.local` a Project URL e a chave `anon`/publishable. Essas duas configurações são usadas pelo navegador. **Nunca envie nem publique a chave `service_role`**. Eu não consigo criar uma conta Supabase em seu nome nem acessar um projeto sem a URL/chave fornecidas pelo proprietário.
