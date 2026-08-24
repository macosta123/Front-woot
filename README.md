# Front-woot
Página de configuração de Bot via iFrame no chatwoot para robôs no N8N

# Base de Conhecimento — Workflow n8n

Workflow n8n que gerencia a base de conhecimento (RAG) e o system prompt de agentes de IA multi-tenant, com uma página de configuração (HTML embutido) para o usuário final editar prompt, subir documentos/PDFs, extrair conteúdo de sites e cadastrar integrações de API.

Este repositório contém a versão **sanitizada** do workflow (`Base de Conhecimento (limpo).json`) — sem credenciais, domínio de produção ou dados reais de execução — pronta para publicação.

## O que o workflow faz

- **Webhook `config-ia`**: serve a página HTML de configuração (prompt, base de conhecimento, integrações de API).
- **Webhook `atualizar-conhecimento`**: recebe uploads de PDF, extração de sites, updates de prompt e cadastro de APIs, e distribui via `Switch` para o fluxo correto.
- **Webhook `delete-dados`**: remove documentos/vetores da base de conhecimento.
- **Vector Store (PGVector)**: armazena os embeddings dos documentos e páginas extraídas, filtrados por `account_id` (empresa) e `user_id` (agente).
- **Embeddings**: Google Gemini.
- **AI Agent**: gera automaticamente um system prompt profissional a partir de um formulário (nome, cargo, empresa, tom de voz, produtos, horários de funcionamento etc.), com um bloco de segurança injetado que obriga o agente a consultar a base de conhecimento antes de responder.

## Pré-requisitos

- Instância n8n com os nodes `@n8n/n8n-nodes-langchain` (LangChain) habilitados.
- Banco Postgres com a extensão `pgvector` e as tabelas:
  - `knowledge_base_vectors` (usada pelo Vector Store)
  - `ai_agent_configs` (armazena o system prompt por `account_id` + `user_id`)
- Uma credencial de API do Google Gemini (para embeddings e para o AI Agent).

## Como importar e configurar

1. **Importe o JSON** no seu n8n (Workflows → Import from File).
2. **Recrie as credenciais** removidas na sanitização:
   - Credencial Postgres: aponte para o seu banco e associe aos nodes que usam `SEU_CREDENTIAL_ID_POSTGRES` (`atualizabasedeconhecimento`, `atualizabasedeconhecimento1`, `atualizabasedeconhecimento3`, `deleta_arquivo`, `deleta_arquivo1`, `coleta_prompt`, `coleta_base`).
   - Credencial Google Gemini: associe aos nodes que usam `SEU_CREDENTIAL_ID_GEMINI` (`Embeddings Google Gemini`, `Embeddings Google Gemini1`, `Google Gemini Chat Model`).
3. **Ajuste o domínio**: substitua `SEU-DOMINIO.exemplo.com.br` pela sua URL real de produção em dois lugares:
   - Node `url` (Set), no fluxo da página de configuração.
   - Dentro do HTML embutido no node `site`, nas constantes `N8N_SAVE_URL` e `N8N_DELETE_URL`.
4. **Ative os 3 webhooks** (`config-ia`, `atualizar-conhecimento`, `delete-dados`) e confira as URLs de produção geradas pelo n8n.
5. **Crie as tabelas no Postgres**, se ainda não existirem (ajuste os nomes/colunas conforme o seu schema real — os nodes usam `account_id`, `user_id`, `system_prompt`, e a tabela de vetores usa o padrão do node PGVector do n8n).

## Uso

Acesse a página de configuração via:

```
https://SEU-DOMINIO.exemplo.com.br/webhook/config-ia?account_id=SUA_CONTA&user_id=SEU_AGENTE
```

Na página você pode:
- Editar e salvar o system prompt do agente (ou gerar um automaticamente pelo botão "Gerar com IA").
- Enviar PDFs ou extrair conteúdo de sites para a base de conhecimento.
- Cadastrar integrações de API externas que o agente pode chamar (com suporte a Bearer Token, API Key, Basic Auth ou login dinâmico/OAuth2).
- Remover documentos e APIs cadastrados.

## O que foi removido/sanitizado neste JSON

- IDs de credenciais do Postgres e do Google Gemini → substituídos por placeholders.
- Domínio de produção `ia-tenant.openboxbrasil.com.br` → substituído por `SEU-DOMINIO.exemplo.com.br`.
- Bloco `pinData` → removido inteiro (continha IP público real, host de produção e `account_id` de um cliente real usados em um teste; não é necessário para o funcionamento do workflow).

## Aviso de segurança

- Nunca commite credenciais reais neste repositório. Configure-as diretamente no n8n após a importação.
- O node de extração de site (`scrapeWebsite`) envia `ignore_ssl: true`/`allowUnauthorizedCerts: true` — avalie se isso é aceitável para o seu caso de uso antes de usar em produção, pois desabilita a verificação de certificado SSL do site de origem.
- A tabela `ai_agent_configs` armazena o system prompt em texto puro; trate o acesso ao banco como sensível, já que o prompt pode conter regras de negócio da empresa.
