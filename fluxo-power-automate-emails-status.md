# Fluxo Power Automate — E-mails de status → Pastas, SharePoint e Teams

> Documento de referência para implementação. Sem dados reais: nomes de caixa, site, canal e assuntos são placeholders.

## 1. Objetivo

Facilitar a vida da área que consome os e-mails de status gerados por uma Lambda (5 status possíveis, alto volume diário, com anexo que precisa ser analisado/corrigido).

- **Um único fluxo** para os 3 ambientes (DEV, HML, PRD).
- O e-mail é organizado por status em pastas do Outlook.
- O anexo vai para uma **Biblioteca de Documentos no SharePoint**, que é a **fonte da verdade** do trabalho da área.
- Card no **Teams** com dois botões: abrir o e-mail e abrir o arquivo.
- O estado do e-mail (pendente/tratado) é atualizado **automaticamente** conforme a análise no SharePoint.

## 2. Papel de cada canal

| Canal | Papel | Quem usa |
|---|---|---|
| SharePoint (biblioteca) | Fonte da verdade: arquivo, edição, situação, histórico, auditoria | Área consumidora, todo dia |
| Teams | Aviso: card por arquivo (ou resumo) com links | Área, de passagem |
| Outlook (pastas + categorias/bandeira) | Arquivo de origem, backup, rastreabilidade | Time técnico, eventualmente |

Regra: **um lugar só para trabalhar** (SharePoint). O resto é apoio.

## 3. Estados

```
⏳ Processando  →  🔴 Pendente  →  🟡 Em andamento  →  🟢 Corrigido/Tratado
   (fluxo 1)        (fluxo 1)       (manual, coluna)     (botão "Concluir")
```

- Editar o arquivo **não** conclui nada. Só o botão "Concluir" (ou a coluna Situação) conclui.

## 4. Pré-requisitos

### 4.1 Lambda / e-mail
- Ambiente no assunto, como prefixo padronizado. Exemplo de formato (placeholder):
  `[PRD] Status 02 - <descrição>`
- Status sempre em 2 dígitos (01..05).

### 4.2 Outlook
- Preferencialmente **caixa compartilhada**, que a área acessa. O botão "Abrir e-mail" só funciona para quem tem acesso à caixa.
- Regra do Outlook que joga os e-mails na pasta de entrada:
  `_ENTRADA - automático, não mexer`
- Pastas de destino: `01`, `02`, `03`, `04`, `05`. Opcional: subpastas por ambiente ou pasta `Não-PRD`.
- Pasta `_NAO_CLASSIFICADOS` para assunto fora do padrão.
- (Se usar categorias) Criar na caixa: `Processando`, `Pendente`, `Tratado`, com cores.

### 4.3 SharePoint — Biblioteca "Arquivos para correção"
| Coluna | Tipo | Observação |
|---|---|---|
| Nome | (padrão) | `yyyyMMdd-HHmmss_<nome original>` |
| Status | Escolha | 01..05 |
| Ambiente | Escolha | DEV / HML / PRD |
| Situação | Escolha | Pendente / Em andamento / Corrigido |
| Responsável | Pessoa | quem pegou o item |
| RecebidoEm | Data/hora | do e-mail |
| EmailId | Texto | ID do e-mail **depois do move** |
| LinkEmail | Hiperlink | webLink do e-mail **depois do move** |
| ConcluidoPor | Pessoa | preenchido pelo botão Concluir |
| ConcluidoEm | Data/hora | preenchido pelo botão Concluir |
| Observacao | Texto multilinha | opcional, preenchido no Concluir |

Views:
- **Pendentes**: Situação ≠ Corrigido, ordenado por RecebidoEm, agrupado por Status.
- **Hoje**: RecebidoEm = hoje.
- **Concluídos**: Situação = Corrigido.

Configuração:
- Formatação condicional da coluna Situação (vermelho/amarelo/verde).
- Indexar colunas `RecebidoEm`, `Status` e `Situação` (limite de 5.000 itens por view).
- Permissões: edição só para a área consumidora. Arquivos de DEV/HML em biblioteca separada ou filtrados.
- Fixar a biblioteca (view Pendentes) como aba no canal do Teams.
- Opcional: deixar a coluna Situação = Corrigido só via fluxo (botão).

### 4.4 Teams
- Canal/chat da área para PRD.
- Canal/chat do time técnico para DEV/HML.

## 5. Fluxo 1 — Chegada do e-mail

