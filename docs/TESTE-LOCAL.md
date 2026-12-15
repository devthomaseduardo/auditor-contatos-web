# Teste local passo a passo

Guia para ver a varredura funcionando de ponta a ponta na sua máquina, usando as páginas de exemplo da pasta `teste/`. Volte ao [README](../README.md) para a visão geral.

## Rodando localmente sem Docker

Crie e ative o ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Configure o banco para teste rápido com SQLite:

```bash
export DATABASE_URL=sqlite+pysqlite:///auditor_demo.db
```

Crie as tabelas:

```bash
python -m auditor.criar_banco
```

Suba a API:

```bash
uvicorn auditor.api:app --reload --port 8010
```

Acesse:

- API: `http://127.0.0.1:8010`
- Swagger: `http://127.0.0.1:8010/docs`

Se a porta `8010` estiver ocupada, use outra porta:

```bash
uvicorn auditor.api:app --reload --port 8020
```

## Teste controlado local

O diretório `teste/` contém páginas HTML simples para demonstrar o crawler sem depender de uma empresa real.

Esse teste mostra:

- URL inicial processada;
- descoberta de link para página de contato;
- extração de e-mails, telefones, WhatsApp e redes sociais;
- deduplicação de contatos repetidos;
- gravação no banco;
- consulta via API.

Terminal 1: suba o site de teste.

```bash
python -m http.server 8765 -d teste
```

Terminal 2: suba a API.

```bash
source .venv/bin/activate
export DATABASE_URL=sqlite+pysqlite:///auditor_demo.db
python -m auditor.criar_banco
uvicorn auditor.api:app --reload --port 8010
```

Terminal 3: execute a varredura pela API.

```bash
VARREDURA_ID=$(curl -s -X POST http://127.0.0.1:8010/varreduras \
  -H 'Content-Type: application/json' \
  -d '{"url":"http://127.0.0.1:8765/index.html"}' | jq -r '.id')

echo "Varredura criada: $VARREDURA_ID"
```

Aguarde alguns segundos e consulte o resultado:

```bash
sleep 4

curl -s "http://127.0.0.1:8010/varreduras/$VARREDURA_ID" | jq
```

Consulte os contatos encontrados:

```bash
curl -s "http://127.0.0.1:8010/varreduras/$VARREDURA_ID/contatos" | jq
```

Resultado esperado no teste local:

```json
{
  "status": "concluida",
  "quantidade_paginas": 2,
  "quantidade_contatos": 8,
  "erro": null
}
```

Contatos esperados:

```json
[
  {
    "tipo": "email",
    "valor": "contato@empresateste.com.br",
    "email": "contato@empresateste.com.br",
    "pagina_origem": "http://127.0.0.1:8765/index.html"
  },
  {
    "tipo": "telefone",
    "valor": "+551140028922",
    "email": null,
    "pagina_origem": "http://127.0.0.1:8765/index.html"
  },
  {
    "tipo": "instagram",
    "valor": "https://www.instagram.com/empresa.teste",
    "email": null,
    "pagina_origem": "http://127.0.0.1:8765/index.html"
  },
  {
    "tipo": "email",
    "valor": "comercial@empresateste.com.br",
    "email": "comercial@empresateste.com.br",
    "pagina_origem": "http://127.0.0.1:8765/contato.html"
  },
  {
    "tipo": "email",
    "valor": "suporte@empresateste.com.br",
    "email": "suporte@empresateste.com.br",
    "pagina_origem": "http://127.0.0.1:8765/contato.html"
  },
  {
    "tipo": "telefone",
    "valor": "+5511912345678",
    "email": null,
    "pagina_origem": "http://127.0.0.1:8765/contato.html"
  },
  {
    "tipo": "whatsapp",
    "valor": "+5511912345678",
    "email": null,
    "pagina_origem": "http://127.0.0.1:8765/contato.html"
  },
  {
    "tipo": "linkedin",
    "valor": "https://www.linkedin.com/company/empresa-teste",
    "email": null,
    "pagina_origem": "http://127.0.0.1:8765/contato.html"
  }
]
```

## Teste de erro

Use uma página inexistente no site local:

```bash
ERRO_ID=$(curl -s -X POST http://127.0.0.1:8010/varreduras \
  -H 'Content-Type: application/json' \
  -d '{"url":"http://127.0.0.1:8765/nao-existe.html"}' | jq -r '.id')

sleep 3

curl -s "http://127.0.0.1:8010/varreduras/$ERRO_ID" | jq
```

Resultado esperado:

```json
{
  "status": "erro",
  "quantidade_paginas": 0,
  "quantidade_contatos": 0,
  "erro": "HTTP 404 ao acessar http://127.0.0.1:8765/nao-existe.html"
}
```

Esse teste comprova que falhas não ficam silenciosas: a varredura termina com `status = erro` e mensagem persistida no banco.

## Teste com domínio real autorizado

Use apenas um domínio próprio, de cliente ou com autorização explícita.

Exemplo usando a API online:

```bash
BASE_URL=https://auditor-contatos-web.onrender.com

VARREDURA_ID=$(curl -s -X POST "$BASE_URL/varreduras" \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://thomaseduardo.com.br"}' | jq -r '.id')

echo "Varredura criada: $VARREDURA_ID"

sleep 8

curl -s "$BASE_URL/varreduras/$VARREDURA_ID" | jq
curl -s "$BASE_URL/varreduras/$VARREDURA_ID/contatos" | jq
```

Exemplo usando a API local:

```bash
VARREDURA_ID=$(curl -s -X POST http://127.0.0.1:8010/varreduras \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://thomaseduardo.com.br"}' | jq -r '.id')

echo "Varredura criada: $VARREDURA_ID"

sleep 8

curl -s "http://127.0.0.1:8010/varreduras/$VARREDURA_ID" | jq
curl -s "http://127.0.0.1:8010/varreduras/$VARREDURA_ID/contatos" | jq
```

O resultado pode variar conforme o site, `robots.txt`, redirecionamentos e disponibilidade do domínio.

## Testando o spider diretamente

Também é possível rodar o Scrapy sem passar pela API:

```bash
export DATABASE_URL=sqlite+pysqlite:///auditor_demo.db
python -m auditor.criar_banco
scrapy crawl contatos -a url=http://127.0.0.1:8765/index.html
```

Esse modo é útil para depurar o crawler, mas a demonstração principal do projeto deve passar pela API, porque ela mostra histórico, background task e endpoints.

