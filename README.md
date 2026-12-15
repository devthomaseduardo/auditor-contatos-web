# Auditor de Contatos Web

> **Nome proposto: Garimpo.** O projeto entra num site e garimpa os contatos públicos que estão espalhados pelas páginas. O repositório continua como `auditor-contatos-web` até a troca ser aprovada.

API em Python que recebe o endereço de um site, visita as páginas públicas desse mesmo domínio e encontra os contatos que estão visíveis: e-mails, telefones, links de WhatsApp e perfis em redes sociais. Cada varredura fica registrada no banco, com a situação, quantas páginas foram lidas, quantos contatos foram achados e de qual página veio cada um.

Foi feito como MVP de portfólio para mostrar um fluxo de backend completo: crawler, API, execução em segundo plano, banco, tratamento de erro, Docker e testes.

- API publicada: <https://auditor-contatos-web.onrender.com>
- Documentação interativa: <https://auditor-contatos-web.onrender.com/docs>

O plano gratuito do Render desliga a API depois de alguns minutos parada, então o primeiro acesso pode demorar.

## O que ele faz

- Recebe uma URL em `POST /varreduras` e responde na hora com o número da varredura (código 202).
- Visita a página inicial e segue só os links do mesmo domínio que parecem página de contato: `contato`, `contact`, `sobre`, `about`, `equipe`, `team`, `suporte`, `support`. No máximo 10 páginas por varredura.
- Extrai e normaliza:
  - e-mails (em minúsculas);
  - telefones brasileiros no formato `+55DDNNNNNNNN`;
  - links de WhatsApp (`wa.me` e `api.whatsapp.com`);
  - Instagram, LinkedIn, Facebook, YouTube, X (Twitter) e TikTok.
- Remove contatos repetidos dentro da varredura e guarda a página de origem de cada um.
- Registra falhas: erro HTTP, tempo esgotado (120 segundos) ou nenhuma página lida viram `status = erro` com a mensagem salva.
- Respeita o `robots.txt`, espera 1 segundo entre páginas e faz uma requisição por vez no domínio.

## Como funciona

```
POST /varreduras ──► cria Site (se novo) e Varredura "pendente"
        │
        └─► BackgroundTasks do FastAPI
                │
                └─► subprocesso: scrapy crawl contatos -a url=... -a varredura_id=...
                        │
                        ├─ spider: visita páginas e extrai contatos
                        ├─ pipeline: deduplica e grava Contato
                        └─ fim: atualiza páginas, contatos, status e horário
GET /varreduras/{id}           ◄── consulta a situação
GET /varreduras/{id}/contatos  ◄── lista os contatos
```

Situações possíveis: `pendente`, `em_andamento`, `concluida` e `erro`.

Banco (SQLAlchemy, PostgreSQL ou SQLite):

| Tabela | Guarda |
| :--- | :--- |
| `Site` | domínio e primeira URL usada |
| `Varredura` | site, URL inicial, situação, páginas, contatos, início, fim e erro |
| `Contato` | varredura, tipo, valor e página de origem |

## Rotas

| Método | Caminho | O que faz |
| :--- | :--- | :--- |
| `GET` | `/` | Redireciona para `/docs` |
| `GET` | `/health` | Saúde da API |
| `POST` | `/varreduras` | Cria uma varredura para `{ "url": "..." }` |
| `GET` | `/varreduras` | Lista todas as varreduras, da mais nova para a mais antiga |
| `GET` | `/varreduras/{id}` | Mostra uma varredura |
| `GET` | `/varreduras/{id}/contatos` | Lista os contatos de uma varredura |

Exemplos de pedido e resposta estão em [docs/API.md](docs/API.md), e a coleção do Postman em [docs/POSTMAN.md](docs/POSTMAN.md).

## Rodar

Com Docker (API e PostgreSQL):

```bash
cp .env.example .env
docker compose up --build
# http://localhost:8000/docs
```

Sem Docker, com SQLite:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL=sqlite+pysqlite:///auditor_demo.db
python -m auditor.criar_banco
uvicorn auditor.api:app --reload --port 8010
```

O passo a passo com as páginas de exemplo de `teste/`, o teste de erro e o spider rodando direto está em [docs/TESTE-LOCAL.md](docs/TESTE-LOCAL.md). A publicação no Render ou Railway está em [docs/DEPLOY.md](docs/DEPLOY.md).

Testes:

```bash
pytest
```

São 12 testes cobrindo extração e normalização, deduplicação no spider e no pipeline, criação e consulta de varredura, listagem de contatos e falha registrada com mensagem. O CI do GitHub roda flake8 e pytest com SQLite.

## Estrutura

```
auditor/
  api.py            # rotas FastAPI e execução em segundo plano
  database.py       # engine, sessão e criação das tabelas
  models.py         # Site, Varredura e Contato
  pipelines.py      # deduplicação e gravação dos contatos
  relatorio.py      # resumo da varredura gerado pelo spider
  settings.py       # configurações do Scrapy
  spiders/contatos.py
tests/              # pytest
teste/              # páginas HTML de exemplo para o teste local
docs/               # API, deploy, Postman e teste local
```

Tecnologias: Python 3.14, FastAPI, Scrapy, SQLAlchemy 2, PostgreSQL 17 (Psycopg 3), Pytest, Docker e Render.

## O que ele não faz

- **Não tem login nem limite de uso.** Qualquer pessoa pode pedir varredura de qualquer site na API publicada e ver o histórico e os contatos de todas as varreduras.
- **Não bloqueia endereços internos.** A API aceita `127.0.0.1` e outros endereços de rede interna, o que é útil no teste local mas perigoso na API publicada.
- **Não tem fila de verdade.** A varredura roda em segundo plano dentro do próprio processo da API. Se a API reiniciar no meio, a varredura fica presa em `em_andamento`.
- **Não lê páginas montadas por JavaScript.** O Scrapy só vê o HTML que o servidor entrega.
- **Não pagina as listas.** `GET /varreduras` devolve o histórico inteiro de uma vez.
- **Não apaga dados.** Contatos encontrados ficam guardados para sempre, sem rota de exclusão.
- **Não tem frontend.** A demonstração é feita pelo `/docs`.

## Uso responsável

Use só em sites seus, de clientes ou com autorização. Não use para spam, coleta em massa, páginas com login ou sites de terceiros sem permissão. Contatos de pessoas são dados pessoais pela LGPD.

## Planos atuais

Cada item tem uma issue aberta.

- Bloquear endereços internos e privados na API publicada.
- Proteger a criação de varreduras e o histórico com chave de acesso e limite de uso.
- Recuperar varreduras que ficaram presas em `em_andamento`.
- Paginação no histórico.
- Tirar os arquivos `__pycache__` do repositório.

## Planos futuros

- Fila de verdade (RQ, Celery ou Arq) com um worker separado da API.
- Exportação dos contatos em CSV.
- Prazo de retenção e rota para apagar varreduras, pensando na LGPD.
- Leitura opcional de páginas que dependem de JavaScript (Playwright).
- Painel web simples para criar e acompanhar varreduras.
