# Diagrama de classes

Um mapa rápido do sistema, tirado do código (`app/models.py` e `app/models_audit.py`) em 29/11/2026: **27 classes**, uma tabela cada, e 4 enums.

![Diagrama com as 27 classes](img/diagrama-de-classes.png)

*Imagem única com as 27 classes. Abaixo, os mesmos desenhos por área.*

## Como ler

- **Nomes:** em português, com o nome da classe no código entre parênteses. Os campos são traduções resumidas, não os nomes exatos das colunas.
- **Cores:** verde é evento, azul é cliente, amarelo é produto, laranja é venda, roxo é usuário e cinza é auditoria e apoio.
- **Linha cheia:** relação que o código conhece (`relationship`). Com seta, só um lado enxerga o outro.
- **Linha tracejada:** só a chave no banco, ou uma relação indireta ("por itens"), sem chave ("sem chave") ou por texto ("texto").
- **Losango preto:** a parte é apagada junto com o todo.
- **Números:** `1` é obrigatório, `0..1` é opcional, `0..*` são vários.

**O que não aparece para não poluir:** quase toda classe guarda quem criou e quando (`created_at`, `created_by_id`), e algumas também quem alterou (`updated_at`, `updated_by_id`). Além disso, 19 classes têm `evento_id`: o dado pertence a um evento e as consultas da API são filtradas pelo evento ativo.

## 1. Casos de uso: quem pode fazer o quê

O operador cuida do dia a dia; o administrador faz tudo isso e ainda gerencia usuários, chave Pix e aparência. O desenho segue o que o servidor permite hoje.

```mermaid
flowchart LR
A["Administrador"]:::us
O["Operador"]:::us
A -->|"também faz"| O
O --- t1(["Vender para cliente e cancelar venda"]):::ve
O --- t2(["Fazer venda avulsa"]):::ve
O --- t3(["Gerar e confirmar cobrança Pix"]):::ve
O --- t4(["Cadastrar cliente e mexer no saldo"]):::cl
O --- t5(["Importar planilhas"]):::cl
O --- t6(["Cadastrar produto, repor, contar e dar baixa"]):::pr
O --- t7(["Criar e trocar evento, semanas e quartos"]):::ev
O --- t8(["Ver painel e relatórios do evento"]):::au
O --- t9(["Ver as próprias ações"]):::au
O --- t10(["Fazer e restaurar backup, apagar o banco"]):::au
O --- t11(["Trocar a própria senha e o nome na rede"]):::us
x1(["Criar, religar e desativar usuários"]):::us --- A
x2(["Mudar papel, nome e senha de outros"]):::us --- A
x3(["Ver as ações de todos"]):::au --- A
x4(["Exportar relatório geral e por usuário"]):::au --- A
x5(["Definir chave Pix e aparência"]):::us --- A
classDef ev fill:#E1F5EE,stroke:#0F6E56,color:#04342C
classDef cl fill:#E6F1FB,stroke:#185FA5,color:#042C53
classDef pr fill:#FAEEDA,stroke:#854F0B,color:#412402
classDef ve fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
classDef us fill:#EEEDFE,stroke:#534AB7,color:#26215C
classDef au fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```

## 2. Comunicação entre as partes

São dois serviços, frontend e backend, que conversam por HTTP. O backend não chama nenhum serviço externo: o Pix é pago e conferido fora do sistema, e a Tela do Cliente recebe a venda pelo próprio navegador. O anúncio do nome `.local` pode estar desligado na instalação. As portas são as do Docker.

```mermaid
flowchart LR
U["Operador no navegador"]:::us --> F["Frontend React, porta 80"]:::cl
F -->|"HTTP com token, porta 8000"| B["Backend FastAPI"]:::ev
B -->|SQLAlchemy| S[("Banco SQLite")]:::pr
B -->|arquivos| K[("Backups")]:::pr
F -->|"canal do navegador, sem backend"| T["Tela do cliente"]:::cl
B -.->|"anuncia o nome .local por mDNS"| R["Rede local"]:::au
F -->|mostra QR Pix| P["Comprador"]:::ve
P -.->|paga fora do sistema| Q["App do banco"]:::ve
U -.->|confere e confirma à mão| Q
classDef ev fill:#E1F5EE,stroke:#0F6E56,color:#04342C
classDef cl fill:#E6F1FB,stroke:#185FA5,color:#042C53
classDef pr fill:#FAEEDA,stroke:#854F0B,color:#412402
classDef ve fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
classDef us fill:#EEEDFE,stroke:#534AB7,color:#26215C
classDef au fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```

