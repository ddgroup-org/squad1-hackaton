# Documentação da Implementação — Org Cromata

Resumo de tudo que foi construído na org, com base no histórico real de commits.

## Lead
- **Campos**: Produto_Interesse__c, Perfil_Confirmado__c, Aceite_Experimentacao__c, Observacoes_Qualificacao__c, Fornecedor_Atual__c (texto), CNPJ__c, Frente_Atuacao__c, Motivo_Perda_Lead__c, Produto_Atual__c, Produtos_Interesse__c, Razao_Social__c, Area_Empresa__c.
- **Processo/Path**: Business Process `Cromatta_Lead_Process` (Prospecção → Contato → Visita → Reunião → Qualificado/Desqualificado). Record Type `Cromatta` ativo (o `Master` foi descontinuado). Path Assistant `Lead_Cromatta`.
- **Validation Rules**: exige Frente de Atuação + Produtos de Interesse para marcar "Qualificado"; exige Motivo da Perda para marcar "Desqualificado".
- **Uso**: time comercial qualifica o lead pelo path, preenchendo produto/frente de interesse; ao converter, dados vão para Account/Opportunity/Contact.

## Account
- **Campos**: Frente_Atuacao__c, Produto_Atual__c, Produto_Interesse__c, Data_Ultima_Compra__c, CNPJ__c, Razao_Social__c, Inatividade_60_Dias__c (mantido por flow, alimenta relatório de risco de carteira).
- **Validation Rule**: exige CNPJ e Razão Social em todo save (sem trava só na criação).
- **Uso**: recebe dados do Lead na conversão; acompanha inatividade de compra do cliente.

## Contact
- **Campo**: Area_Empresa__c.
- **Validation Rule**: exige Nome, E-mail, Telefone/Celular e Área na Empresa em todo save.

## Opportunity
- **Campos**: Caminho_Negocio__c, Frente_Negocio__c, Motivo_Perda__c, Preco_Aprovado_Dia__c, Produto_Atual__c, Produtos_Interesse__c, Status_Aprovacao_Margem__c (picklist), Frente_Atuacao__c, Produto_Interesse__c, Requer_Aprovacao_Desconto__c.
- **Record Types/Processos**: `Consolidado` (Cotação → Validação de Preço/Margem → Proposal/Quote → Ganho/Perdido) e `Experimentacao` (Qualificação → Desenvolvimento/Amostra → Envio/Teste → Aprovação de Preço → Proposal/Quote → Ganho/Perdido).
- **Aprovação de desconto**: Approval Process `Aprovacao_Desconto_Comercial` (aprovador fixo, a substituir por aprovador real no futuro). Flow `Opportunity_Submeter_Aprovacao_Comercial` submete automaticamente quando `Requer_Aprovacao_Desconto__c=true`. Subflow `Opportunity_Recalcular_Flag_Desconto` recalcula essa flag olhando os itens de linha.
- **Validation Rule** `Desconto_Sem_Aprovacao`: bloqueia avançar StageName para Proposal/Quote ou Closed Won sem aprovação — corrigida para só disparar quando o StageName realmente muda (bug inicial travava qualquer save).

## OpportunityLineItem
- **Campos**: Preco_Tabela__c (fórmula do Pricebook), Preco_Vendido__c (fórmula do UnitPrice), Tem_Desconto__c (fórmula: vendido < tabela).
- **Validation Rule** `Preco_Produto_Expirado`: bloqueia incluir/editar item se o produto não tiver preço técnico aprovado no dia.
- **Flows**: `OLI_Manter_Flag_Desconto` (create/update) e `OLI_Manter_Flag_Desconto_Delete` (before delete) mantêm a flag de desconto na Opportunity.

## Product2
- **Campos**: Preco_m3__c, Status_Aprovacao_Produto__c, Data_Ultima_Aprovacao__c, Motivo_Rejeicao__c.
- **Approval Process** `Aprovacao_Preco_Produto` com aprovador fixo.
- **Flows**: `Product2_Submeter_Aprovacao` (submete quando o preço muda), `Product2_Registrar_Aprovacao` (grava data/hora ao aprovar), `Product2_Sincronizar_PricebookEntry` (atualiza preço em todos os PricebookEntry ativos ao aprovar).
- **Ajuste feito**: existia um flow agendado diário (`Product2_Submissao_Diaria_Preco_Expirado`) para resubmeter produtos com preço vencido — foi **removido a pedido** por limitação do Approval Process, e trocado por submissão manual via botão "Submit for Approval" no layout.

