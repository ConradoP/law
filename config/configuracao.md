# 🔧 CONFIGURAÇÃO - DRA. JÚLIA ADVOCACIA

## 📋 Variáveis de Ambiente Necessárias

### WhatsApp Business API
```env
WHATSAPP_TOKEN=seu_token_permanente_meta
PHONE_NUMBER_ID=seu_phone_number_id
WEBHOOK_VERIFY_TOKEN=seu_token_verificacao
```

### OpenAI API
```env
OPENAI_API_KEY=sua_chave_openai
# Modelos utilizados:
# - gpt-4 (conversas)
# - gpt-4-vision-preview (análise documentos)
# - whisper-1 (transcrição áudio)
```

### Google Workspace
```env
GOOGLE_SHEETS_ID_ADVOCACIA=id_da_planilha_advocacia
GOOGLE_CALENDAR_ID=primary_ou_id_calendario
```

## 🔗 URLs de Configuração

### Webhook WhatsApp
```
URL Webhook: https://seu-n8n.com/webhook/dra-julia-advocacia
Método: POST
Campos Obrigatórios: messages, contacts
```

### Google Sheets - Estrutura Necessária
**Aba 1:** `Clientes_Dra_Julia`  
**Aba 2:** `Consultas_Agendadas`  
**Aba 3:** `Documentos_Gerados`  

## 🎯 IDs dos Nós N8N
```
webhook-whatsapp-julia
filtro-mensagem-valida-julia
processar-mensagem-julia
chatgpt-dra-julia-principal
```

## ⚙️ Credenciais N8N Necessárias
- `whatsapp-api-token` (HTTP Header Auth)
- `openai-api` (OpenAI API)
- `google-sheets-oauth` (Google Sheets OAuth2)
- `google-calendar-oauth` (Google Calendar OAuth2)

## 🕘 Configuração do Cron
```
Cron Expression: 0 9 * * 1-5
Descrição: Lembretes de consulta às 9h (dias úteis)
```

## ⚠️ Notas Importantes
- Mantenha os tokens seguros e atualizados
- Configure as permissões corretas no Google Workspace
- Teste o webhook antes de colocar em produção
- Monitore os logs para identificar possíveis problemas