## 3. Visão geral das classes

O cliente é o cadastro de uma pessoa dentro de um evento. Ele tem saldo, compra por vendas, e cada venda tem itens que apontam para produtos. A venda avulsa não tem cliente.

```mermaid
classDiagram
direction LR
class EventConfig["Evento (EventConfig)"]
class Pessoa["Pessoa"]
class Customers["Cliente (Customers)"]
class BalanceTransaction["Movimento de saldo (BalanceTransaction)"]
class Produto["Produto"]
class Sale["Venda (Sale)"]
class GuestSale["Venda avulsa (GuestSale)"]
class SystemUser["Usuário (SystemUser)"]
EventConfig "0..1" <-- "0..*" Customers : participa
EventConfig "0..1" <.. "0..*" Produto : vende
Pessoa "0..1" -- "0..*" Customers : cadastro por evento
Customers "1" -- "0..*" Sale : compra
Customers "1" -- "0..*" BalanceTransaction : saldo
Sale "0..*" .. "0..*" Produto : por itens
GuestSale "0..*" .. "0..*" Produto : por itens
SystemUser "1" -- "0..*" Sale : registra
style EventConfig fill:#E1F5EE,stroke:#0F6E56,color:#04342C
style Pessoa fill:#E6F1FB,stroke:#185FA5,color:#042C53
style Customers fill:#E6F1FB,stroke:#185FA5,color:#042C53
style BalanceTransaction fill:#E6F1FB,stroke:#185FA5,color:#042C53
style Produto fill:#FAEEDA,stroke:#854F0B,color:#412402
style Sale fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style GuestSale fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style SystemUser fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

## 4. Evento

Só um evento fica ativo por vez. Semana não é uma classe: o evento guarda quantas são, qual é a atual e os nomes, e cada quarto pertence a uma semana pelo número.

```mermaid
classDiagram
direction LR
class EventConfig["Evento (EventConfig)"]{
  nome
  tipo
  ativo
  semana atual
}
class EventRoom["Quarto (EventRoom)"]{
  nome
  semana
}
class EventoTipo["Tipo de evento (EventoTipo)"]{
  <<enumeration>>
  acampamento
  genérico
}
EventConfig "1" *-- "0..*" EventRoom : quartos
EventConfig ..> EventoTipo : texto
style EventConfig fill:#E1F5EE,stroke:#0F6E56,color:#04342C
style EventRoom fill:#E1F5EE,stroke:#0F6E56,color:#04342C
style EventoTipo fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

## 5. Pessoas e clientes

A pessoa é a mesma em todos os eventos; o cliente é o cadastro dela em um evento, com saldo, quarto e semana próprios. `can_purchase()` usa a regra `allow_negative_balance`: a equipe, e qualquer cliente de evento genérico, pode ficar com saldo negativo.

```mermaid
classDiagram
direction LR
class Pessoa["Pessoa"]{
  nome
  pais
  contato
  foto
}
class Customers["Cliente (Customers)"]{
  apelido
  quarto
  semana
  saldo
  can_purchase()
}
class BalanceTransaction["Movimento de saldo (BalanceTransaction)"]{
  valor
  crédito ou débito
}
class CustomerTipo["Tipo de cliente (CustomerTipo)"]{
  <<enumeration>>
  acampante
  equipe
}
Pessoa "0..1" -- "0..*" Customers
Customers "1" -- "0..*" BalanceTransaction
Customers --> CustomerTipo
style Pessoa fill:#E6F1FB,stroke:#185FA5,color:#042C53
style Customers fill:#E6F1FB,stroke:#185FA5,color:#042C53
style BalanceTransaction fill:#E6F1FB,stroke:#185FA5,color:#042C53
style CustomerTipo fill:#E6F1FB,stroke:#185FA5,color:#042C53
```

## 6. Produtos e estoque

Um produto pode ser um sabor dentro de um grupo. Reposição soma ao estoque, baixa tira (produto perdido) e contagem acerta o número com o que foi contado.