| # | Ação | Configuração |
|---|---|---|
| 1 | **When a new email arrives (V3)** | Pasta: `_ENTRADA`; Include Attachments = Yes; Only with Attachments = Yes; trigger condition filtrando o padrão do assunto |
| 2 | **Initialize variable** `emailId` (String) e `emailLink` (String) | vazias |
| 3 | (opcional) **Categoria Processando** | Send an HTTP request (Outlook): PATCH no e-mail com `categories: ["Processando"]` |
| 4 | **Compose `ambiente`** | ex.: `first(split(replace(triggerOutputs()?['body/subject'],'[',''),']'))` → ajustar ao formato real |
| 5 | **Compose `status`** | extrair 01..05 do assunto (ajustar ao formato real) |
| 6 | **Switch** em `status` | casos 01..05 → **Move email (V2)** para a pasta correspondente. Default → move para `_NAO_CLASSIFICADOS` + alerta |
| 7 | **Set variable** `emailId`/`emailLink` | a partir da **saída do Move** (o ID muda ao mover!) |
| 8 | **Marcar Pendente** | Flag email (V2) = Flagged **ou** categoria `Pendente` via HTTP |
| 9 | **Apply to each** anexos | |
| 9a | → **Create file** (SharePoint) | Nome: `@{formatDateTime(utcNow(),'yyyyMMdd-HHmmss')}_@{items('Apply_to_each')?['name']}`; Conteúdo: `base64ToBinary(items('Apply_to_each')?['contentBytes'])` |
| 9b | → **Update file properties** | Status, Ambiente, Situação = Pendente, RecebidoEm, EmailId, LinkEmail |
| 9c | → **Get file properties** | pega **Link to item** |
| 9d | → **Post adaptive card** (Teams) | destino conforme ambiente (PRD → área; DEV/HML → time). Card abaixo |
| 10 | **Scope de erro** (run after: has failed / timed out) | alerta para o time técnico com assunto e horário. Caso típico: alguém mexeu no e-mail antes do move |

### Card (exemplo)
```json
{
  "type": "AdaptiveCard",
  "version": "1.4",
  "body": [
    { "type": "TextBlock", "text": "Novo arquivo — Status @{outputs('status')} (@{outputs('ambiente')})", "weight": "Bolder", "size": "Medium" },
    { "type": "TextBlock", "text": "@{items('Apply_to_each')?['name']}", "wrap": true }
  ],
  "actions": [
    { "type": "Action.OpenUrl", "title": "Abrir e-mail",   "url": "@{variables('emailLink')}" },
    { "type": "Action.OpenUrl", "title": "Abrir arquivo", "url": "<Link to item do Get file properties>" }
  ]
}
```

Observações:
- Usar **Link to item**, nunca "Create sharing link" (não ampliar acesso).
- Retry policy nas ações do Teams (throttling com volume alto).
- Não deixar o paralelismo do trigger no máximo.

## 6. Fluxo 2 — Botão "Concluir análise"

| # | Ação | Configuração |
|---|---|---|
| 1 | **For a selected file** (SharePoint) | Biblioteca "Arquivos para correção"; input opcional: Observação (texto) |
| 2 | **Get file properties** | pega EmailId, Situação |
| 3 | **Condition** Situação já é Corrigido? | se sim, encerra (idempotência) |
| 4 | **Update file properties** | Situação = Corrigido; ConcluidoPor = usuário que disparou; ConcluidoEm = `utcNow()`; Observação |
| 5 | **Marcar e-mail como tratado** | Flag email (V2) = Complete **ou** categoria `Tratado` via HTTP, usando `EmailId` |
| 6 | (opcional) **Mark as read** | |
| 7 | (opcional) **Post no Teams** | "✅ <arquivo> tratado por <pessoa>" |
| 8 | **Scope de erro** | alerta (ex.: e-mail não encontrado) |

Uso pela área: selecionar arquivo → **Automatizar** → **Concluir análise**.

### Alternativa (sem botão)
Trigger **When an item or a file is modified** + trigger condition:
`@equals(triggerOutputs()?['body/Situacao/Value'], 'Corrigido')`
Sem trigger condition = loop/execuções à toa. O botão é preferível (evita conclusão acidental e grava quem/quando).

## 7. Fase 2 — Devolução do arquivo (se confirmada)

Outro botão **"Devolver arquivo"** (For a selected file):
1. Get file content.
2. Destino:
   - **Responder o e-mail original** com o anexo corrigido (mais simples; usa EmailId), ou
   - **API Gateway + Lambda** via HTTP (não há conector nativo de S3).
3. Situação = Devolvido, com quem/quando.

Antes de construir: levantar com a área **quanto** volta e **para onde**. Sugestão: coluna "Precisa devolver?" por algumas semanas.

## 8. Melhorias futuras

- **Resumo diário/horário** no Teams (Adaptive Card com contagem por status + botão "Ver pendentes") em vez de um card por arquivo, se o volume incomodar.
- Post individual só para status que exigem ação.
- Environment variables (Solution) no lugar de valores fixos.
- Conta de serviço em vez de conta pessoal para rodar os fluxos.
- Médio prazo: Lambda publicar evento estruturado (SNS/EventBridge) em vez de depender de parse de assunto de e-mail.

## 9. Cuidados

- **Dados sensíveis:** validar com segurança/compliance se os anexos podem ficar no SharePoint, classificação e acesso.
- O **ID do e-mail muda ao mover** → sempre usar ID/link da saída do Move.
- Botão "Abrir e-mail" depende de acesso à caixa (caixa compartilhada).
- Categorias precisam existir na caixa para terem cor.
- Limite de 5.000 itens por view → views filtradas + colunas indexadas + rotina de arquivamento.

## 10. Plano de teste (DEV)

1. Fluxo 1 até move + marcação: e-mail na pasta certa e marcado como pendente.
2. SharePoint: arquivo criado, colunas preenchidas.
3. Card: os dois botões abrem certo **depois** do move.
4. Mexer manualmente num e-mail antes do move → alerta de erro chega.
5. Fluxo 2: Concluir → coluna Corrigido + quem/quando + e-mail como tratado.
6. Rodar Concluir 2× no mesmo arquivo → nada quebra (idempotente).
7. Assunto fora do padrão → vai para `_NAO_CLASSIFICADOS`.
8. Validar com a área numa biblioteca de teste antes de PRD.
