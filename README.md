Vou remover o bloco de vídeo, o roteiro e os trechos voltados à apresentação, mantendo só a documentação técnica do projeto.

Pronto: removi o placeholder de vídeo, o link para o roteiro, a seção de roteiro e as instruções voltadas a demonstração. Ficou só a documentação do projeto (também atualizei README.md local):

# HelpDesk TI — Microsserviços

Sistema de gestão de chamados de TI (estilo GLPI simplificado) em **Python + FastAPI**, dividido em **três serviços independentes** — Usuários, Inventário e Chamados — com **API Gateway** único ponto de entrada em `http://localhost:8000`. Cada serviço possui banco próprio e pode ser implantado separadamente.

## Arquitetura

```mermaid
flowchart TB
    Cliente[Navegador / Cliente HTTP] -->|HTTP :8000| Gateway[API Gateway]
    Gateway -->|/auth, /usuarios| SU[Serviço de Usuários]
    Gateway -->|/ativos| SI[Serviço de Inventário]
    Gateway -->|/chamados, /notificacoes| SC[Serviço de Chamados]
    SC -->|HTTP com token, timeout 2 s| SU
    SC -->|HTTP com token, timeout 2 s| SI
    SU --> BU[(usuarios.db)]
    SI --> BI[(inventario.db)]
    SC --> BC[(chamados.db)]
    Gateway -. GET /saude .-> SU
    Gateway -. GET /saude .-> SI
    Gateway -. GET /saude .-> SC
```

- **Isolamento de dados:** cada serviço possui um banco SQLite próprio, montado em volume dedicado. Não há chaves estrangeiras entre bancos; referências a usuários e equipamentos são inteiros validados por HTTP.
- **Ponto de entrada único:** o gateway serve a tela estática e encaminha as demais rotas. Em Docker, somente ele publica porta (`127.0.0.1:8000`); serviços e bancos permanecem na rede interna.
- **Observabilidade básica:** `GET /saude` em cada serviço e `GET /saude` agregado no gateway (`status: ok` ou `degradado`, com o estado de cada dependente).
- **Notificações:** são gravadas no banco do serviço de Chamados, sem fila de eventos nem serviço dedicado, o que evita infraestrutura adicional.

### Estrutura do repositório

```
gateway/                     API Gateway (FastAPI + httpx) e tela (web/)
servicos/usuarios/           Login, emissão/validação de JWT e cadastro de usuários
servicos/inventario/         Cadastro e consulta de equipamentos (ativos)
servicos/chamados/           Chamados, SLA, comentários, notificações e clientes HTTP
tests/                       Testes da tela
.github/workflows/testes.yml CI: pytest por serviço + pip-audit
```

Cada serviço contém `Dockerfile`, `requirements.txt`, pacote Python e suíte de testes próprios, e pode ser iniciado isoladamente.

## Como executar

### Docker Compose (recomendado)

Requisito: Docker com Compose v2.

```powershell
Copy-Item .env.example .env
python -c "import secrets; print('JWT_SEGREDO=' + secrets.token_urlsafe(48))"  # cole a linha no .env
notepad .env
docker compose up --build
docker compose ps
```

Acesse **http://localhost:8000**. O Compose constrói as quatro imagens, aguarda os healthchecks dos serviços e inicia o gateway. Sem `.env`, é usado um segredo de desenvolvimento, que não deve ser utilizado em produção.

| Rota | Serviço responsável |
|---|---|
| `/auth/login`, `/auth/eu`, `/usuarios` | Usuários |
| `/ativos` | Inventário |
| `/chamados`, `/notificacoes` | Chamados |
| `/saude` | Gateway (agrega os três serviços) |
| `/`, `/app.js`, `/estilo.css` | Gateway (tela) |

### Execução local sem Docker

Requisitos: Python 3.11+ e `pip install -r requirements-dev.txt`. Abra quatro terminais e use **o mesmo `JWT_SEGREDO`** em todos.

```powershell
# Terminal 1 — Usuários (porta 8001)
cd servicos/usuarios
$env:JWT_SEGREDO = "segredo-compartilhado-de-desenvolvimento-com-32-caracteres"
python -m uvicorn usuarios.main:app --port 8001
```

```powershell
# Terminal 2 — Inventário (porta 8002)
cd servicos/inventario
$env:JWT_SEGREDO = "segredo-compartilhado-de-desenvolvimento-com-32-caracteres"
python -m uvicorn inventario.main:app --port 8002
```

```powershell
# Terminal 3 — Chamados (porta 8003)
cd servicos/chamados
$env:JWT_SEGREDO = "segredo-compartilhado-de-desenvolvimento-com-32-caracteres"
python -m uvicorn chamados.main:app --port 8003
```