## Amostra__c (objeto novo)
- Master-Detail com Opportunity, lookup com Account e com o Químico Responsável (User).
- **Campos**: Status__c (Solicitada → Produção → Enviada → Teste → Aprovada/Reprovada), Data_Envio__c, Data_Limite_Producao__c, Qtd_Reformulacoes__c, Causa_Reprovacao__c, Qtd_Casos__c (contador mantido por flow).
- **Flows**:
  - `Amostra_Acompanhamento_Envio`: agenda cobrança automática 10 dias úteis após o envio, cria Task para o vendedor e reagenda enquanto a amostra ficar "Enviada"/"Em Teste".
  - `Amostra_Limite_Reformulacoes`: com 2+ reformulações, cria Task de alta prioridade para o vendedor e notifica o admin do sistema.
  - `Amostra_Recalcular_Qtd_Casos`: subflow que soma os Cases vinculados.

## Case (integração com Amostra)
- **Campos**: Amostra__c (lookup), Causa_Tecnica__c, Quimico_Responsavel__c.
- **Flows** `Case_Manter_Contador_Amostra` / `..._Delete`: mantêm o contador de casos na Amostra ao vincular/desvincular/excluir um Case — **por decisão de design, nunca alteram o Status da Amostra**.
- Layout do Case com Activity Timeline exibindo e-mails.

## Conversão de Lead (LeadConvertSettings)
- Lead → Account: Frente_Atuacao__c, Produto_Atual__c, CNPJ__c, Razao_Social__c.
- Lead → Opportunity: Frente_Atuacao__c, Produto_Interesse__c.
- Lead → Contact: Area_Empresa__c.
- Campos como Motivo_Perda_Lead__c e Observações não são mapeados na conversão (ficam só no Lead).

## Pontos de atenção já identificados
- `Opportunity.Frente_Negocio__c` só tem o valor "A Definir" — placeholder não finalizado.
- `Opportunity.Preco_Aprovado_Dia__c` não é usado por nenhuma automação ainda.
- Grupo/Papel "Aprovadores Cromata" foram criados mas os Approval Processes usam um usuário fixo como aprovador (Queue/Public Group não são suportados como approver nesses objetos) — trocar quando existir o usuário real.
- Validation Rules de Account/Contact (CNPJ, Razão Social, Área na Empresa) disparam em qualquer save, sem `ISCHANGED` — diferente do padrão usado depois na Opportunity.

---

## Como usamos o Claude neste projeto

O Claude foi usado como par de desenvolvimento durante toda a construção: da modelagem inicial dos campos de qualificação do Lead até a lógica mais complexa (aprovação de preço em dois níveis — produto e desconto comercial — e o objeto Amostra__c com automações de acompanhamento).

**Na prática:**
- Cada funcionalidade foi feita em branch própria, com deploy para a org **antes** de cada commit, validando o resultado real antes de registrar no git.
- Regras de negócio ambíguas (ex.: quando a trava de desconto deveria bloquear o save) foram ajustadas em ciclos curtos: implementar → testar na org → corrigir o gatilho exato (ISCHANGED) quando o comportamento não era o esperado.
- Limitações da plataforma (Approval Process não aceita Queue/Group como aprovador nesses objetos, nem critério de entrada por tempo) foram descobertas e contornadas junto com o Claude, trocando abordagem no mesmo dia (ex.: flow agendado → submissão manual).
- O Claude ajudou a manter consistência entre objetos relacionados (Lead/Account/Opportunity/Contact, Case/Amostra) e a documentar, via mensagens de commit, o *porquê* de cada decisão — o que tornou possível reconstruir esta documentação inteira a partir do histórico do git.

**Resultado prático**: o ritmo de entrega foi rápido para o volume de automação criado (14 flows, 2 approval processes, 1 objeto novo, dezenas de campos e validation rules em poucas semanas), com a vantagem de que cada decisão de negócio ficou registrada e é rastreável commit a commit.
