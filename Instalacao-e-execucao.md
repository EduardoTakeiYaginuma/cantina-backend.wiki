# Instalação e execução

## Local

Pré-requisito: Python 3.11. A partir da pasta do repositório (o banco padrão é `./data/cantina.db`, relativo a ela):

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

- API: `http://localhost:8000/api/v1` · Swagger: `/docs` · ReDoc: `/redoc` · OpenAPI: `/openapi.json` · Saúde: `/health`
- Na primeira subida o backend cria as tabelas, aplica as migrações, cria o usuário `admin` / `admin123` (troque a senha) e anuncia `cantina.local` na rede.

## Variáveis de ambiente

Todas opcionais; podem ir num arquivo `.env`.

| Variável | Padrão | Para que serve |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./data/cantina.db` | Banco de dados |
| `SECRET_KEY` | `your-secret-key-here` | Assinatura do JWT (**defina uma própria**) |
| `ALGORITHM` | `HS256` | Algoritmo do JWT |
| `IDLE_TIMEOUT_MINUTES` | `10` | Minutos sem uso até a sessão expirar |
| `BACKUP_DIR` | `./backups` | Pasta dos backups |
| `FRONTEND_PORT` | `8080` | Porta do front mostrada em Configurações > Rede |
| `LOCAL_HOSTNAME_ENABLED` | `true` | Anunciar `http://cantina.local` (mDNS). No Docker, exige o modo host |
| `HOST`, `PORT` | `0.0.0.0`, `8000` | Só ao rodar com `python main.py` |

## Docker

O sistema completo (API + interface) sobe com um `docker-compose.yaml` colocado na pasta que contém os dois repositórios (`cantina-backend/` e `cantina-swift-flow/`):

```yaml
services:
  cantina-api:
    image: ${DOCKERHUB_USER:-mateusken}/cantina-backend:${TAG:-latest}
    build:
      context: ./cantina-backend
    container_name: cantina-backend
    network_mode: host   # usa a rede do computador; a API responde na porta 8000
    volumes:
      - ./cantina-backend/data:/app/data
      - ./cantina-backend/backups:/app/backups
    environment:
      - PYTHONUNBUFFERED=1
      - TZ=America/Sao_Paulo
      - FRONTEND_PORT=80
      - LOCAL_HOSTNAME_ENABLED=true
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]

  cantina-swift-flow:
    image: ${DOCKERHUB_USER:-mateusken}/cantina-swift-flow:${TAG:-latest}
    build:
      context: ./cantina-swift-flow
    container_name: cantina-swift-flow
    ports:
      - "80:8080"
    depends_on:
      - cantina-api
```

```bash
docker compose build   # gera as imagens a partir do código local
docker compose up -d   # sistema em http://localhost (API em :8000)
```

O backend usa `network_mode: host` para enxergar o IP real da máquina e anunciar o nome `.local`. Isso vale para servidor Linux; no Docker Desktop (Windows/Mac) é preciso ativar o modo host nas configurações dele.

Os dados ficam fora do container, em `cantina-backend/data/` e `cantina-backend/backups/`. As imagens publicadas no Docker Hub podem estar atrás do código: use `docker compose build` para ter as mudanças mais recentes.

## Banco de demonstração (dados fictícios)

Para testar sem tocar no banco real, suba um segundo backend apontando para outro arquivo e rode o seed:

```powershell
$env:DATABASE_URL="sqlite:///./data/demo.db"; $env:BACKUP_DIR="./data/demo-backups"; $env:LOCAL_HOSTNAME_ENABLED="false"
.venv\Scripts\python.exe -m uvicorn main:app --port 8011
```

```powershell
.venv\Scripts\python.exe scripts\seed_demo.py http://127.0.0.1:8011
```

O seed cria um evento com 2 semanas, 11 clientes, 11 produtos (um com sabores, um desativado), operadores `caixa1`/`caixa2` (senha `caixa123`), vendas, vendas avulsas, reposições e uma baixa. Recusa rodar se o banco já tiver evento.

## Conferir a contagem de rotas

```powershell
.venv\Scripts\python.exe -c "import main; from fastapi.routing import APIRoute; print(sum(len(r.methods) for r in main.app.routes if isinstance(r, APIRoute)))"
```

Deve imprimir `170` (em 29/11/2026).


Veja também: [Referência da API](Referencia-da-API) · [Instalação e execução](Instalacao-e-execucao) · [Arquitetura](Arquitetura)