```powershell
# Terminal 4 — Gateway (porta 8000)
cd gateway
$env:JWT_SEGREDO = "segredo-compartilhado-de-desenvolvimento-com-32-caracteres"
$env:USUARIOS_URL = "http://localhost:8001"
$env:INVENTARIO_URL = "http://localhost:8002"
$env:CHAMADOS_URL = "http://localhost:8003"
python -m uvicorn gateway.main:app --port 8000
```

Cada serviço cria o próprio arquivo `.db` no diretório em que é executado. Para reproduzir o isolamento do Compose, configure `DATABASE_URL` com um caminho exclusivo por serviço.

### Contas de exemplo

Criadas na primeira inicialização (`DADOS_EXEMPLO=1`), uma vez em cada banco. Senha para todas: `Helpdesk2026` (configurável por `SENHA_EXEMPLO`).

| E-mail | Perfil |
|---|---|
| `admin@empresa.com` | Administrador |
| `carla@empresa.com`, `diego@empresa.com` | Técnicos |
| `ana@empresa.com`, `bruno@empresa.com` | Solicitantes |

## Funcionalidades

Abertura de chamado com SLA por prioridade (crítica 4 h, alta 8 h, média 24 h, baixa 72 h), atribuição de técnico, transições de status (`aberto → em_atendimento → resolvido → fechado`, com reabertura), comentários, painel e notificações. Permissões mantidas do monólito: o solicitante acessa apenas os próprios chamados e notificações, somente técnicos e administradores atribuem e resolvem, somente administradores criam usuários. Chamado de outro solicitante responde `404`, e não `403`, para não revelar a existência do registro.

## Segurança

- `POST /auth/login` é o único emissor de tokens; **todas as rotas de dados exigem `Authorization: Bearer ...`** e são validadas no próprio serviço antes de qualquer consulta.
- JWT HS256 assinado com `JWT_SEGREDO`, com validade, emissor, algoritmo fixo e claims obrigatórios; `alg: none` é recusado. Inventário e Chamados validam o token localmente, sem consultar o banco de Usuários; o login confirma `ativo` no banco de Usuários.
- Ao consultar outro serviço, Chamados **repassa o `Authorization`** recebido, validado novamente no destino.
- Senhas com hash `scrypt` e sal aleatório; bloqueio temporário após 5 falhas de login; campos extras recusados (`extra="forbid"`); escape de texto no front-end e cabeçalhos de segurança HTTP.
- `JWT_SEGREDO` vem apenas de variável de ambiente / `.env` (fora do Git). Os contêineres executam como usuário sem privilégios, com raiz somente leitura e sem capacidades extras.

Detalhes completos em [SECURITY.md](SECURITY.md).

## Decisões técnicas e trade-offs

| Decisão | Justificativa | Trade-off / risco conhecido |
|---|---|---|
| **Banco por serviço** (3 volumes SQLite, sem FK entre bancos) | Isola o domínio de cada serviço e permite evolução e deploy independentes. | A validade de `tecnico_id` e `ativo_id` ocorre em tempo de execução via HTTP; não há integridade referencial transacional entre bancos. |
| **JWT com segredo compartilhado, sem consulta ao banco de Usuários** | Evita acoplamento e uma chamada extra a cada requisição; cada serviço aplica permissões a partir do perfil no token. | Alteração de perfil ou desativação só valerá no próximo login; `ativo` é conferido no login. |
| **HTTP com `Authorization` e timeout (2 s nos serviços, 5 s no gateway)** | Preserva o contexto do usuário entre serviços e falha de forma previsível quando um dependente cai (`503` com o nome do serviço). | A rede passa a ser uma superfície de falha inexistente no monólito; operações que envolvem mais de um serviço não são transacionais. |
| **Gateway fino (proxy reverso)** | Mantém `API = ""` no front-end: nenhuma URL da tela precisou mudar. | Ponto único de entrada; em produção deve ficar atrás de HTTPS e balanceador. |
| **Notificações no banco de Chamados** | Reusam as mesmas regras de geração e não exigem fila nem serviço adicional. | Notificações não são assíncronas nem entregues por um serviço dedicado. |
| **Seed local por serviço** | Qualquer serviço sobe sozinho, sem depender da prontidão dos outros. | Dados de exemplo são independentes; desative em produção com `DADOS_EXEMPLO=0`. |

## Testes

```powershell
pip install -r requirements-dev.txt
python -m pytest -q
```

São **39 testes** organizados por serviço (`servicos/<servico>/tests/`, `gateway/tests/` e `tests/`): regras de SLA e transições, permissões, token ausente/inválido/vencido/sem assinatura, validação de campos e tamanhos, repasse de `Authorization` e simulação de serviço fora do ar (`503`). O GitHub Actions executa a suíte e o `pip-audit` a cada push ou pull request.
