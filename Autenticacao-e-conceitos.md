# Autenticação e conceitos

## Como ler a referência

- **Base:** `http://<servidor>:8000/api/v1`. Só `/`, `/health` e `/_health` ficam fora desse prefixo.
- **Acesso:** *Público* = sem token · *Logado* = qualquer usuário autenticado (admin ou operador) · *Admin* = só papel `admin` (operador recebe 403).
  A coluna reflete o que o código exige (dependências `get_current_user` / `require_admin`).
- **Respostas:** o nome em `código` é um schema listado no fim do documento. "JSON" = objeto sem schema declarado.
- **Erros:** `{"detail": "mensagem"}` com 400 (regra de negócio), 401 (sem token / sessão expirada), 403 (sem permissão), 404 (não encontrado), 409 (conflito) e 422 (validação do corpo/parâmetros).
- Algumas rotas terminam com barra (`/sales/`, `/guest-sales/`, `/event-config/`). Chamar sem a barra devolve um redirecionamento 307.

## Autenticação

1. **Login:** `POST /api/v1/auth/token` com formulário `username` + `password`. Resposta: `{"access_token": "...", "token_type": "bearer"}`.
2. **Uso:** enviar `Authorization: Bearer <token>` em todas as chamadas.
3. **Expiração por ociosidade:** o token JWT não tem data de validade própria. Cada login cria uma sessão no banco (`user_sessions`) e o token aponta para ela (`jti`). Toda chamada autenticada renova o "último uso" da sessão. Se passarem mais de `IDLE_TIMEOUT_MINUTES` (padrão **10 minutos**) sem nenhuma chamada, a próxima recebe **401 `Session expired due to inactivity`** e a sessão é apagada.
   O front espelha isso: guarda o horário da última chamada à API no navegador e desloga sozinho após 10 minutos sem requisições (o timer é compartilhado entre abas).
4. **Não existe rota de logout:** sair do sistema apenas descarta o token no navegador; a sessão expira sozinha.
5. **Papéis:** `admin` e `operador`. O operador faz quase tudo (vendas, clientes, produtos, estoque, relatórios); só não gerencia usuários, não vê a atividade dos outros usuários, não muda a aparência nem a chave Pix.
6. **Usuário inicial:** na primeira subida o backend cria `admin` / `admin123` (admin, global). Troque a senha.

Exemplo:

```bash
curl -X POST http://localhost:8000/api/v1/auth/token -d "username=admin&password=admin123"
curl http://localhost:8000/api/v1/produtos -H "Authorization: Bearer <token>"
```

## Conceitos do sistema

**Evento ativo.** Tudo acontece dentro de um evento (um acampamento, uma temporada). Só um evento fica ativo por vez. Clientes, produtos, grupos de sabores, vendas, vendas avulsas, reposições, contagens, baixas, movimentações de saldo, cobranças Pix, lotes de importação e logs de auditoria carregam um `evento_id`, e **toda consulta da API só enxerga os registros do evento ativo** (filtro automático em `app/core/event_scope.py`); todo registro novo é gravado no evento ativo. Trocar o evento ativo "troca o banco inteiro" do ponto de vista das telas. Sem nenhum evento ativo, o front só libera Configurações > Evento. As rotas de `/relatorios` aceitam `evento_id` para olhar eventos anteriores.

**Perfis por evento.** Um usuário pode ser **global** (`evento_id` vazio, entra em qualquer evento) ou preso a um evento. Perfil de outro evento não consegue logar enquanto o evento dele não for o ativo (403). O `admin` padrão é global. O username é único no sistema todo. Ao criar um perfil com um nome que já existe em outro evento, ou que está desativado, dá para **religar** a conta antiga ao evento ativo em vez de criar outra. O perfil guarda também o **nome completo**.

**Tipo do evento.** `acampamento` (padrão) ou `generico`. Muda a regra de saldo negativo (abaixo).

**Semanas.** Um evento tem de 1 a 10 semanas (`num_semanas`), cada uma com nome opcional (ex.: "Juniores", "Adolescentes") e seus próprios quartos. A **semana atual** (`semana_atual`) é escolhida em Configurações > Evento. Cliente novo entra sempre na semana atual; as listas de clientes filtram por semana (a equipe aparece em todas).

**Tipos de cliente e saldo negativo.** Cliente é `acampante` ou `equipe`. Cada cliente tem um saldo pré-pago; a venda debita o saldo.
- `acampante` em evento `acampamento`: não pode ficar negativo (venda/débito recusados com 400 "Saldo insuficiente").
- `equipe`: pode ficar com saldo negativo (compra "fiado" e acerta depois).
- Em evento `generico`, qualquer cliente pode ficar negativo.
O campo `allow_negative_balance` da resposta do cliente já traz essa regra calculada.

**Produto ativo / inativo.** `DELETE /produtos/{id}` não apaga: marca `is_active=false`. Produto inativo some da venda e das listas padrão (`active_only=true`), mas continua nos relatórios e no histórico; tentar vendê-lo dá 400. `POST /produtos/{id}/activate` reativa. O mesmo vale para clientes (`DELETE` desativa, `PATCH .../activate` reativa) e usuários.

**Estoque contado / não contado.** Produto "contado" valida estoque na venda (400 se faltar). Produto "não contado" vende sem validar e pode ficar negativo, até alguém registrar uma contagem. Reposições (`restock`), contagens e baixas (perdas) ficam registradas e aparecem em Produtos > Histórico de estoque.

**Produto com sabores.** Um grupo (`/produto-grupos`) cria um produto por sabor, chamado "<produto> - <sabor>", cada um com estoque próprio e o mesmo preço.

**Observação na venda.** `observacao` é um texto livre opcional (até 500 caracteres na tela) em `POST /sales/` e `POST /guest-sales/`. Vazio vira `null`. Aparece no detalhe da venda, no histórico de compras do cliente e nos relatórios.

**Venda avulsa.** Venda sem cliente cadastrado, paga na hora. Não mexe em saldo; baixa o estoque e pode registrar o valor pago e o troco.

**Cancelamento.** Vendas não são apagadas: `DELETE /sales/{id}` e `POST /guest-sales/{id}/cancel` marcam como canceladas (com motivo), devolvem o estoque e, na venda de cliente, o saldo.

**Pessoa.** Para reconhecer a mesma pessoa em eventos diferentes, cada cliente aponta para uma "pessoa" (`pessoa_id`). É o que alimenta "Outros eventos" no detalhe do cliente.

**Auditoria.** Criação, edição, ativação/desativação, mudança de preço, contagem e baixa de estoque, venda a cliente (e o cancelamento) e troca de senha geram log com quem fez e os valores antes/depois. Reposição, crédito/débito de saldo e venda avulsa ficam nas próprias tabelas, com autor e data, sem log de auditoria.




Veja também: [Referência da API](Referencia-da-API) · [Instalação e execução](Instalacao-e-execucao) · [Arquitetura](Arquitetura)
