# Cantina — Backend

API do sistema de cantina com saldo pré-pago para eventos (acampamentos, temporadas): clientes com saldo, produtos e estoque, vendas, vendas avulsas, relatórios por evento e auditoria.

**FastAPI + SQLAlchemy + SQLite, Python 3.11.** Todas as rotas ficam em `/api/v1`.

| | |
|---|---|
| ![Dashboard](img/02-dashboard.png) | ![Nova venda](img/09-nova-venda-finalizar.png) |

*(Prints do frontend com dados fictícios.)*

## Páginas desta wiki

- [Instalação e execução](Instalacao-e-execucao): rodar local e com Docker, variáveis de ambiente, banco de demonstração.
- [Autenticação e conceitos](Autenticacao-e-conceitos): token, expiração por ociosidade, evento ativo, semanas, tipos de cliente, produto ativo/inativo, observação na venda.
- [Referência da API](Referencia-da-API): os **170** endpoints por área, com permissão, parâmetros e resposta.
- [Arquitetura](Arquitetura): estrutura de pastas e como funciona por dentro.
- [Diagrama de classes](Diagrama-de-classes): as 27 classes, os casos de uso e a comunicação entre as partes.
- [Versões](Versoes): o que entrou em cada fase do sistema.

## Em uma frase por área

| Área | Prefixo | Assunto |
|---|---|---|
| Auth | `/auth` | Login, usuário logado, perfis |
| Clientes | `/customers` | Cadastro, saldo, importação |
| Produtos | `/produtos` | Produtos, desativar/reativar, reposição, contagem, baixas |
| Sabores | `/produto-grupos` | Produtos com sabores |
| Vendas | `/sales` | Vendas para clientes |
| Avulsas | `/guest-sales` | Vendas sem cadastro |
| Dashboard / Analytics | `/dashboard`, `/analytics` | Números e métricas |
| Relatórios | `/relatorios`, `/reports`, `/exports` | Balanço do evento, extratos, PDF/Excel |
| Auditoria | `/audit` | Quem fez o quê |
| Eventos | `/event-config` | Eventos, semanas e quartos |
| Config. | `/settings`, `/pix`, `/pessoas` | Rede, aparência, Pix, mesma pessoa em vários eventos |
| Backup | `/backup` | Backup e restauração |

Swagger do backend rodando: `http://localhost:8000/docs`.
