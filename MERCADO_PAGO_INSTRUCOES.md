# Como Configurar o Mercado Pago

Para integrar o Mercado Pago no seu site e receber pagamentos dos ebooks, siga estes passos:

## 1. Criar Conta no Mercado Pago

1. Acesse: https://www.mercadopago.com.br/
2. Crie uma conta de vendedor
3. Complete o cadastro com seus dados pessoais
4. Verifique sua conta com CPF/CNPJ

## 2. Obter Access Token

1. Acesse o painel de desenvolvedores: https://www.mercadopago.com.br/developers/panel
2. Clique em "Suas integrações"
3. Crie uma nova aplicação ou use uma existente
4. Copie o **Access Token de Produção** (ou de Teste para testes)

## 3. Configurar Variáveis de Ambiente

Crie um arquivo `.env.local` na raiz do projeto com o seguinte conteúdo:

```env
MERCADO_PAGO_ACCESS_TOKEN=SEU_ACCESS_TOKEN_AQUI
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

**Para produção:**
```env
MERCADO_PAGO_ACCESS_TOKEN=SEU_ACCESS_TOKEN_DE_PRODUCAO
NEXT_PUBLIC_BASE_URL=https://seu-dominio.com
```

## 4. Configurar Webhook (Opcional)

Para receber notificações automáticas quando um pagamento for aprovado:

1. No painel do Mercado Pago, vá em "Webhooks"
2. Adicione a URL do webhook: `https://seu-dominio.com/api/mercadopago/webhook`
3. Configure para receber notificações de "payment"

## 5. Testar a Integração

1. Inicie o servidor de desenvolvimento: `npm run dev`
2. Acesse a página de e-books
3. Clique em "Comprar Agora" no ebook premium
4. Preencha os dados no checkout
5. Será redirecionado para o Mercado Pago
6. Faça um pagamento de teste
7. Após o pagamento, será redirecionado para a página de sucesso

## 6. Modo Teste vs Produção

**Modo Teste:**
- Use credenciais de teste do Mercado Pago
- Faça pagamentos simulados
- Não cobra dinheiro real

**Modo Produção:**
- Use credenciais de produção
- Pagamentos reais são processados
- Você recebe o dinheiro na sua conta Mercado Pago

## 7. Receber Pagamentos

Os pagamentos são creditados na sua conta Mercado Pago. Você pode:
- Transferir para sua conta bancária
- Usar para fazer compras no Mercado Livre
- Deixar acumulado para futuras operações

## 8. Enviar Ebook Após Pagamento

Atualmente, o webhook está configurado para registrar as notificações. Para enviar automaticamente o ebook após o pagamento, você precisará:

1. Implementar um sistema de banco de dados para registrar as compras
2. No webhook, verificar se o pagamento foi aprovado
3. Enviar automaticamente o email com o link de download
4. Ou integrar com um serviço de email como SendGrid, Resend, etc.

## Suporte

Se tiver dúvidas, consulte a documentação oficial:
- https://www.mercadopago.com.br/developers/pt/docs/checkout-pro/integration-configuration/integrate-with-checkout-pro
