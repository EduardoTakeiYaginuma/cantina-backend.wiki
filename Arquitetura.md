# Arquitetura

```
cantina-backend/
├── main.py                    # app FastAPI, CORS, subida (tabelas, migrações, admin padrão)
├── database.py                # engine + get_db (sessão presa ao evento ativo)
├── requirements.txt
├── Dockerfile
├── app/
│   ├── models.py              # tabelas (clientes, produtos, vendas, eventos, sessões...)
│   ├── models_audit.py        # tabelas de log de auditoria
│   ├── schemas/               # schemas Pydantic (entrada e saída)
│   ├── api/v1/__init__.py     # registra os routers em /api/v1
│   ├── api/v1/endpoints/      # um arquivo por área
│   ├── core/
│   │   ├── security.py        # hash de senha e JWT
│   │   ├── dependencies.py    # get_current_user, require_admin, timeout de ociosidade
│   │   ├── event_scope.py     # filtro automático por evento ativo
│   │   ├── filenames.py       # nome padronizado dos arquivos gerados
│   │   └── schema_migrations.py  # migrações manuais executadas na subida
│   ├── repositories/          # acesso a dados (clientes, produtos, usuários)
│   └── services/              # auditoria, backup, relatórios, pix, pessoas, nome na rede
├── scripts/
│   ├── isolar_eventos.py      # migração única: coloca dados antigos dentro de um evento
│   ├── seed_demo.py           # dados fictícios para demonstração
│   └── tutorial_data.py       # dados de exemplo do tutorial
├── templates/                 # planilha modelo de importação
├── data/                      # banco SQLite
└── backups/                   # backups criados pela API
```

## Arquivos de rotas

| Arquivo em `app/api/v1/endpoints/` | Prefixo | Rotas |
|---|---|---|
| `auth.py` | `/auth` | 16 |
| `customers.py` | `/customers` | 19 |
| `produtos.py` | `/produtos` | 26 |
| `produto_grupos.py` | `/produto-grupos` | 3 |
| `sales.py` | `/sales` | 9 |
| `guest_sales.py` | `/guest-sales` | 4 |
| `dashboard.py` | `/dashboard` | 8 |
| `analytics.py` | `/analytics` | 11 |
| `relatorios_evento.py` | `/relatorios` | 18 |
| `reports.py` | `/reports` | 2 |
| `exports.py` | `/exports` | 2 |
| `audit.py` | `/audit` | 14 |
| `event_config.py` | `/event-config` | 12 |
| `settings.py` | `/settings` | 4 |
| `pessoas.py` | `/pessoas` | 3 |
| `pix.py` | `/pix` | 7 |
| `backup.py` | `/backup` | 9 |
| `main.py` | `/`, `/health`, `/_health` | 3 |

As classes do banco estão no [Diagrama de classes](Diagrama-de-classes).

## Como funciona por dentro

- **Autenticação:** `POST /api/v1/auth/token` cria uma linha em `user_sessions` e devolve um JWT com `sub` (username), `role` e `jti` (id da sessão). O JWT não tem `exp`; a validade é a sessão: mais de `IDLE_TIMEOUT_MINUTES` (padrão 10) sem chamadas → 401 e a sessão é apagada. Cada chamada autenticada renova a sessão.
- **Autorização:** `get_current_user` (qualquer usuário ativo) ou `require_admin` (papel `admin`). Operador só enxerga os próprios logs de auditoria.
- **Evento ativo:** `get_db` prende a sessão do banco ao evento ativo. Todo SELECT do ORM nos modelos com `evento_id` é filtrado por esse evento e todo registro novo é carimbado com ele (`app/core/event_scope.py`). Para ler fora do evento: `.execution_options(all_events=True)`. Perfis sem evento são globais.
- **Soft delete:** clientes, produtos e usuários são desativados (`is_active=false`), nunca apagados; vendas são canceladas (`is_cancelled=true`) devolvendo saldo e estoque.
- **Auditoria:** `app/services/audit.py` grava quem fez o quê, com valores antes/depois. Reposição, movimentação de saldo e venda avulsa ficam só nas próprias tabelas.
- **Migrações:** sem Alembic na prática. `models.Base.metadata.create_all` cria tabelas novas e `app/core/schema_migrations.py` adiciona colunas que faltam a cada subida.
- **Horários:** gravados no horário local do servidor (`TZ=America/Sao_Paulo` no Docker).


Veja também: [Referência da API](Referencia-da-API) · [Instalação e execução](Instalacao-e-execucao) · [Arquitetura](Arquitetura)