```mermaid
classDiagram
direction LR
class ProdutoGrupo["Grupo de sabores (ProdutoGrupo)"]{
  nome
}
class Produto["Produto"]{
  nome
  preço
  estoque
  estoque mínimo
  ativo
}
class Restock["Reposição (Restock)"]{
  quantidade
}
class ContagemEstoque["Contagem (ContagemEstoque)"]{
  esperada
  contada
  diferença
}
class BaixaEstoque["Baixa (BaixaEstoque)"]{
  quantidade
  motivo
}
ProdutoGrupo "0..1" -- "0..*" Produto
Produto "1" -- "0..*" Restock
Produto "1" <-- "0..*" ContagemEstoque
Produto "1" <-- "0..*" BaixaEstoque
style ProdutoGrupo fill:#FAEEDA,stroke:#854F0B,color:#412402
style Produto fill:#FAEEDA,stroke:#854F0B,color:#412402
style Restock fill:#FAEEDA,stroke:#854F0B,color:#412402
style ContagemEstoque fill:#FAEEDA,stroke:#854F0B,color:#412402
style BaixaEstoque fill:#FAEEDA,stroke:#854F0B,color:#412402
```

## 7. Vendas e Pix

A venda debita o saldo do cliente; a avulsa é paga na hora. Os itens são apagados junto com a venda, mas na prática a venda é cancelada, não apagada. A cobrança Pix confirmada vira crédito no saldo ou fica ligada a uma venda avulsa.

```mermaid
classDiagram
direction LR
class Customers["Cliente (Customers)"]
class BalanceTransaction["Movimento de saldo (BalanceTransaction)"]
class Produto["Produto"]
class Sale["Venda (Sale)"]{
  total
  observação
  cancelada
}
class SaleItem["Item da venda (SaleItem)"]{
  quantidade
  preço
}
class GuestSale["Venda avulsa (GuestSale)"]{
  comprador
  total
  pago
  troco
}
class GuestSaleItem["Item da avulsa (GuestSaleItem)"]{
  quantidade
  preço
}
class PixCobranca["Cobrança Pix (PixCobranca)"]{
  valor
  situação
}
Customers "1" -- "0..*" Sale
Sale "1" *-- "0..*" SaleItem
SaleItem "0..*" -- "1" Produto
GuestSale "1" *-- "0..*" GuestSaleItem
GuestSaleItem "0..*" --> "1" Produto
PixCobranca "0..*" --> "0..1" Customers
PixCobranca "0..*" ..> "0..1" GuestSale
PixCobranca "0..*" ..> "0..1" BalanceTransaction
style Customers fill:#E6F1FB,stroke:#185FA5,color:#042C53
style BalanceTransaction fill:#E6F1FB,stroke:#185FA5,color:#042C53
style Produto fill:#FAEEDA,stroke:#854F0B,color:#412402
style Sale fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style SaleItem fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style GuestSale fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style GuestSaleItem fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style PixCobranca fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

## 8. Usuários e configurações

Usuário sem evento é global (`is_global`) e entra em qualquer evento. Cada login cria uma sessão, que expira por falta de uso. A configuração guarda pares de chave e valor, como Pix, rede e aparência.

```mermaid
classDiagram
direction LR
class SystemUser["Usuário (SystemUser)"]{
  login
  nome completo
  ativo
  tutorial
}
class UserSession["Sessão de login (UserSession)"]{
  última atividade
}
class UserRole["Papel (UserRole)"]{
  <<enumeration>>
  administrador
  operador
}
class AppSetting["Configuração (AppSetting)"]{
  chave
  valor
}
SystemUser "1" <.. "0..*" UserSession
SystemUser --> UserRole
style SystemUser fill:#EEEDFE,stroke:#534AB7,color:#26215C
style UserSession fill:#EEEDFE,stroke:#534AB7,color:#26215C
style UserRole fill:#EEEDFE,stroke:#534AB7,color:#26215C
style AppSetting fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

## 9. Importações

Cada planilha importada vira um lote, com os itens criados, para poder desfazer a importação.

