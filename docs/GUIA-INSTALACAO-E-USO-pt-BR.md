# Guia prático de instalação e uso — SAP Business One MCP Server (pt-BR)

Este guia complementa o `README.md` oficial do sample. Ele foi escrito depois de instalar,
compilar, subir o servidor e fazer o handshake MCP nesta cópia do projeto, então inclui os
detalhes que só aparecem quando você roda de verdade (e que o README não menciona).

- **O que é**: um servidor MCP (Model Context Protocol) que expõe o **Service Layer OData** do
  SAP Business One como ferramentas para agentes de IA (Claude, GitHub Copilot, Cline, Goose…).
- **O que não é**: não é produto. É um *sample* da SAP, para estudo e adaptação.
- **Transporte**: apenas **Streamable HTTP** (`POST /mcp`). **Não existe stdio** neste sample.

---

## Sumário

1. [Pré-requisitos e o "portão" FP2608](#1-pré-requisitos-e-o-portão-fp2608)
2. [Escolha do modo: `direct` ou `oauth`](#2-escolha-do-modo-direct-ou-oauth)
3. [Instalação (passo a passo verificado)](#3-instalação-passo-a-passo-verificado)
4. [Configuração do `.env` — duas receitas prontas](#4-configuração-do-env--duas-receitas-prontas)
5. [Subir e validar o servidor](#5-subir-e-validar-o-servidor)
6. [Armadilhas que custam horas](#6-armadilhas-que-custam-horas)
7. [Conectar o cliente de IA](#7-conectar-o-cliente-de-ia)
8. [Como usar no dia a dia](#8-como-usar-no-dia-a-dia)
9. [Configurar Keycloak / Extension SSO Manager](#9-configurar-keycloak--extension-sso-manager)
10. [Operação: logs, auditoria, cache e multiempresa](#10-operação-logs-auditoria-cache-e-multiempresa)
11. [Limitações do sample](#11-limitações-do-sample)
12. [Os outros dois projetos do GitHub — o que aproveitar](#12-os-outros-dois-projetos-do-github--o-que-aproveitar)
13. [Roteiro sugerido](#13-roteiro-sugerido)

---

## 1. Pré-requisitos e o "portão" FP2608

| Requisito | Versão mínima | Como verificar |
|---|---|---|
| SAP B1 Service Layer | **10.0 FP2608** | `GET https://<sl>:50000/b1s/v2/$metadata` responde e a versão do B1 é FP2608+ |
| SAP B1 SLD | FP2608 | `https://<host>:40000/ControlCenter` abre |
| IAM / Keycloak do B1 | FP2608 | necessário só no modo `oauth` |
| Node.js | 22.22.3 | `node --version` |
| npm | 10.9.8 | `npm --version` |

> **Este é o principal filtro do projeto.** O sample depende de APIs do Service Layer
> introduzidas no FP2608. Em um ambiente 10.0 FP2305/FP2405, por exemplo, ele compila e sobe,
> mas as chamadas de metadados/entidades não se comportam como esperado. Confirme a FP **antes**
> de investir na instalação — se o ambiente for anterior, veja a alternativa no
> [item 12](#12-os-outros-dois-projetos-do-github--o-que-aproveitar).

Observação prática sobre `engines`: o `package.json` exige `node >=22.22.3` e `npm >=10.9.8`, mas
o npm **não bloqueia** a instalação por isso (só bloquearia com `engine-strict=true`). Nesta
máquina, com Node 22.22.2 / npm 10.9.7, `npm install`, `npm run build` e o servidor rodaram sem
problema. Ainda assim, para um ambiente que vai ser usado, instale a versão pedida.

---

## 2. Escolha do modo: `direct` ou `oauth`

O servidor tem dois modos de autenticação (`AUTHENTICATION_MODE`):

| | `direct` | `oauth` (padrão) |
|---|---|---|
| Como autentica no B1 | usuário/senha do B1 no `.env`; o servidor faz `POST /b1s/v2/Login` e usa a sessão | token Bearer validado no Keycloak; identidade do usuário final é preservada |
| Empresa (company DB) | **fixa**, definida em `B1_COMPANY_DB` | **dinâmica**, escolhida em runtime via SLD |
| Ferramentas de empresa (`b1_list_companies`, `b1_select_company`) | **não são registradas** | registradas |
| Quem precisa existir | só o Service Layer | Service Layer + SLD + Keycloak |
| Serve para | laboratório, PoC, entender o fluxo | homologação/produção, multiusuário e multiempresa |

Confirmado no código: as ferramentas de empresa só entram no registro quando
`config.isOAuthMode()` é verdadeiro (`src/tools/b1-tool-registry.ts:57`). Em modo `direct`, um
`tools/list` devolve exatamente 6 ferramentas: `b1_find_entities`, `b1_get_entity_schema`,
`b1_read`, `b1_write`, `b1_copy_document`, `b1_create_payment`.

**Recomendação**: comece em `direct` contra uma base de teste (ex.: `SBODEMOBR`) para entender
o fluxo em uma tarde. Só depois monte o `oauth`, que é onde mora a maior parte do trabalho
(Keycloak, escopos, audience, hosts confiáveis).

---

## 3. Instalação (passo a passo verificado)

```bash
# 1. dependências
npm install

# 2. compilar TypeScript -> dist/
npm run build

# 3. testes unitários (opcional, mas informativo)
npm test
```

O que esperar:

- `npm install` e `npm run build` terminam com código 0.
- `npm test` **falha com 2 asserções conhecidas** em
  `src/tests/unit/b1-service-layer.test.ts` (`fetchPersonalFieldsSetups` e
  `fetchPersonalFieldsByTable`): o código retorna os campos extras `abstractTable` e `category`
  que o `toEqual` do teste não espera. **173 de 175 testes passam.** É um defeito do sample, não
  do seu ambiente — não gaste tempo procurando erro de instalação por causa disso.

Onde o projeto grava coisas em disco:

- `dist/` — build.
- `logs/` — logs de aplicação e de auditoria (rotacionados). Ambos ativados por padrão.
- `certs/server.crt` / `certs/server.key` — certificado **autoassinado** que vem no pacote.

---

## 4. Configuração do `.env` — duas receitas prontas

```bash
cp .env.example .env
```

### Receita A — laboratório (modo `direct`, HTTP, mesma máquina)

```env
NODE_ENV=development
AUTHENTICATION_MODE=direct

# HTTP simples: evita o aviso de certificado autoassinado nos clientes
HTTPS_ENABLED=false
PORT=3000

# IMPORTANTE: inclua a PORTA aqui (veja a seção 6)
MCP_ALLOWED_HOSTS=localhost:3000,127.0.0.1:3000

# só o host: o servidor acrescenta /b1s/v2/ sozinho
SERVICE_LAYER_ROOT_URL=https://sl.suaempresa.local:50000

B1_COMPANY_DB=SBODEMOBR
B1_USERNAME=manager
B1_PASSWORD=***

# Service Layer com certificado autoassinado (só em laboratório)
AUTH_ALLOW_SELF_SIGNED=true

# Enquanto estiver aprendendo, veja tudo no console
APP_LOG_LEVEL=debug
APP_LOG_CONSOLE_ENABLED=true

# Se o seu cliente MCP não suportar elicitation, escritas seriam sempre bloqueadas
# MCP_HUMAN_CONFIRMATION_ENABLED=false

# Durante desenvolvimento de UDO/UDF, derruba o cache de metadados para 5 min
METADATA_CACHE_TTL_MINUTES=5
```

### Receita B — homologação/produção (modo `oauth`, HTTPS)

```env
NODE_ENV=production
AUTHENTICATION_MODE=oauth

HTTPS_ENABLED=true
HTTPS_KEY_PATH=./certs/server.key
HTTPS_CERT_PATH=./certs/server.crt
PORT=3000

SERVICE_LAYER_ROOT_URL=https://sl.suaempresa.com:50000
SLD_ROOT_URL=https://sld.suaempresa.com:40000

OAUTH_BASE_URL=https://keycloak.suaempresa.com/auth/realms/sapb1/
OAUTH_CLIENT_ID=b1-mcp-server
OAUTH_CLIENT_SECRET=***

OAUTH_REQUIRED_SCOPES=b1_mcp:access
OAUTH_VERIFY_SCOPES=true
VALIDATE_AUDIENCE=true
TOKEN_VALIDATION_MODE=introspection-with-jwt-fallback

# atrás de proxy reverso / nome público
MCP_BASE_URL=https://mcp.suaempresa.com
MCP_ALLOWED_HOSTS=mcp.suaempresa.com,mcp.suaempresa.com:443

# nunca em produção:
AUTH_ALLOW_SELF_SIGNED=false
MCP_HUMAN_CONFIRMATION_ENABLED=true
```

Para CA interna, em vez de `AUTH_ALLOW_SELF_SIGNED=true` use a variável do Node:

```bash
NODE_EXTRA_CA_CERTS=/caminho/para/ca-interna.pem npm start
```

`AUTH_ALLOW_SELF_SIGNED=true` desliga a verificação TLS nas chamadas de saída para **Service
Layer, SLD e Keycloak** ao mesmo tempo (`src/services/b1-service-layer.ts`,
`src/tools/b1-auth-tools.ts`, `src/utils/token-manager.ts`). É aceitável em laboratório, não em
produção.

Referência completa de variáveis: `docs/CONFIGURATION_REFERENCE.md`.

---

## 5. Subir e validar o servidor

```bash
npm start
```

Validação em três níveis — todos os comandos abaixo foram executados nesta cópia:

**a) Saúde (não exige autenticação):**

```bash
curl -s http://localhost:3000/health
# {"status":"healthy","timestamp":"...","version":"1.0.0",
#  "checks":{"auditLogger":{"healthy":true},"personalFieldCache":{"healthy":true}}}

curl -s http://localhost:3000/docs
```

**b) Handshake MCP (prova que o endpoint fala o protocolo):**

```bash
curl -s -D- -X POST http://localhost:3000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{
        "protocolVersion":"2025-06-18","capabilities":{},
        "clientInfo":{"name":"curl","version":"1"}}}'
```

Resposta esperada: cabeçalho `mcp-session-id: <uuid>` e um evento SSE com
`"serverInfo":{"name":"b1-mcp-server","version":"1.0.0"}`.

**c) Listar as ferramentas** (use o `mcp-session-id` devolvido acima):

```bash
SID=<uuid-devolvido>
curl -s -X POST http://localhost:3000/mcp -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' -H "mcp-session-id: $SID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

curl -s -X POST http://localhost:3000/mcp -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' -H "mcp-session-id: $SID" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Em modo `oauth`, acrescente `-H "Authorization: Bearer <token>"` e
`-H "x-b1-companyID: <CompanySchemaName>"`.

---

## 6. Armadilhas que custam horas

### 6.1. `MCP_ALLOWED_HOSTS` precisa incluir a porta

O padrão é `MCP_ALLOWED_HOSTS=127.0.0.1,localhost`. O SDK MCP compara o header `Host`
**por igualdade exata de string**, e o navegador/cliente envia `localhost:3000`. Resultado com o
padrão de fábrica:

```
HTTP/1.1 403 Forbidden
{"jsonrpc":"2.0","error":{"code":-32000,"message":"Invalid Host header: localhost:3000"},"id":null}
```

`/health` e `/docs` continuam funcionando (isso engana), mas **todo `POST /mcp` é recusado**.
Correção:

```env
MCP_ALLOWED_HOSTS=localhost:3000,127.0.0.1:3000,localhost,127.0.0.1
```

Atrás de proxy reverso, liste também o nome público (com e sem porta).

### 6.2. HTTPS com certificado autoassinado é o padrão

`HTTPS_ENABLED=true` é o default e o pacote traz `certs/server.crt` autoassinado. Muitos
clientes MCP recusam esse certificado sem uma exceção explícita. Em laboratório, prefira
`HTTPS_ENABLED=false`. Em produção, use certificado de CA confiável ou termine o TLS num proxy
reverso e aponte `MCP_BASE_URL` para a URL externa `https://`.

### 6.3. `NODE_ENV` é `production` por padrão

Se você não definir `NODE_ENV=development`, o servidor assume produção, reduz o detalhe dos
erros e emite avisos (CORS não configurado, URL base em HTTP). Em laboratório isso atrapalha o
diagnóstico.

### 6.4. Escrita exige elicitation no cliente

Com `MCP_HUMAN_CONFIRMATION_ENABLED=true` (padrão), toda escrita (`create`/`update`/`delete`) e
toda leitura que selecione campos classificados como dado pessoal dispara
`elicitation/create`. Se o cliente não suportar, a operação é **bloqueada** com uma mensagem do
tipo *"Write operation blocked: this MCP client invocation does not provide server-initiated
elicitation support"*. Suportam hoje: GitHub Copilot (VS Code) e Goose. O Cline (v4.0.8) não
suporta. Em pipeline automatizado, `MCP_HUMAN_CONFIRMATION_ENABLED=false` — assumindo o risco.

### 6.5. Versão do protocolo MCP

O README diz que o cliente precisa suportar `2025-11-25`. Na prática, o servidor anuncia a
versão mais recente do SDK e **negocia para baixo**: um `initialize` com `2025-06-18` foi aceito
e respondido com `"protocolVersion":"2025-06-18"`. O SDK aceita `2025-06-18`, `2025-03-26`,
`2024-11-05` e `2024-10-07`. O verdadeiro requisito de cliente é o suporte a **elicitation**
(item 6.4), não o número da versão.

### 6.6. `SERVICE_LAYER_ROOT_URL` é só o host

Sem `/b1s/v2/` no fim — o servidor concatena internamente. Com o caminho, as chamadas falham
com 404.

### 6.7. UDO/UDT/UDF novos não aparecem na hora

Metadados ficam em cache por `METADATA_CACHE_TTL_MINUTES` (padrão 30). Enquanto estiver
criando objetos customizados, baixe para `5` ou reinicie o servidor. Códigos de UDO precisam
seguir as regras de identificador OData (letras, dígitos e `_` — nada de espaço).

---

## 7. Conectar o cliente de IA

Endpoint: `http(s)://<host>:<porta>/mcp` — sempre transporte **HTTP streamable**.

### Claude Code (CLI)

```bash
claude mcp add --transport http b1 http://localhost:3000/mcp
```

Ou, versionado no projeto, em `.mcp.json`:

```json
{
  "mcpServers": {
    "b1": {
      "type": "http",
      "url": "http://localhost:3000/mcp",
      "headers": { "x-b1-companyID": "SBODEMOBR" }
    }
  }
}
```

O header `x-b1-companyID` é opcional: se presente e válido, o servidor usa direto e você não
precisa chamar `b1_list_companies` / `b1_select_company`.

### Claude Desktop

**Settings → Connectors → Add custom connector**, colando a URL `.../mcp`. Exige que o servidor
esteja acessível por HTTPS com certificado válido.

### GitHub Copilot (VS Code)

Melhor opção para testar **escrita**, porque suporta elicitation. Passo a passo:
`docs/B1_GITHUB_COPILOT_INTEGRATION_GUIDE.md`.

### Cline (VS Code)

`docs/B1_CLINE_INTEGRATION_GUIDE.md`. Lembre que ele não suporta elicitation (leitura funciona,
escrita não).

### Goose (Desktop)

`docs/B1_GOOSE_INTEGRATION_GUIDE.md`. Suporta elicitation e PKCE.

### MCP Inspector (depuração)

```bash
npm run inspect
```

Melhor ferramenta para ver as mensagens MCP cruas e testar cada tool isoladamente. Detalhes em
`docs/MCP_INSPECTOR.md`.

### Cliente próprio

`src/sample/simple-mcp-client.ts` (`npm run simple-mcp-client`) é um exemplo completo de PKCE +
seleção de empresa + leitura. Documentado em `docs/SIMPLE_MCP_CLIENT.md`.

---

## 8. Como usar no dia a dia

### O fluxo de descoberta progressiva

O sample não registra centenas de ferramentas CRUD. Ele registra 4 ferramentas genéricas e
espera que o modelo caminhe em etapas:

```
Passo 0 (só oauth) : b1_list_companies  -> b1_select_company
Passo 1            : b1_find_entities      (busca leve: nomes + categorias)
Passo 2            : b1_get_entity_schema  (campos, tipos, chaves)
Passo 2.1 (opc.)   : b1_get_entity_schema + structuralTypeName (ex.: DocumentLine)
Passo 3a           : b1_read               (read | read-single)
Passo 3b           : b1_write              (create | update | delete + confirmação)
```

A regra de ouro na hora de escrever o prompt: **não deixe o modelo adivinhar nome de entidade
ou de campo**. Peça explicitamente para descobrir antes. Isso vale ainda mais em bases
brasileiras, com localização e UDFs próprios.

### Exemplos de prompt que funcionam bem

```
Liste as entidades de vendas disponíveis no B1 e depois me mostre o schema de Orders.
```
```
Traga os 10 pedidos de venda com maior DocTotal deste mês, com CardCode, DocNum e DocTotal.
```
```
Descreva BusinessPartners e depois atualize o telefone do parceiro C00001 para 11-5555-0000.
```
```
Quais workflow tools o servidor B1 oferece?
```
(este último faz o agente chamar `b1_find_entities` com `category: 'workflow'`)

### Tradução para chamadas de ferramenta

| Pedido em português | Ferramenta | Parâmetros |
|---|---|---|
| "10 pedidos de venda" | `b1_read` | `{entityName:"Orders", operation:"read", topNumber:10}` |
| "pedido DocEntry 12345" | `b1_read` | `{entityName:"Orders", operation:"read-single", parameters:{DocEntry:12345}}` |
| "pedidos acima de 1000" | `b1_read` | `{entityName:"Orders", operation:"read", filterString:"DocTotal gt 1000"}` |
| "criar pedido de compra para V00001" | `b1_write` | `{entityName:"PurchaseOrders", operation:"create", parameters:{CardCode:"V00001"}}` |

### Workflows prontos

- **`b1_copy_document`** — copia documento base para o próximo do fluxo resolvendo
  `BaseType`/`BaseEntry`/`BaseLine` automaticamente (Pedido→Remessa, Remessa→NF, Pedido→NF).
  Sem isso, o modelo erra a amarração de linhas com frequência.
- **`b1_create_payment`** — cria recebimento para uma ou mais faturas A/R, buscando os saldos em
  aberto e alocando automaticamente (mais antiga primeiro) ou manualmente. Tem
  `validateOnly: true` — **use isso para o primeiro teste**.

### Recursos MCP (sem custo de tool call)

- `b1://service-layer/metadata` — metadados de serviços/entidades.
- `b1://constants/{tipo}` — `objectTypes`, `documentFlows`, `fieldPatterns`, `statuses`,
  `paymentTypes`, `all`.

### Dados pessoais

O servidor lê a classificação de dados pessoais do próprio B1 e, com base nela, pede
confirmação em leituras sensíveis e redige valores no retorno. Em base brasileira, campos como
CNPJ/CPF (`LicTradNum`) tendem a cair nessa classificação — é comportamento esperado, não bug.

---

## 9. Configurar Keycloak / Extension SSO Manager

Resumo do que o `docs/KEYCLOAK_SETUP.md` detalha (modo `oauth`):

1. **Cliente confidencial** para o servidor: Client ID `b1-mcp-server`, *Client authentication*
   ligado, *Valid Redirect URIs* apontando para a URL do servidor (`https://mcp.exemplo.com/*`).
   O *Client Secret* vai em `OAUTH_CLIENT_SECRET`.
2. **Client scope** com o nome exato `b1_mcp:access`, tipo *Default*, com *Include in token
   scope* ligado.
3. **Audience mapper** dentro desse scope, com *Included Client Audience* = o client ID do
   servidor. Sem isso, `VALIDATE_AUDIENCE=true` derruba todo token com 401.
4. **Trusted Hosts** em *Clients → Client registration*: clientes VS Code (Cline, Copilot) e
   Goose usam Dynamic Client Registration (RFC 7591). Se o IP de origem não estiver na lista, o
   fluxo OAuth nem começa — o log do Keycloak mostra `Failed to verify remote host : <IP>`.

Para o **cliente** (aplicação desktop/CLI), o caminho recomendado pela SAP é registrar no
**Extension SSO Manager**: tipo `Desktop App`, redirect URI `http://127.0.0.1:*`. Alternativa:
criar direto no Keycloak com *Standard Flow* + *Require PKCE*.

---

## 10. Operação: logs, auditoria, cache e multiempresa

- **Logs de aplicação**: `logs/`, nível por `APP_LOG_LEVEL` (`error|warn|info|debug`), rotação
  por tamanho (`APP_LOG_MAX_SIZE_BYTES`) e retenção (`APP_LOG_RETENTION_DAYS`, padrão 90).
- **Auditoria**: registra sessões, confirmações de escrita e negações. Retenção padrão de 365
  dias (`AUDIT_LOG_RETENTION_DAYS`). Mantenha ligado em produção e ajuste ao seu compliance.
- **Cache**: lista de empresas (`COMPANY_LIST_CACHE_TTL_MINUTES`, 5 min) e metadados OData
  (`METADATA_CACHE_TTL_MINUTES`, 30 min).
- **Sessões**: expiram por inatividade (`SESSION_TIMEOUT_MINUTES`, 30 min) e geram evento
  `SessionExpired`.
- **Rate limit**: `MCP_RATE_LIMIT_MAX` (120) por `MCP_RATE_LIMIT_WINDOW_MINUTES` (1).
- **Multiempresa**: uma única instância atende várias empresas em modo `oauth`. A empresa é
  ligada à **sessão MCP** — sessões diferentes podem trabalhar em empresas diferentes ao mesmo
  tempo. Para trocar, basta chamar `b1_select_company` de novo; não precisa reiniciar.

---

## 11. Limitações do sample

- Sem transporte **stdio** (só HTTP streamable).
- Sem **actions/functions** OData — apenas CRUD em entidades.
- Sem **upload/download de anexos e imagens**.
- Sem **batch** OData — cada operação é uma chamada.
- OData limitado a `$filter`, `$select`, `$top`, `$orderby`. Sem `$expand`, `$apply`, agregações.
  Na prática, isso significa que relatórios analíticos (agrupamentos, somatórios por período)
  ficam caros: o modelo tem que puxar linhas e somar. Veja o item 12 para a alternativa.

---

## 12. Os outros dois projetos do GitHub — o que aproveitar

Analisei os dois repositórios que você indicou. São coisas bem diferentes entre si e deste
sample — e as três se complementam.

### `Askinator/sap-b1-plugin` — **skills**, não servidor

- É um **plugin de skills para Claude** (13 skills: `sap-b1-invoices`, `sap-b1-payments`,
  `sap-b1-sales-process`, `sap-b1-purchasing`, `sap-b1-journal-entries`, `sap-b1-master-data`…).
  Não contém servidor nenhum: instala pelo marketplace do Claude Desktop e o servidor entra
  como *custom connector*.
- **Cuidado**: as skills chamam ferramentas com nomes `sap_b1_*` (`sap_b1_discover`,
  `sap_b1_sl_query`, `sap_b1_sl_write`, `sap_b1_get_document`, `sap_b1_sql_query`…), de um
  servidor **hospedado próprio do autor**, e **não** as ferramentas `b1_*` deste sample da SAP.
  Instalar o plugin junto com este servidor **não funciona direto** — as skills mandariam o
  modelo chamar ferramentas inexistentes.
- **O que vale copiar**: a ideia. Uma skill por processo de negócio, mais a regra
  *discovery-first* ("nunca chute conta contábil, código de imposto ou item; resolva ao vivo na
  base conectada; se não conseguir resolver, pare e pergunte"). Adaptar essas skills trocando
  `sap_b1_*` pelos nomes `b1_*` deste sample é um trabalho pequeno e de retorno alto — é
  exatamente o que faz o agente parar de errar em base com localização brasileira.
- Modelo de multiempresa dele: **um servidor por base**, uma URL por empresa. Este sample
  resolve isso de outro jeito (uma instância, empresa por sessão via SLD).

### `bersimao/b1-mcp-server` — servidor stdio com acesso a banco

- Servidor MCP em **stdio** (`npx -y b1-mcp-server`), 5 ferramentas: `connect_database`,
  `execute_sql`, `execute_service_layer`, `get_schema_info`, `check_connection`.
- Acessa **o banco direto** (HANA / MS SQL) **e** o Service Layer (`/b1s/v1` ou `/b1s/v2`).
- **Somente leitura no SQL**: qualquer `INSERT/UPDATE/DELETE/DROP/CREATE/ALTER/EXEC` é barrado
  server-side, inclusive escrita escondida dentro de bloco anônimo `DO BEGIN..END`.
- Perfis de conexão em `~/.claude/connections.json` (um por ambiente/cliente), trocáveis em
  runtime sem reiniciar. Recomenda `chmod 600` e hook de `PreToolUse` para impedir que a própria
  IA leia o arquivo.
- TLS: exige HTTPS com validação normal; para certificado legado do B1, faz **pinning por
  fingerprint** com aprovação via elicitation, guardado em `~/.claude/service-layer-trust.json`.
  Recusa rodar com `NODE_TLS_REJECT_UNAUTHORIZED=0`.
- **Não exige FP2608** e roda com Node 18+.

### Comparação

| | SAP sample (este repo) | `bersimao/b1-mcp-server` | `Askinator/sap-b1-plugin` |
|---|---|---|---|
| Tipo | servidor HTTP | servidor stdio | skills (sem servidor) |
| Acesso | Service Layer OData | Service Layer + SQL direto | — |
| Escrita | sim (com confirmação) | Service Layer sim; SQL nunca | — |
| Autenticação | OAuth/Keycloak ou usuário B1 | perfis locais com credenciais | OAuth do connector |
| Exige FP2608 | **sim** | não | depende do servidor |
| Multiempresa | por sessão, via SLD | por perfil, em runtime | um servidor por base |
| Melhor para | integração corporativa, multiusuário, com auditoria | análise/consulta pesada, uso individual do consultor | qualidade das respostas do agente |

### Recomendação prática

1. Se o ambiente é **FP2608+** e o objetivo é algo corporativo: este sample, modo `oauth`.
2. Se o ambiente é **anterior ao FP2608**, ou você quer relatórios analíticos (agrupamento,
   somatório, aging) sem sofrer com a limitação de OData do item 11: o `b1-mcp-server` do
   bersimao é o caminho — SQL de leitura resolve isso naturalmente. Os dois podem rodar ao
   mesmo tempo no mesmo cliente: um para leitura analítica, o outro para escrita transacional.
3. Independentemente da escolha: escreva skills no estilo do `sap-b1-plugin`, com a regra
   discovery-first e os nomes de ferramenta corretos do seu servidor.

---

## 13. Roteiro sugerido

**Dia 1 — laboratório.** Node 22.22.3, `npm install && npm run build`, `.env` da Receita A
contra base de demonstração, `npm start`, os três curls da seção 5. Conecte o MCP Inspector e
percorra `b1_find_entities` → `b1_get_entity_schema` → `b1_read` na mão.

**Dia 2 — cliente de IA.** Conecte Claude Code ou Copilot. Faça leituras. Depois teste uma
escrita numa base descartável e observe a confirmação por elicitation. Teste
`b1_create_payment` com `validateOnly: true` antes de postar qualquer coisa.

**Dia 3 — OAuth.** Keycloak: cliente confidencial, scope `b1_mcp:access`, audience mapper,
trusted hosts. Troque para a Receita B. Teste `b1_list_companies` / `b1_select_company`.

**Dia 4 — endurecer.** Certificado de CA válida (ou proxy reverso com `MCP_BASE_URL`),
`MCP_ALLOWED_HOSTS` com o nome público, `AUTH_ALLOW_SELF_SIGNED=false`, retenção de auditoria
conforme compliance, rate limit dimensionado.

**Depois — skills.** Adapte as skills do `sap-b1-plugin` para os nomes `b1_*` e para as regras
da sua localização (contas, CFOP, grupos de imposto, UDFs).
