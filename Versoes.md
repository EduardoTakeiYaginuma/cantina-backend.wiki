# Versões do sistema

A história do sistema dividida em marcos, para entender o que veio quando. São **marcos da documentação**, montados a partir do histórico do git; não existem tags nos repositórios, e o código continua dizendo `1.0.0` (backend) e `0.0.0` (frontend). As datas são as dos commits.

| Versão | Período | Em uma frase |
|---|---|---|
| 0 | set/2025 | Protótipo da interface |
| 1 | jan–mar/2026 | Base: clientes, produtos, vendas, usuários e auditoria |
| 2 | mai–jul/2026 | Operação: backup, venda avulsa, importações e relatórios |
| 3 | 30/10–06/11/2026 | Eventos: cada evento com seus dados, sabores, contagem e Pix |
| 4 (atual) | 12–19/11/2026 | Baixas de estoque, tutorial e religar usuários |

## Versão 0: protótipo (set/2025)

Primeiras telas no repositório do frontend: vendas, clientes, produtos e painel.

## Versão 1: base (jan–mar/2026)

- **Classes novas:** usuário, cliente, produto, venda, item da venda, reposição e movimento de saldo (14–15/01); históricos de auditoria e resumo (28/02).
- **O que trouxe:** login com papéis, saldo pré-pago, venda com itens, reposição de estoque, cancelamento de venda e registro de quem fez o quê.
- **Telas:** vendas, clientes, produtos, usuários e auditoria (28/02); nome do evento e quartos (04/03); importações e análises (março).

## Versão 2: operação (mai–jul/2026)

- **Classes novas:** venda avulsa e item da avulsa, lotes de importação de produtos e de clientes (15/06).
- **O que trouxe:** backup e restauração (28/05), histórico de compras do cliente, contato do cliente (01/06), filtro de ativos e relatórios em Excel e PDF (06–07).
- **Telas:** detalhe da venda, relatórios e importação de planilhas.

## Versão 3: eventos (30/10–06/11/2026)

- **Classes novas:** sessão de login, grupo de sabores, evento, quarto e configuração (30/10); pessoa, cobrança Pix e contagem de estoque (06/11).
- **O que trouxe:** sessão que expira por falta de uso, desativar em vez de apagar, semanas e quartos, observação na venda, dados separados por evento (06/11), a mesma pessoa em vários eventos e estoque contado ou não contado.
- **Telas:** Configurações e Tela do Cliente (30/10), aparência e versão para celular (03/11), Pix e relatórios por evento (06/11).

## Versão 4: atual (12–19/11/2026)

- **Classe nova:** baixa de estoque (12/11).
- **O que trouxe:** retirada de produto perdido com motivo (12/11), tutorial de primeiro acesso (16/11), nome completo do usuário, religar um usuário que já existe e nomes de arquivo padronizados (19/11).
- **Telas:** baixas em Produtos, tutorial guiado, aviso "Este usuário já existe" e cartões de saldo que abrem a lista de clientes em Relatórios.

## O que ainda é da mesma linha

O banco não usa Alembic: ao subir, o backend cria as tabelas novas e acrescenta as colunas que faltam. Por isso um banco antigo é atualizado ao abrir a versão atual. Faça backup antes.

Veja também: [Diagrama de classes](Diagrama-de-classes) · [Arquitetura](Arquitetura)