```mermaid
classDiagram
direction LR
class Customers["Cliente (Customers)"]
class Produto["Produto"]
class ProductImportBatch["Importação de produtos (ProductImportBatch)"]{
  arquivo
  importados
  ignorados
  erros
  situação
}
class ProductImportBatchItem["Produto importado (ProductImportBatchItem)"]
class CustomerImportBatch["Importação de clientes (CustomerImportBatch)"]{
  arquivo
  importados
  ignorados
  erros
  situação
}
class CustomerImportBatchItem["Cliente importado (CustomerImportBatchItem)"]
ProductImportBatch "1" -- "0..*" ProductImportBatchItem
ProductImportBatchItem "0..*" --> "1" Produto
CustomerImportBatch "1" -- "0..*" CustomerImportBatchItem
CustomerImportBatchItem "0..*" --> "1" Customers
style Customers fill:#E6F1FB,stroke:#185FA5,color:#042C53
style Produto fill:#FAEEDA,stroke:#854F0B,color:#412402
style ProductImportBatch fill:#FAEEDA,stroke:#854F0B,color:#412402
style ProductImportBatchItem fill:#FAEEDA,stroke:#854F0B,color:#412402
style CustomerImportBatch fill:#E6F1FB,stroke:#185FA5,color:#042C53
style CustomerImportBatchItem fill:#E6F1FB,stroke:#185FA5,color:#042C53
```

## 10. Auditoria

Os históricos guardam a ação, quem fez e os valores antes e depois. O de vendas guarda o número da venda sem chave no banco.

```mermaid
classDiagram
direction LR
class Customers["Cliente (Customers)"]
class Produto["Produto"]
class Sale["Venda (Sale)"]
class SystemUser["Usuário (SystemUser)"]
class CustomerAuditLog["Histórico de clientes (CustomerAuditLog)"]{
  ação
  valores antes
  valores depois
}
class ProductAuditLog["Histórico de produtos (ProductAuditLog)"]{
  ação
  valores antes
  valores depois
}
class SystemUserAuditLog["Histórico de usuários (SystemUserAuditLog)"]{
  ação
  valores antes
  valores depois
}
class SaleAuditLog["Histórico de vendas (SaleAuditLog)"]{
  ação
  valores antes
  valores depois
}
class AuditSummary["Resumo (AuditSummary)"]{
  data
  quantidade
}
Customers "1" -- "0..*" CustomerAuditLog
Produto "1" -- "0..*" ProductAuditLog
SystemUser "1" -- "0..*" SystemUserAuditLog
Sale "1" <.. "0..*" SaleAuditLog : sem chave
SystemUser "0..1" -- "0..*" AuditSummary
style Customers fill:#E6F1FB,stroke:#185FA5,color:#042C53
style Produto fill:#FAEEDA,stroke:#854F0B,color:#412402
style Sale fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
style SystemUser fill:#EEEDFE,stroke:#534AB7,color:#26215C
style CustomerAuditLog fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
style ProductAuditLog fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
style SystemUserAuditLog fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
style SaleAuditLog fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
style AuditSummary fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```

Ações previstas em `AuditAction`: criar, editar, apagar, ativar, desativar, mudar preço, repor, creditar saldo, debitar saldo, vender e trocar senha (`CREATE`, `UPDATE`, `DELETE`, `ACTIVATE`, `DEACTIVATE`, `PRICE_CHANGE`, `RESTOCK`, `BALANCE_CREDIT`, `BALANCE_DEBIT`, `SALE`, `PASSWORD_CHANGE`).

## 11. Camadas do código

As rotas usam serviços e repositórios, mas muitas também consultam as classes direto. Toda sessão de requisição passa por `get_db`, que prende as consultas ao evento ativo (`app/core/event_scope.py`).

```mermaid
flowchart TD
F["Telas (React)"]:::cl --> E["Rotas da API"]:::ev
E --> S["Serviços"]:::ve
E --> R["Repositórios"]:::us
E -->|consulta direta| M["Classes do banco (27)"]:::pr
S --> M
R --> M
M --> B[("SQLite")]:::au
classDef ev fill:#E1F5EE,stroke:#0F6E56,color:#04342C
classDef cl fill:#E6F1FB,stroke:#185FA5,color:#042C53
classDef pr fill:#FAEEDA,stroke:#854F0B,color:#412402
classDef ve fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
classDef us fill:#EEEDFE,stroke:#534AB7,color:#26215C
classDef au fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
```


Veja também: [Arquitetura](Arquitetura) · [Versões](Versoes) · [Referência da API](Referencia-da-API)
