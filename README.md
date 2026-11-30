# Sistema financeiro

Painel e API para gestão financeira (Python), com interface em Streamlit/`painel.html`, API em `api.py` e execução via Docker ou Railway.

## Stack

- Python (API + painel)
- Streamlit (configuração em `.streamlit/`)
- Docker e Docker Compose
- Railway (`railway.toml`)

## Como executar

### Com Docker Compose

```bash
docker compose up --build
```

Siga as portas definidas em `docker-compose.yml`.

### Local

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
source .venv/bin/activate
pip install -r requirements.txt
```

Suba a API (`api.py`) e o painel (`app.py`) conforme os scripts em `scripts/` ou as instruções do `Dockerfile`.

## Estrutura

```
api.py              API
app.py              painel
painel.html         interface
financeiro/         módulo de domínio
data/               dados locais (não versionar informações sensíveis)
Dockerfile
docker-compose.yml
requirements.txt
```

Não commite senhas, tokens ou bases com dados reais. Use variáveis de ambiente.
