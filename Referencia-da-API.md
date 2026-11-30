# Referência da API

> Gerada a partir do código (rotas registradas no FastAPI e `/openapi.json`) em 29/11/2026. **170 operações** (método + caminho): 167 em `/api/v1` e 3 na raiz. A documentação interativa do próprio backend fica em `http://<servidor>:8000/docs` (Swagger) e `/redoc`. Para autenticação e conceitos, veja [Autenticação e conceitos](Autenticacao-e-conceitos).

## Sumário

- [Autenticação e usuários](#autenticação-e-usuários) — 16
- [Clientes](#clientes) — 19
- [Produtos, estoque, reabastecimento e baixas](#produtos-estoque-reabastecimento-e-baixas) — 26
- [Produtos com sabores](#produtos-com-sabores) — 3
- [Vendas](#vendas) — 9
- [Vendas avulsas](#vendas-avulsas) — 4
- [Dashboard](#dashboard) — 8
- [Analytics](#analytics) — 11
- [Relatórios do evento](#relatórios-do-evento) — 18
- [Relatórios de vendas (arquivo)](#relatórios-de-vendas-arquivo) — 2
- [Exportações](#exportações) — 2
- [Auditoria](#auditoria) — 14
- [Eventos, semanas e quartos](#eventos-semanas-e-quartos) — 12
- [Configurações (rede e aparência)](#configurações-rede-e-aparência) — 4
- [Pessoas (mesma pessoa em vários eventos)](#pessoas-mesma-pessoa-em-vários-eventos) — 3
- [Pix](#pix) — 7
- [Backup](#backup) — 9
- [Raiz e saúde](#raiz-e-saúde) — 3
- [Schemas (corpos e respostas)](#schemas-corpos-e-respostas)


## Autenticação e usuários

Login, usuário logado e gestão de perfis (aba **Configurações > Perfis**).

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Admin | Corpo JSON: `SystemUserCreate` | `SystemUserResponse` | Cria um usuário do sistema (padrão: `operador`). Com `is_global=false` o perfil fica preso ao evento ativo; com `true` entra em qualquer evento. 400 se o username já existe. |
| `POST` | `/api/v1/auth/token` | **Público** | Formulário: `username`\*, `password`\* | `Token` | Login. Recebe `username` e `password` como formulário (`application/x-www-form-urlencoded`), cria uma sessão no servidor e devolve o token JWT. 401 se usuário/senha errados, 400 se o usuário está desativado, 403 se o perfil pertence a um evento que não é o ativo. |
| `GET` | `/api/v1/auth/me` | Logado | — | `SystemUserResponse` | Dados do usuário logado. É a chamada que o front usa para validar o token ao abrir a página. |
| `PUT` | `/api/v1/auth/me/password` | Logado | Corpo JSON: `PasswordChange` | `SystemUserResponse` | Troca a própria senha (exige a senha atual). |
| `PUT` | `/api/v1/auth/me/tutorial` | Logado | Corpo JSON: `TutorialStatusUpdate` | `SystemUserResponse` | Grava se o usuário logado já viu o tutorial de primeiro acesso. `pendente` limpa o campo (`tutorial_status` volta a `null`) e o tutorial abre sozinho no próximo acesso. |
| `GET` | `/api/v1/auth/users` | Logado | — | lista de `SystemUserResponse` | Lista os usuários visíveis no evento ativo (os do evento + os globais). |
| `GET` | `/api/v1/auth/users/username-check` | Admin | Query: `username`\* (texto) | `UsernameCheckResponse` | Antes de criar um perfil, diz se o nome está `livre`, `duplicado` (ativo neste evento ou global) ou `existe` (conta de outro evento ou desativada, com os dados dela e uma sugestão de nome livre). |
| `POST` | `/api/v1/auth/users/{user_id}/religar` | Admin | Corpo JSON: `RelinkRequest` | `SystemUserResponse` | Religa ao evento ativo, e reativa, um perfil que já existe. A senha só muda se `new_password` for enviada. Perfil global continua global. 400 se for o próprio perfil ou se não houver evento ativo. |
| `DELETE` | `/api/v1/auth/users/{user_id}` | Admin | — | `{message}` | **Desativa** o usuário (soft delete: `is_active=false`). Não apaga o registro. Não é possível desativar a si mesmo. |
| `PUT` | `/api/v1/auth/users/{user_id}/activate` | Admin | — | `{message}` | Reativa um usuário desativado. |
| `PUT` | `/api/v1/auth/users/{user_id}/role` | Admin | Corpo JSON: `RoleChange` | JSON | Muda o papel (`admin` ou `operador`). Não é possível mudar o próprio papel. |
| `PUT` | `/api/v1/auth/users/{user_id}/nome` | Admin | Corpo JSON: `NomeCompletoChange` | `SystemUserResponse` | Define o nome completo de um perfil (vazio apaga). Grava auditoria. |
| `PUT` | `/api/v1/auth/users/{user_id}/global` | Admin | Corpo JSON: `GlobalChange` | JSON | Torna o perfil global (todos os eventos) ou o prende ao evento ativo. Não é possível tirar o acesso global do próprio perfil. |
| `PUT` | `/api/v1/auth/users/{user_id}/password` | Admin | Corpo JSON: `AdminPasswordChange` | `{message}` | Admin define uma nova senha para outro usuário. |
| `GET` | `/api/v1/auth/users/{user_id}/history` | Admin | Query: `limit` (int, padrão 50) | JSON | Histórico de auditoria do usuário (criação, ativação/desativação, troca de papel e de senha). |
| `GET` | `/api/v1/auth/admin/recent-activity` | Admin | Query: `limit` (int, padrão 100) | JSON | Atividade recente do sistema, de todas as entidades. |

## Clientes

Cadastro, saldo, históricos e importação de clientes. Sempre no evento ativo.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/customers` | Logado | Corpo JSON: `CustomerCreate` | `CustomerResponse` | Cadastra um cliente no evento ativo. A semana é sempre a semana atual do evento. Apelido (`nickname`) é único por evento (409 se repetido). `pessoa_id` liga o cadastro à mesma pessoa de outro evento. |
| `GET` | `/api/v1/customers` | **Público** | Query: `skip` (int, padrão 0), `limit` (int), `nome` (texto), `nickname` (texto), `tipo` (acampante/equipe), `customer_id` (int), `is_active` (bool), `semana` (int), `current_week_only` (bool, padrão false), `semana_presente` (int) | lista de `CustomerResponse` | Lista clientes do evento ativo, com filtros. |
| `GET` | `/api/v1/customers/{customer_id}` | Logado | — | `CustomerResponse` | Um cliente pelo id. |
| `PUT` | `/api/v1/customers/{customer_id}` | Logado | Corpo JSON: `CustomerUpdate` | `CustomerResponse` | Atualiza o cadastro (nome, apelido, quarto, tipo, pais, contato, semana, ativo). |
| `DELETE` | `/api/v1/customers/{customer_id}` | Logado | — | `{message}` | **Desativa** o cliente (soft delete). 400 se já estiver desativado. |
| `POST` | `/api/v1/customers/{customer_id}/balance` | Logado | Corpo JSON: `BalanceOperation` | `BalanceOperationResponse` | Crédito (`credit`) ou débito (`debit`) manual no saldo. Débito respeita a regra de saldo negativo (só equipe, ou qualquer cliente em evento do tipo `generico`). |
| `GET` | `/api/v1/customers/{customer_id}/balance-history` | Logado | — | `BalanceHistoryResponse` | Extrato das movimentações de saldo do cliente. |
| `GET` | `/api/v1/customers/{customer_id}/sales-summary` | Logado | — | `CustomerSalesSummary` | Resumo: saldo atual, total creditado, nº de vendas, total gasto e gasto médio. |
| `GET` | `/api/v1/customers/{customer_id}/purchases` | Logado | Query: `limit` (int, padrão 1000) | `CustomerPurchaseHistory` | Compras do cliente, com itens e observação de cada venda. |
| `PATCH` | `/api/v1/customers/{customer_id}/activate` | Logado | — | `CustomerResponse` | Reativa um cliente desativado. |
| `GET` | `/api/v1/customers/template/download` | Logado | — | arquivo .xlsx | Planilha modelo para importação de clientes (abas ACAMPANTES e EQUIPE; em evento genérico, um modelo simplificado). |
| `POST` | `/api/v1/customers/import/preview` | Logado | Multipart: `file`\* (arquivo) | JSON | Confere a planilha antes de importar: para cada linha diz se a pessoa é nova, igual/parecida com alguém de outro evento, ou se será ignorada (apelido repetido, já está no evento). |
| `POST` | `/api/v1/customers/import` | Logado | Multipart: `file`\* (arquivo), `vinculos` | JSON com criados/ignorados e o id do lote | Importa clientes em massa da planilha (`file`). `vinculos` (JSON em texto) traz as escolhas feitas na conferência. |
| `GET` | `/api/v1/customers/import/batches` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 50), `include_rolled_back` (bool, padrão true) | JSON | Lotes de importação de clientes já feitos. |
| `GET` | `/api/v1/customers/import/batches/{batch_id}` | Logado | — | JSON | Detalhe de um lote de importação (clientes criados). |
| `DELETE` | `/api/v1/customers/import/batches/{batch_id}` | Logado | — | JSON | Desfaz um lote de importação, apagando os clientes criados por ele (400 se algum já tem movimentação ou se o lote já foi revertido). |
| `GET` | `/api/v1/customers/stats/negative-balance` | Logado | — | lista de `CustomerResponse` | Clientes com saldo negativo. |
| `GET` | `/api/v1/customers/stats/by-type` | Logado | — | JSON | Contagem e saldos por tipo de cliente (acampante / equipe). |
| `GET` | `/api/v1/customers/{customer_id}/history` | Logado | Query: `limit` (int, padrão 50) | JSON | Histórico de auditoria do cadastro do cliente. |

## Produtos, estoque, reabastecimento e baixas

Cadastro de produtos, desativar/reativar, reposição, contagem, baixas e importação.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/produtos` | Logado | Corpo JSON: `ProdutoCreate` | `ProdutoResponse` | Cria um produto simples (nome, preço, estoque inicial, estoque mínimo). |
| `POST` | `/api/v1/produtos/contagem` | Logado | Corpo JSON: `ContagemCreate` | `ContagemResponse` | Registra a contagem física de vários produtos de uma vez (`modo`: `atual` ajusta o estoque de agora; `inicial` informa o estoque inicial) e marca os produtos como contados. |
| `POST` | `/api/v1/produtos/baixa` | Logado | Corpo JSON: `BaixaCreate` | `BaixaOut` | Baixa de estoque: retira unidades perdidas (amassado, aberto, vencido, quebrado, outro) guardando o motivo e a descrição. |
| `GET` | `/api/v1/produtos/baixa` | Logado | Query: `produto_id` (int), `limit` (int, padrão 100) | lista de `BaixaOut` | Histórico de baixas do evento. |
| `GET` | `/api/v1/produtos/contagem` | Logado | Query: `produto_id` (int), `limit` (int, padrão 100) | lista de `ContagemOut` | Histórico de contagens (esperado, contado e diferença). |
| `POST` | `/api/v1/produtos/estoque-nao-contado` | Logado | Corpo JSON: `EstoqueNaoContadoUpdate` | JSON | Marca ou desmarca produtos como "estoque não contado" (vendem sem validar estoque e podem ficar negativos). |
| `GET` | `/api/v1/produtos` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 100), `search` (texto), `low_stock` (bool), `active_only` (bool, padrão true) | lista de `ProdutoResponse` | Lista produtos do evento ativo. Por padrão só os ativos (`active_only=true`); com `active_only=false` vêm também os desativados. |
| `GET` | `/api/v1/produtos/{produto_id}` | Logado | — | `ProdutoResponse` | Um produto pelo id. |
| `PUT` | `/api/v1/produtos/{produto_id}` | Logado | Corpo JSON: `ProdutoUpdate` | `ProdutoResponse` | Atualiza nome, preço, estoque, estoque mínimo, sabor e se o estoque é contado. Mudança de preço fica registrada na auditoria. |
| `DELETE` | `/api/v1/produtos/{produto_id}` | Logado | — | `{message}` | **Desativa** o produto (soft delete: `is_active=false`). O produto some das vendas mas o histórico é mantido. |
| `POST` | `/api/v1/produtos/{produto_id}/activate` | Logado | — | `{message}` | Reativa um produto desativado. |
| `POST` | `/api/v1/produtos/{produto_id}/restock` | Logado | Corpo JSON: `RestockCreate` | `RestockResponse` | Reabastece: soma `quantity` ao estoque e registra a reposição. |
| `GET` | `/api/v1/produtos/restock/history` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 100), `produto_id` (int), `created_by_id` (int), `date_from` (texto), `date_to` (texto), `order_by` (texto, padrão created_at_desc) | JSON paginado | Histórico de reposições de todos os produtos, com filtros por produto, usuário e data. |
| `GET` | `/api/v1/produtos/{produto_id}/restock-history` | Logado | — | `RestockHistoryResponse` | Reposições de um produto. |
| `GET` | `/api/v1/produtos/{produto_id}/sales-stats` | Logado | — | `ProdutoSalesStats` | Vendas do produto: nº de vendas, quantidade vendida e receita. |
| `GET` | `/api/v1/produtos/stats/low-stock` | Logado | Query: `threshold` (int) | lista de `ProdutoResponse` | Produtos com estoque no mínimo ou abaixo (ou abaixo de `threshold`). |
| `GET` | `/api/v1/produtos/stats/summary` | Logado | — | JSON | Resumo geral: totais de produtos, estoque e valor em estoque. |
| `GET` | `/api/v1/produtos/template/download` | Logado | — | arquivo .xlsx | Planilha modelo para importar produtos (com coluna Sabor). |
| `GET` | `/api/v1/produtos/restock/template/download` | Logado | — | arquivo .xlsx | Planilha modelo para reabastecimento em massa. |
| `POST` | `/api/v1/produtos/import` | Logado | Multipart: `file`\* (arquivo) | JSON com criados/erros e o id do lote | Importa produtos da planilha. Linhas com Sabor criam um produto por sabor ("<produto> - <sabor>"). |
| `POST` | `/api/v1/produtos/restock/import` | Logado | Multipart: `file`\* (arquivo) | JSON | Reabastecimento em massa pela planilha. |
| `GET` | `/api/v1/produtos/import/batches` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 50), `include_rolled_back` (bool, padrão true) | JSON | Lotes de importação de produtos. |
| `GET` | `/api/v1/produtos/import/batches/{batch_id}` | Logado | — | JSON | Detalhe de um lote de importação de produtos. |
| `DELETE` | `/api/v1/produtos/import/batches/{batch_id}` | Logado | — | JSON | Desfaz um lote de importação, apagando os produtos criados por ele. |
| `GET` | `/api/v1/produtos/{produto_id}/history` | Logado | Query: `limit` (int, padrão 50) | JSON | Histórico de auditoria do produto. |
| `GET` | `/api/v1/produtos/{produto_id}/price-history` | Logado | — | JSON | Só as mudanças de preço do produto. |

## Produtos com sabores

Um "grupo" é um produto com vários sabores; cada sabor é um produto com estoque próprio.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/produto-grupos` | Logado | Corpo JSON: `ProdutoGrupoCreate` | `ProdutoGrupoResponse` | Cria um produto com sabores: um produto (com estoque próprio) para cada sabor, todos com o mesmo preço. |
| `POST` | `/api/v1/produto-grupos/{grupo_id}/variantes` | Logado | Corpo JSON: `VarianteAdd` | `ProdutoGrupoResponse` | Adiciona um sabor a um produto que já tem sabores. |
| `PUT` | `/api/v1/produto-grupos/{grupo_id}` | Logado | Corpo JSON: `ProdutoGrupoUpdate` | `ProdutoGrupoResponse` | Renomeia o grupo e/ou muda preço e estoque mínimo de todos os sabores. |

## Vendas

Vendas para clientes cadastrados (debita do saldo).

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/sales/` | Logado | Corpo JSON: `SaleCreate` | `SaleResponse` | Registra uma venda para um cliente: valida cliente e produtos ativos, estoque (se contado) e saldo; debita o saldo, baixa o estoque e grava a `observacao` (opcional, texto livre). O preço usado é sempre o do cadastro do produto. |
| `GET` | `/api/v1/sales/history` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 100) | JSON paginado | Histórico unificado da tela de Vendas: vendas de clientes + avulsas, das mais recentes para as mais antigas. |
| `GET` | `/api/v1/sales/history/summary` | Logado | — | JSON | Totais do histórico (quantidade, valor ativo, canceladas) calculados no banco. |
| `GET` | `/api/v1/sales/` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 100), `customer_id` (int), `include_cancelled` (bool, padrão false) | lista de `SaleResponse` | Lista vendas de clientes (não inclui avulsas). Canceladas só com `include_cancelled=true`. |
| `GET` | `/api/v1/sales/report/summary` | Logado | Query: `date_from` (data), `date_to` (data), `customer_id` (int), `produto_id` (int), `created_by_id` (int), `min_amount` (núm), `max_amount` (núm), `search` (texto), `include_cancelled` (bool, padrão false), `include_guest` (bool, padrão true), `skip` (int, padrão 0), `limit` (int, padrão 100), `order_by` (texto, padrão created_at_desc) | JSON | Relatório de vendas com filtros (período, cliente, produto, vendedor, faixa de valor, busca) e totais. |
| `GET` | `/api/v1/sales/stats/today` | Logado | — | JSON | Totais de hoje (vendas + avulsas, sem canceladas). |
| `GET` | `/api/v1/sales/customer/{customer_id}/history` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 50), `include_cancelled` (bool, padrão false) | JSON | Vendas de um cliente, paginadas. |
| `GET` | `/api/v1/sales/{sale_id}` | Logado | — | `SaleResponse` | Uma venda pelo id, com itens e observação. |
| `DELETE` | `/api/v1/sales/{sale_id}` | Logado | Corpo JSON: `SaleCancellation` | JSON | **Cancela** a venda (não apaga): devolve o estoque e o saldo do cliente e grava o motivo (`reason`, no corpo). |

## Vendas avulsas

Vendas sem cadastro, pagas na hora (dinheiro ou Pix).

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/guest-sales/` | Logado | Corpo JSON: `GuestSaleCreate` | `GuestSaleResponse` | Venda avulsa: sem cliente cadastrado, paga na hora. `guest_name` e `observacao` são opcionais; `valor_pago` permite calcular o troco. |
| `GET` | `/api/v1/guest-sales/` | Logado | Query: `skip` (int, padrão 0), `limit` (int, padrão 50), `date_from` (data), `date_to` (data), `guest_name` (texto), `created_by_id` (int), `include_cancelled` (bool, padrão false) | lista de `GuestSaleResponse` | Lista vendas avulsas, com filtros. |
| `GET` | `/api/v1/guest-sales/{sale_id}` | Logado | — | `GuestSaleResponse` | Uma venda avulsa pelo id. |
| `POST` | `/api/v1/guest-sales/{sale_id}/cancel` | Logado | Corpo JSON: `GuestSaleCancellation` | JSON | Cancela a venda avulsa (devolve o estoque) com motivo. |

## Dashboard

Números da tela inicial.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/dashboard/stats` | Logado | — | `DashboardStats` | Números dos cartões do Dashboard: clientes, equipe, produtos, estoque baixo, vendas de hoje, saldos. |
| `GET` | `/api/v1/dashboard/recent-sales` | Logado | Query: `limit` (int, padrão 10) | lista de `RecentSale` | Últimas vendas de clientes. |
| `GET` | `/api/v1/dashboard/low-stock` | Logado | Query: `threshold` (int) | lista de `LowStockProduto` | Produtos com estoque baixo. |
| `GET` | `/api/v1/dashboard/negative-balance` | Logado | — | lista de `CustomerNegativeBalance` | Clientes com saldo negativo. |
| `GET` | `/api/v1/dashboard/top-sellers` | Logado | Query: `period_days` (int, padrão 30), `limit` (int, padrão 5) | lista de `TopSeller` | Usuários que mais venderam no período. |
| `GET` | `/api/v1/dashboard/sales-chart` | Logado | Query: `days` (int, padrão 7) | JSON | Série diária de vendas para gráfico. |
| `GET` | `/api/v1/dashboard/top-products` | Logado | Query: `period_days` (int, padrão 30), `limit` (int, padrão 10) | lista de `TopProduct` | Produtos mais vendidos no período. |
| `GET` | `/api/v1/dashboard/financial-summary` | Logado | — | JSON | Resumo financeiro (créditos, vendas, saldos). |

## Analytics

Métricas agregadas (financeiro, produtos, operação, clientes).

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/analytics/financial/overview` | Logado | Query: `date_from` (data), `date_to` (data) | `FinancialOverview` | Faturamento, nº de vendas e ticket médio do período (vendas + avulsas). |
| `GET` | `/api/v1/analytics/financial/daily` | Logado | Query: `days` (int, padrão 7) | lista de `DailyFinancial` | Faturamento dia a dia. |
| `GET` | `/api/v1/analytics/products/top-sellers` | Logado | Query: `limit` (int, padrão 10), `days` (int) | lista de `TopSellingProduct` | Produtos mais vendidos por quantidade. |
| `GET` | `/api/v1/analytics/operations/hourly-sales` | Logado | Query: `target_date` (data) | lista de `HourlySales` | Vendas por hora do dia (horários de pico). |
| `GET` | `/api/v1/analytics/operations/by-operator` | Logado | Query: `days` (int) | lista de `OperatorStats` | Vendas por operador. |
| `GET` | `/api/v1/analytics/operations/cancellation-rate` | Logado | Query: `days` (int, padrão 30) | JSON | Percentual de vendas canceladas. |
| `GET` | `/api/v1/analytics/inventory/low-stock` | Logado | — | lista de `LowStockProduct` | Estoque baixo com estimativa de dias até acabar. |
| `GET` | `/api/v1/analytics/customers/top-buyers` | Logado | Query: `limit` (int, padrão 10), `days` (int) | lista de `TopBuyer` | Clientes que mais gastaram. |
| `GET` | `/api/v1/analytics/customers/debt-list` | Logado | — | lista de `CustomerDebt` | Clientes com saldo negativo, do maior devedor para o menor. |
| `GET` | `/api/v1/analytics/customers/by-room` | Logado | Query: `days` (int) | lista de `RoomStats` | Gastos agregados por quarto. |
| `GET` | `/api/v1/analytics/dashboard/complete` | Logado | — | `CompleteDashboard` | Principais métricas em uma chamada só. |

## Relatórios do evento

Tela **Relatórios**. Todas aceitam `evento_id` (vazio = evento ativo), então servem também para eventos anteriores. As de usuários são só para admin.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/relatorios/eventos` | Logado | — | JSON | Lista os eventos disponíveis para relatório (ativo e anteriores). |
| `GET` | `/api/v1/relatorios/evento/resumo` | Logado | Query: `evento_id` (int) | JSON | Balanço do evento: total creditado, vendido a clientes, vendas avulsas, débitos manuais, estornos, saldo restante, saldo negativo, Pix confirmado, ticket médio e vendas por dia/semana. |
| `GET` | `/api/v1/relatorios/evento/pdf` | Logado | Query: `evento_id` (int) | arquivo .pdf | Balanço do evento em PDF. |
| `GET` | `/api/v1/relatorios/evento/excel` | Logado | Query: `evento_id` (int) | arquivo .xlsx | Balanço do evento em Excel. |
| `GET` | `/api/v1/relatorios/clientes` | Logado | Query: `evento_id` (int) | JSON | Lista de clientes do evento com saldo, total creditado e total gasto. |
| `GET` | `/api/v1/relatorios/clientes/pdf` | Logado | Query: `evento_id` (int), `ids` (texto) | arquivo .pdf | PDF com o extrato de vários clientes (`ids` separados por vírgula; vazio = todos). |
| `GET` | `/api/v1/relatorios/clientes/saldos/pdf` | Logado | Query: `filtro`\* (positivo/negativo), `evento_id` (int) | arquivo .pdf | Clientes que ainda têm saldo (`positivo`) ou que estão devendo (`negativo`), em PDF. |
| `GET` | `/api/v1/relatorios/clientes/saldos/excel` | Logado | Query: `filtro`\* (positivo/negativo), `evento_id` (int) | arquivo .xlsx | Clientes que ainda têm saldo (`positivo`) ou que estão devendo (`negativo`), em Excel. |
| `GET` | `/api/v1/relatorios/cliente/{customer_id}` | Logado | Query: `evento_id` (int), `data_ini` (texto), `data_fim` (texto), `tipos` (texto), `incluir_itens` (bool, padrão true) | JSON | Extrato do cliente: créditos, débitos, compras (com itens se `incluir_itens`), filtrável por período e tipo de lançamento. |
| `GET` | `/api/v1/relatorios/cliente/{customer_id}/pdf` | Logado | Query: `evento_id` (int), `data_ini` (texto), `data_fim` (texto), `tipos` (texto), `incluir_itens` (bool, padrão true) | arquivo .pdf | Extrato do cliente em PDF. |
| `GET` | `/api/v1/relatorios/produtos` | Logado | Query: `evento_id` (int) | JSON | Produtos do evento com vendidos, faturamento, estoque, reposições e baixas. |
| `GET` | `/api/v1/relatorios/produto/{produto_id}` | Logado | Query: `evento_id` (int) | JSON | Detalhe de um produto: vendas, reposições, contagens e baixas. |
| `GET` | `/api/v1/relatorios/produto/{produto_id}/pdf` | Logado | Query: `evento_id` (int) | arquivo .pdf | Detalhe do produto em PDF. |
| `GET` | `/api/v1/relatorios/usuarios` | Admin | Query: `evento_id` (int) | JSON | Atividade dos usuários no evento (vendas, valores, cancelamentos, reposições). |
| `GET` | `/api/v1/relatorios/usuarios/rankings` | Admin | Query: `evento_id` (int) | JSON | Rankings de usuários (quem mais vendeu etc.). |
| `GET` | `/api/v1/relatorios/usuarios/pdf` | Admin | Query: `evento_id` (int) | arquivo .pdf | Atividade dos usuários em PDF. |
| `GET` | `/api/v1/relatorios/usuario/{usuario_id}` | Admin | Query: `evento_id` (int) | JSON | Detalhe da atividade de um usuário. |
| `GET` | `/api/v1/relatorios/usuario/{usuario_id}/pdf` | Admin | Query: `evento_id` (int) | arquivo .pdf | Atividade de um usuário em PDF. |

## Relatórios de vendas (arquivo)

Exportação completa de vendas.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/reports/excel` | Admin | Query: `include_cancelled` (bool, padrão false) | arquivo .xlsx | Relatório completo de vendas em Excel, com várias abas. |
| `GET` | `/api/v1/reports/pdf` | Admin | Query: `include_cancelled` (bool, padrão false) | arquivo .pdf | Relatório completo de vendas em PDF. |

## Exportações

Planilhas das listas de clientes e produtos.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/exports/customers` | Logado | Query: `order_by` (texto, padrão nome), `direction` (texto, padrão asc), `then_by` (texto), `then_direction` (texto, padrão asc) | arquivo .xlsx | Exporta a lista de clientes em Excel, com ordenação escolhida (botão Exportar da tela de Clientes). |
| `GET` | `/api/v1/exports/produtos` | Logado | Query: `order_by` (texto, padrão nome), `direction` (texto, padrão asc), `then_by` (texto), `then_direction` (texto, padrão asc) | arquivo .xlsx | Exporta a lista de produtos em Excel, com ordenação escolhida (botão Exportar da tela de Produtos). |

## Auditoria

Tela **Auditoria**. Operador só enxerga as próprias ações nos logs; admin enxerga tudo.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/audit/logs` | Logado | Query: `start_date` (data-hora), `end_date` (data-hora), `user_id` (int), `action` (texto), `entity_type` (texto), `entity_id` (int), `entity_name` (texto), `search` (texto), `limit` (int, padrão 100), `offset` (int, padrão 0) | `AuditLogsPagedResponse` | Busca nos logs de auditoria com filtros (período, usuário, ação, módulo, entidade, texto). Operador só enxerga as próprias ações; admin enxerga as de todos. |
| `GET` | `/api/v1/audit/customers/{customer_id}` | Logado | Query: `limit` (int, padrão 50) | lista de `CustomerAuditLogResponse` | Histórico de auditoria de um cliente. |
| `GET` | `/api/v1/audit/products/{produto_id}` | Logado | Query: `limit` (int, padrão 50) | lista de `ProductAuditLogResponse` | Histórico de auditoria de um produto. |
| `GET` | `/api/v1/audit/products/{produto_id}/price-changes` | Logado | — | lista de `ProductAuditLogResponse` | Só as mudanças de preço de um produto. |
| `GET` | `/api/v1/audit/users/{user_id}` | Admin | Query: `limit` (int, padrão 50) | lista de `SystemUserAuditLogResponse` | Histórico de auditoria de um usuário do sistema. |
| `GET` | `/api/v1/audit/recent-activity` | Logado | Query: `limit` (int, padrão 100) | `RecentActivityResponse` | Atividade recente, de todas as entidades. |
| `GET` | `/api/v1/audit/user-activity/{user_id}` | Logado | Query: `start_date` (data-hora), `end_date` (data-hora) | lista de `AuditLogResponse` | Tudo o que um usuário fez, por período. Operador só pode consultar o próprio id (403 para outro). |
| `GET` | `/api/v1/audit/stats/summary` | Admin | — | JSON | Estatísticas gerais dos logs de auditoria. |
| `GET` | `/api/v1/audit/logs/export` | Logado | Query: `start_date` (data-hora), `end_date` (data-hora), `user_id` (int), `action` (texto), `entity_type` (texto), `entity_id` (int), `entity_name` (texto), `search` (texto), `limit` (int, padrão 10000) | arquivo .csv | Exporta os logs filtrados em CSV. Mesma regra: operador só exporta as próprias ações. |
| `GET` | `/api/v1/audit/logs/export/json` | Logado | Query: `start_date` (data-hora), `end_date` (data-hora), `user_id` (int), `action` (texto), `entity_type` (texto), `entity_id` (int), `entity_name` (texto), `search` (texto), `limit` (int, padrão 10000) | arquivo .json | Exporta os logs filtrados em JSON. |
| `GET` | `/api/v1/audit/logs/export/excel` | Logado | Query: `start_date` (data-hora), `end_date` (data-hora), `user_id` (int), `action` (texto), `entity_type` (texto), `entity_id` (int), `entity_name` (texto), `search` (texto), `limit` (int, padrão 10000) | arquivo .xlsx | Exporta os logs filtrados em Excel (abas Logs e Estatísticas). |
| `GET` | `/api/v1/audit/logs/export/pdf` | Logado | Query: `start_date` (data-hora), `end_date` (data-hora), `user_id` (int), `action` (texto), `entity_type` (texto), `entity_id` (int), `entity_name` (texto), `search` (texto), `limit` (int, padrão 1000) | arquivo .pdf | Exporta os logs filtrados em PDF. |
| `GET` | `/api/v1/audit/sales/report` | Logado | Query: `date_from` (data), `date_to` (data), `customer_id` (int), `produto_id` (int), `created_by_id` (int), `min_amount` (núm), `max_amount` (núm), `search` (texto), `skip` (int, padrão 0), `limit` (int, padrão 100), `order_by` (texto, padrão created_at_desc) | JSON | Relatório de auditoria de vendas com filtros (aba Vendas da Auditoria). |
| `GET` | `/api/v1/audit/sales/export` | Logado | Query: `date_from` (data), `date_to` (data), `customer_id` (int), `produto_id` (int), `created_by_id` (int), `min_amount` (núm), `max_amount` (núm), `search` (texto), `order_by` (texto, padrão created_at_desc), `format` (texto, padrão csv), `detail_level` (texto, padrão summary) | arquivo .csv ou .json | Exporta o relatório de vendas em CSV ou JSON (`format`), resumido ou com itens (`detail_level`). |

## Eventos, semanas e quartos

Aba **Configurações > Evento**.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/event-config/` | Logado | Corpo JSON: `EventConfigCreate` | `EventConfigResponse` | Cria um evento e já o torna o ativo (desativa os outros). Nasce com os quartos informados por semana e com os clientes padrão da equipe. |
| `GET` | `/api/v1/event-config/` | Logado | Query: `include_inactive` (bool, padrão true), `skip` (int, padrão 0), `limit` (int, padrão 100) | lista de `EventConfigSummary` | Lista todos os eventos (ativo e inativos). |
| `GET` | `/api/v1/event-config/current` | Logado | — | `EventConfigResponse` | O evento ativo, com semanas e quartos. 404 se não houver nenhum (o front então libera só Configurações > Evento). |
| `GET` | `/api/v1/event-config/rooms/list` | Logado | Query: `semana` (int) | lista de texto | Nomes dos quartos ativos de uma semana do evento atual (usado no cadastro de clientes). |
| `PATCH` | `/api/v1/event-config/rooms/{room_id}` | Logado | Corpo JSON: `EventRoomUpdate` | `EventRoomResponse` | Renomeia/move/ativa/desativa um quarto. |
| `DELETE` | `/api/v1/event-config/rooms/{room_id}` | Logado | — | JSON | Remove um quarto. |
| `GET` | `/api/v1/event-config/{config_id}` | Logado | — | `EventConfigResponse` | Um evento pelo id. |
| `PATCH` | `/api/v1/event-config/{config_id}` | Logado | Corpo JSON: `EventConfigUpdate` | `EventConfigResponse` | Edita o evento: nome, tipo, nº de semanas, semana atual, nomes das semanas e `is_active` (ativar um evento desativa os demais). |
| `DELETE` | `/api/v1/event-config/{config_id}` | Logado | — | JSON | Exclui o evento. 409 se ele já tiver dados (clientes, produtos, vendas...). |
| `GET` | `/api/v1/event-config/{config_id}/rooms` | Logado | Query: `include_inactive` (bool, padrão false), `semana` (int) | lista de `EventRoomResponse` | Quartos do evento, opcionalmente de uma semana. |
| `POST` | `/api/v1/event-config/{config_id}/rooms` | Logado | Corpo JSON: `EventRoomCreate` | `EventRoomResponse` | Adiciona um quarto a uma semana do evento (nome único por semana). |
| `GET` | `/api/v1/event-config/{config_id}/semanas/resumo` | Logado | — | JSON | Quantos clientes ativos há em cada semana do evento. |

## Configurações (rede e aparência)

Abas **Rede** e **Aparência**.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/settings/network` | Logado | — | `NetworkSettings` | Endereço de acesso na rede local (nome `.local`, IP, porta do front) e se o anúncio mDNS está ativo. |
| `PUT` | `/api/v1/settings/network` | Logado | Corpo JSON: `NetworkSettingsUpdate` | `NetworkSettings` | Troca o nome de acesso na rede (ex.: `cantina` vira `http://cantina.local:8080`). |
| `GET` | `/api/v1/settings/branding` | **Público** | — | `BrandingSettings` | Logo, ícone e cores personalizadas. Público porque a tela de login também usa. |
| `PUT` | `/api/v1/settings/branding` | Admin | Corpo JSON: `BrandingSettings` | `BrandingSettings` | Salva logo/ícone (imagem em data URL, até 700 KB) e cores (`#RRGGBB`). |

## Pessoas (mesma pessoa em vários eventos)

Liga cadastros de eventos diferentes à mesma pessoa.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/pessoas/sugestoes` | Logado | Query: `nome`\* (texto), `nome_pai` (texto), `nome_mae` (texto), `limit` (int, padrão 3) | JSON | Pessoas de outros eventos com nome parecido, para ligar o cadastro novo à mesma pessoa. |
| `GET` | `/api/v1/pessoas/cliente/{customer_id}` | Logado | — | JSON | A pessoa do cliente e os cadastros dela em todos os eventos. |
| `PUT` | `/api/v1/pessoas/cliente/{customer_id}/vincular` | Logado | Corpo JSON: `VinculoRequest` | JSON | Liga o cliente a outra pessoa (mesma pessoa de outro evento) ou separa (`pessoa_id` vazio). |

## Pix

Chave Pix e cobranças (QR) para crédito de saldo e vendas avulsas.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/api/v1/pix/config` | Logado | — | `PixConfigResponse` | Chave Pix configurada (ou `configurado=false`). |
| `PUT` | `/api/v1/pix/config` | Admin | Corpo JSON: `PixConfig` | `PixConfigResponse` | Define a chave Pix de quem recebe (tipo, chave, nome e cidade). |
| `DELETE` | `/api/v1/pix/config` | Admin | — | JSON | Remove a chave Pix. |
| `POST` | `/api/v1/pix/cobrancas` | Logado | Corpo JSON: `CobrancaCreate` | `CobrancaResponse` | Gera uma cobrança Pix (QR "copia e cola" com o valor). Ainda não credita nada. |
| `GET` | `/api/v1/pix/cobrancas` | Logado | Query: `customer_id` (int), `status` (pendente/confirmada/cancelada), `limit` (int, padrão 50) | lista de `CobrancaResponse` | Cobranças do evento ativo, filtráveis por cliente e status. |
| `POST` | `/api/v1/pix/cobrancas/{cobranca_id}/confirmar` | Logado | Corpo JSON: `CobrancaConfirm` (opcional) | `CobrancaResponse` | Confirma que o Pix caiu (conferido no app do banco). Com cliente: credita o valor no saldo. Com `guest_sale_id`: marca a venda avulsa paga por este Pix. Confirmar duas vezes não credita de novo. |
| `POST` | `/api/v1/pix/cobrancas/{cobranca_id}/cancelar` | Logado | — | `CobrancaResponse` | Cancela a cobrança pendente. |

## Backup

Aba **Configurações > Backup**.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `POST` | `/api/v1/backup/create` | Logado | — | `BackupResponse` | Cria um backup compactado (`.db.gz`) do banco na pasta de backups. |
| `GET` | `/api/v1/backup/list` | Logado | — | lista de `BackupInfo` | Lista os backups existentes. |
| `POST` | `/api/v1/backup/restore/{filename}` | Logado | — | `BackupResponse` | Restaura o banco a partir de um backup da pasta. **Substitui todos os dados atuais.** |
| `DELETE` | `/api/v1/backup/delete/{filename}` | Logado | — | `BackupResponse` | Apaga um arquivo de backup. |
| `POST` | `/api/v1/backup/clear-database` | Logado | — | `BackupResponse` | **Apaga todos os dados** do banco (mantém a estrutura). Irreversível. |
| `GET` | `/api/v1/backup/auto-backup/status` | Logado | — | JSON | Status do backup automático. Não é usada pela interface. |
| `POST` | `/api/v1/backup/download/{filename}` | Logado | — | arquivo | Baixa um arquivo de backup da pasta. |
| `GET` | `/api/v1/backup/download` | Logado | — | arquivo .db | Baixa o banco atual (`.db`). É o botão "Fazer Download" da aba Backup. |
| `POST` | `/api/v1/backup/restore` | Logado | Multipart: `file`\* (arquivo) | `BackupResponse` | Restaura o banco a partir de um `.db` enviado. **Substitui todos os dados atuais.** É o botão "Restaurar dados". |

## Raiz e saúde

Fora do prefixo `/api/v1`.

| Método | Caminho | Acesso | Parâmetros / corpo | Resposta | O que faz |
|---|---|---|---|---|---|
| `GET` | `/` | **Público** | — | JSON | Identificação da API (nome, versão, links de docs). |
| `GET` | `/health` | **Público** | — | JSON | Health check (`{"status": "healthy"}`), usado pelo Docker. |
| `GET` | `/_health` | **Público** | — | JSON | Health check interno (Cloud Run). |

## Schemas (corpos e respostas)

Campos com `*` são obrigatórios. `?` indica que aceita vazio (`null`).

- **`AdminPasswordChange`**: `new_password*` (texto)
- **`AuditLogResponse`**: `entity_type*` (texto), `entity_id*` (int), `action*` (texto), `created_at*` (data-hora), `old_values` (objeto?), `new_values` (objeto?), `description` (texto?)
- **`AuditLogsPagedResponse`**: `total*` (int), `logs*` (lista de UnifiedAuditLogResponse), `offset*` (int), `limit*` (int)
- **`BackupInfo`**: `filename*` (texto), `path*` (texto), `size*` (int), `size_mb*` (núm), `created_at*` (texto), `created_at_formatted*` (texto)
- **`BackupResponse`**: `success*` (bool), `message*` (texto), `filename` (texto?), `backups` (lista de BackupInfo?), `error` (texto?), `tables_cleared` (int?), `created_by` (texto?), `restored_by` (texto?), `deleted_by` (texto?), `cleared_by` (texto?)
- **`BaixaCreate`**: `produto_id*` (int), `quantidade*` (int), `motivo` (amassado/aberto/vencido/quebrado/outro), `descricao*` (texto)
- **`BaixaOut`**: `id*` (int), `produto_id*` (int), `produto_nome` (texto?), `quantidade*` (int), `motivo*` (texto), `descricao` (texto?), `estoque_antes` (int?), `estoque_depois` (int?), `created_at` (data-hora?), `created_by_nome` (texto?)
- **`BalanceHistoryResponse`**: `customer_id*` (int), `customer_nome*` (texto), `saldo_atual*` (núm), `tipo*` (texto), `historico*` (lista de BalanceTransactionResponse)
- **`BalanceOperation`**: `amount*` (núm), `transaction_type*` (texto), `description` (texto?)
- **`BalanceOperationResponse`**: `message*` (texto), `customer_id*` (int), `customer_nome*` (texto), `novo_saldo*` (núm), `valor_operacao*` (núm), `transaction_id*` (int)
- **`BalanceTransactionResponse`**: `id*` (int), `customer_id*` (int), `amount*` (núm), `transaction_type*` (texto), `description*` (texto?), `created_at*` (data-hora), `created_by_id*` (int)
- **`BrandingSettings`**: `logo` (texto?), `favicon` (texto?), `primary_color` (texto?), `secondary_color` (texto?)
- **`CobrancaConfirm`**: `guest_sale_id` (int?)
- **`CobrancaCreate`**: `valor*` (núm), `customer_id` (int?), `descricao` (texto?)
- **`CobrancaResponse`**: `id*` (int), `valor*` (núm), `txid*` (texto), `payload*` (texto), `descricao` (texto?), `status*` (texto), `customer_id` (int?), `customer_nome` (texto?), `created_at*` (data-hora), `created_by` (texto?), `resolved_at` (data-hora?), `resolved_by` (texto?), `novo_saldo` (núm?), `nome_no_pix` (texto?)
- **`CompleteDashboard`**: `financial_today*` (FinancialOverview), `top_selling_products*` (lista de TopSellingProduct), `low_stock_alert*` (lista de LowStockProduct), `top_buyers*` (lista de TopBuyer), `cancellation_rate*` (núm), `total_sales_today*` (int)
- **`ContagemCreate`**: `itens*` (lista de ContagemItem), `observacao` (texto?)
- **`ContagemItem`**: `produto_id*` (int), `quantidade*` (int), `modo` (atual/inicial)
- **`ContagemOut`**: `id*` (int), `produto_id*` (int), `produto_nome` (texto?), `quantidade_esperada` (int?), `quantidade_contada*` (int), `diferenca` (int?), `estava_contado*` (bool), `observacao` (texto?), `created_at` (data-hora?), `created_by_nome` (texto?)
- **`ContagemResponse`**: `registradas*` (int), `contagens*` (lista de ContagemOut)
- **`CustomerAuditLogResponse`**: `action*` (create/update/delete/activate/deactivate/price_change/restock/balance_credit/balance_debit/sale/password_change), `created_at*` (data-hora), `old_values` (objeto?), `new_values` (objeto?), `description` (texto?), `id*` (int), `customer_id*` (int), `created_by_id*` (int), `created_by_username` (texto?)
- **`CustomerCreate`**: `nome*` (texto), `nickname*` (texto), `quarto` (texto?), `nome_pai` (texto?), `nome_mae` (texto?), `informacoes_contato` (texto?), `semana` (int?), `saldo` (núm?), `tipo` (acampante/equipe?), `pessoa_id` (int?)
- **`CustomerDebt`**: `customer_id*` (int), `nome*` (texto), `nickname*` (texto), `tipo*` (texto), `saldo*` (núm)
- **`CustomerNegativeBalance`**: `id*` (int), `nome*` (texto), `nickname*` (texto), `tipo*` (texto), `saldo*` (núm), `quarto` (texto?), `semana` (int?)
- **`CustomerPurchaseHistory`**: `customer_id*` (int), `customer_nome*` (texto), `total_compras*` (int), `purchases*` (lista de PurchaseResponse)
- **`CustomerResponse`**: `nome*` (texto), `nickname*` (texto), `quarto` (texto?), `nome_pai` (texto?), `nome_mae` (texto?), `informacoes_contato` (texto?), `semana` (int?), `id*` (int), `saldo*` (núm), `tipo*` (acampante/equipe), `is_active*` (bool), `created_at*` (data-hora), `pessoa_id` (int?), `foto` (texto?), `allow_negative_balance` (bool)
- **`CustomerSalesSummary`**: `customer_id*` (int), `customer_nome*` (texto), `tipo*` (texto), `saldo_atual*` (núm), `total_creditado` (núm), `total_vendas*` (int), `total_gasto*` (núm), `gasto_medio*` (núm)
- **`CustomerUpdate`**: `nome` (texto?), `nickname` (texto?), `quarto` (texto?), `tipo` (acampante/equipe?), `nome_pai` (texto?), `nome_mae` (texto?), `informacoes_contato` (texto?), `is_active` (bool?), `semana` (int?)
- **`DailyFinancial`**: `date*` (data), `revenue*` (núm), `num_sales*` (int)
- **`DashboardStats`**: `total_customers*` (int), `total_equipe*` (int), `total_produtos*` (int), `low_stock_produtos*` (int), `total_sales_today*` (núm), `total_sales_count_today*` (int), `customers_negative_balance*` (int), `total_balance*` (núm)
- **`EstoqueNaoContadoUpdate`**: `produto_ids*` (lista de int), `estoque_contado*` (bool)
- **`EventConfigCreate`**: `event_name*` (texto), `tipo` (acampamento/generico), `rooms_by_week` (objeto), `rooms` (lista de texto), `num_semanas` (int), `semana_atual` (int), `semanas_nomes` (lista de texto)
- **`EventConfigResponse`**: `id*` (int), `event_name*` (texto), `tipo` (texto), `is_active*` (bool), `num_semanas*` (int), `semana_atual*` (int), `semanas_nomes` (lista de texto), `created_by_id` (int?), `created_at*` (data-hora), `updated_by_id` (int?), `updated_at` (data-hora?), `rooms` (lista de EventRoomResponse)
- **`EventConfigSummary`**: `id*` (int), `event_name*` (texto), `tipo` (texto), `is_active*` (bool), `num_semanas*` (int), `semana_atual*` (int), `semanas_nomes` (lista de texto), `rooms_count*` (int), `created_at*` (data-hora)
- **`EventConfigUpdate`**: `event_name` (texto?), `tipo` (acampamento/generico?), `is_active` (bool?), `num_semanas` (int?), `semana_atual` (int?), `semanas_nomes` (lista de texto?)
- **`EventRoomCreate`**: `room_name*` (texto), `semana` (int), `display_order` (int?), `is_active` (bool)
- **`EventRoomResponse`**: `id*` (int), `event_config_id*` (int), `room_name*` (texto), `semana*` (int), `display_order*` (int), `is_active*` (bool), `created_by_id` (int?), `created_at*` (data-hora)
- **`EventRoomUpdate`**: `room_name` (texto?), `semana` (int?), `display_order` (int?), `is_active` (bool?)
- **`ExistingAccount`**: `id*` (int), `username*` (texto), `nome_completo` (texto?), `role*` (admin/operador), `is_active*` (bool), `is_global*` (bool), `no_evento_atual*` (bool), `eventos` (lista de texto)
- **`FinancialOverview`**: `total_revenue*` (núm), `total_sales*` (int), `average_ticket*` (núm), `period_from` (data?), `period_to*` (data)
- **`GlobalChange`**: `is_global*` (bool)
- **`GuestSaleCancellation`**: `reason*` (texto)
- **`GuestSaleCreate`**: `guest_name` (texto?), `items*` (lista de GuestSaleItemCreate), `valor_pago` (núm?), `observacao` (texto?)
- **`GuestSaleItemCreate`**: `produto_id*` (int), `quantity*` (int)
- **`GuestSaleItemResponse`**: `id*` (int), `sale_id*` (int), `produto_id*` (int), `produto_nome` (texto?), `quantity*` (int), `unit_price*` (núm), `total_price*` (núm)
- **`GuestSaleResponse`**: `id*` (int), `guest_name` (texto?), `created_by_id*` (int), `created_by_username` (texto?), `total_amount*` (núm), `created_at*` (data-hora), `is_cancelled` (bool), `cancelled_at` (data-hora?), `cancelled_by_id` (int?), `cancellation_reason` (texto?), `valor_pago` (núm?), `troco` (núm?), `observacao` (texto?), `items*` (lista de GuestSaleItemResponse)
- **`HourlySales`**: `hour*` (int), `num_sales*` (int), `revenue*` (núm)
- **`LowStockProduct`**: `produto_id*` (int), `nome*` (texto), `estoque_atual*` (int), `estoque_minimo*` (int), `dias_ate_acabar` (int?)
- **`LowStockProduto`**: `id*` (int), `nome*` (texto), `estoque*` (int), `estoque_minimo*` (int), `valor*` (núm)
- **`NetworkSettings`**: `hostname*` (texto), `url*` (texto), `port*` (int), `ip_url` (texto?), `addresses` (lista de texto), `active*` (bool), `error` (texto?)
- **`NetworkSettingsUpdate`**: `hostname*` (texto)
- **`NomeCompletoChange`**: `nome_completo` (texto?)
- **`OperatorStats`**: `user_id*` (int), `username*` (texto), `role*` (texto), `num_sales*` (int), `total_revenue*` (núm), `average_ticket*` (núm)
- **`PasswordChange`**: `old_password*` (texto), `new_password*` (texto)
- **`PixConfig`**: `tipo_chave*` (cpf/cnpj/telefone/email/aleatoria), `chave*` (texto), `nome*` (texto), `cidade*` (texto)
- **`PixConfigResponse`**: `configurado*` (bool), `tipo_chave` (texto?), `chave` (texto?), `nome` (texto?), `cidade` (texto?), `nome_no_pix` (texto?), `cidade_no_pix` (texto?)
- **`ProductAuditLogResponse`**: `action*` (create/update/delete/activate/deactivate/price_change/restock/balance_credit/balance_debit/sale/password_change), `created_at*` (data-hora), `old_values` (objeto?), `new_values` (objeto?), `description` (texto?), `id*` (int), `produto_id*` (int), `created_by_id*` (int), `created_by_username` (texto?)
- **`ProdutoCreate`**: `nome*` (texto), `valor*` (núm), `estoque` (int?), `estoque_minimo` (int?), `estoque_contado` (bool?)
- **`ProdutoGrupoCreate`**: `nome*` (texto), `valor*` (núm), `estoque_minimo` (int), `variantes*` (lista de VarianteCreate)
- **`ProdutoGrupoResponse`**: `id*` (int), `nome*` (texto), `variantes*` (lista de ProdutoResponse)
- **`ProdutoGrupoUpdate`**: `nome` (texto?), `valor` (núm?), `estoque_minimo` (int?)
- **`ProdutoResponse`**: `nome*` (texto), `valor*` (núm), `id*` (int), `estoque*` (int), `estoque_minimo*` (int), `is_active*` (bool), `estoque_contado` (bool), `ultima_contagem_em` (data-hora?), `created_at*` (data-hora), `grupo_id` (int?), `grupo_nome` (texto?), `variante` (texto?)
- **`ProdutoSalesStats`**: `produto_id*` (int), `produto_nome*` (texto), `produto_valor*` (núm), `estoque_atual*` (int), `estoque_minimo*` (int), `is_active*` (bool), `total_vendas*` (int), `quantidade_vendida*` (int), `receita_total*` (núm)
- **`ProdutoUpdate`**: `nome` (texto?), `valor` (núm?), `estoque` (int?), `estoque_minimo` (int?), `variante` (texto?), `estoque_contado` (bool?)
- **`PurchaseItemResponse`**: `produto_id*` (int), `produto_nome*` (texto), `quantity*` (int), `unit_price*` (núm), `total_price*` (núm)
- **`PurchaseResponse`**: `id*` (int), `total_amount*` (núm), `created_at*` (data-hora), `is_cancelled*` (bool), `observacao` (texto?), `items*` (lista de PurchaseItemResponse)
- **`RecentActivityItem`**: `entity_type*` (texto), `entity_id*` (int), `entity_name*` (texto), `action*` (texto), `created_at*` (data-hora), `created_by*` (texto), `description*` (texto)
- **`RecentActivityResponse`**: `total_actions*` (int), `recent_activity*` (lista de RecentActivityItem)
- **`RecentSale`**: `id*` (int), `customer_nome*` (texto), `customer_nickname*` (texto), `customer_tipo*` (texto), `produtos*` (texto), `total_items*` (int), `total_amount*` (núm), `created_at*` (data-hora), `created_by_username` (texto?)
- **`RelinkRequest`**: `new_password` (texto?), `nome_completo` (texto?)
- **`RestockCreate`**: `quantity*` (int)
- **`RestockHistoryResponse`**: `produto_id*` (int), `produto_nome*` (texto), `estoque_atual*` (int), `estoque_minimo*` (int), `historico_reabastecimento*` (lista de RestockItemResponse)
- **`RestockItemResponse`**: `id*` (int), `produto_id*` (int), `quantity*` (int), `created_by_id*` (int), `created_at*` (data-hora)
- **`RestockResponse`**: `message*` (texto), `produto_id*` (int), `produto_nome*` (texto), `estoque_anterior*` (int), `quantidade_adicionada*` (int), `estoque_atual*` (int), `restock_id*` (int), `realizado_por*` (texto)
- **`RoleChange`**: `new_role*` (admin/operador)
- **`RoomStats`**: `room_name*` (texto), `num_customers*` (int), `num_purchases*` (int), `total_spent*` (núm), `average_per_customer*` (núm)
- **`SaleCancellation`**: `reason*` (texto)
- **`SaleCreate`**: `customer_id*` (int), `items*` (lista de SaleItemCreate), `observacao` (texto?)
- **`SaleItemCreate`**: `produto_id*` (int), `quantity*` (int), `unit_price` (núm?)
- **`SaleItemResponse`**: `id*` (int), `sale_id*` (int), `produto_id*` (int), `quantity*` (int), `unit_price*` (núm), `total_price*` (núm), `produto_nome` (texto?)
- **`SaleResponse`**: `id*` (int), `customer_id*` (int), `created_by_id*` (int), `total_amount*` (núm), `created_at*` (data-hora), `items*` (lista de SaleItemResponse), `is_cancelled` (bool), `cancelled_at` (data-hora?), `cancelled_by_id` (int?), `cancellation_reason` (texto?), `observacao` (texto?), `customer_nome` (texto?), `customer_nickname` (texto?), `created_by_username` (texto?), `cancelled_by_username` (texto?)
- **`SystemUserAuditLogResponse`**: `action*` (create/update/delete/activate/deactivate/price_change/restock/balance_credit/balance_debit/sale/password_change), `created_at*` (data-hora), `old_values` (objeto?), `new_values` (objeto?), `description` (texto?), `id*` (int), `user_id*` (int), `created_by_id*` (int), `created_by_username` (texto?)
- **`SystemUserCreate`**: `username*` (texto), `nome_completo` (texto?), `password*` (texto), `role` (admin/operador?), `is_global` (bool)
- **`SystemUserResponse`**: `username*` (texto), `id*` (int), `nome_completo` (texto?), `role*` (admin/operador), `is_active*` (bool), `created_at*` (data-hora), `evento_id` (int?), `is_global` (bool), `tutorial_status` (texto?)
- **`Token`**: `access_token*` (texto), `token_type*` (texto)
- **`TopBuyer`**: `customer_id*` (int), `nome*` (texto), `nickname*` (texto), `tipo*` (texto), `num_purchases*` (int), `total_spent*` (núm)
- **`TopProduct`**: `produto_id*` (int), `nome*` (texto), `valor_unitario*` (núm), `quantidade_vendida*` (int), `numero_vendas*` (int), `receita_total*` (núm)
- **`TopSeller`**: `user_id*` (int), `username*` (texto), `role*` (texto), `total_vendas*` (int), `total_receita*` (núm)
- **`TopSellingProduct`**: `produto_id*` (int), `nome*` (texto), `quantity_sold*` (int), `revenue*` (núm), `num_sales*` (int)
- **`TutorialStatusUpdate`**: `status*` (pendente/pulado/concluido)
- **`UnifiedAuditLogResponse`**: `id*` (int), `entity_type*` (texto), `entity_id*` (int), `entity_name` (texto?), `action*` (texto), `created_at*` (data-hora), `created_by_id*` (int), `created_by_username` (texto?), `old_values` (objeto?), `new_values` (objeto?), `description` (texto?)
- **`UsernameCheckResponse`**: `status*` (livre/duplicado/existe), `conta` (ExistingAccount?), `sugestao` (texto?)
- **`VarianteAdd`**: `nome*` (texto), `estoque` (int?), `valor` (núm?)
- **`VarianteCreate`**: `nome*` (texto), `estoque` (int?)
- **`VinculoRequest`**: `pessoa_id` (int?)
