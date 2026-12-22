# Pudimcoin Mining Pool (Miningcore)

Fork do [`bitweb-project/miningcore`](https://github.com/bitweb-project/miningcore) (baseado em [`oliverw/miningcore`](https://github.com/oliverw/miningcore), `.NET 10`) configurado exclusivamente para a **Pudimcoin** (`Scrypt`), com suporte a **Docker** em **x86_64** e **ARM64** (`aarch64`).

A interface web fica no repositório complementar [`pudimcoin/miningcore-ui`](https://github.com/pudimcoin/miningcore-ui).

---

## Como subir no servidor (Linux x86_64 / ARM64)

### Pré-requisitos
- Docker + Docker Compose (`docker compose`)
- Um nó `pudimcoind` sincronizado com RPC habilitado (`server=1`, `rpcuser`, `rpcpassword`, `rpcallowip`) e uma **carteira exclusiva e limpa** para a pool (sem NFTs nem `@handles`)

### 1. Clonar os dois repositórios lado a lado

```bash
mkdir -p ~/pudim-pool && cd ~/pudim-pool
git clone https://github.com/pudimcoin/miningcore.git
git clone https://github.com/pudimcoin/miningcore-ui.git
```

### 2. Configurar variáveis e a pool

```bash
cd ~/pudim-pool/miningcore
cp .env.example .env
cp examples/pudimcoin_pool.json config.json
```

Edite os dois arquivos:
- **`.env`**: defina uma senha forte em `POSTGRES_PASSWORD`. Se quiser expor a UI direto na porta 80, ajuste `POOL_UI_PORT=80`.
- **`config.json`**:
  - `persistence.postgres.password`: a mesma senha definida no `.env` (`host` já vem como `"postgres"`).
  - `pools[0].address`: endereço da carteira limpa da pool.
  - `pools[0].daemons[0]`: `user`, `password` e `port` RPC do seu `pudimcoind` (`host` já vem como `"host.docker.internal"` para alcançar o daemon rodando no host Linux).

> **Segurança:** nunca comite `.env` nem `config.json` (ambos já estão no `.gitignore`).

### 3. Subir PostgreSQL + Miningcore + UI

```bash
docker compose up -d --build
```

No primeiro build o Docker compila o `.NET 10` e a biblioteca nativa `libmultihash.so` para a arquitetura do servidor (funciona em `x86_64` e `ARM64`).

- **Painel Web (UI):** `http://SEU_IP:8080` (ou a porta definida em `POOL_UI_PORT`)
- **Documentação da API:** `http://SEU_IP:8080/api.html`
- **Logs:** `docker compose logs -f miningcore`

---

## Portas e Firewall (Oracle Cloud / UFW)

- **Abrir para o público:**
  - `8080` (ou `80`/`443` se usar proxy/HTTPS) — UI + API/WebSocket
  - `3008`, `3032`, `3256` (TCP) — Stratum dos mineradores
- **Manter fechadas (uso interno apenas):**
  - `4000` (API direta — já ligada apenas em `127.0.0.1`)
  - `5432` (PostgreSQL)
  - `8332` (RPC do `pudimcoind`)

---

## Atualizar

```bash
# Backend + Docker
cd ~/pudim-pool/miningcore
git pull
docker compose up -d --build

# Frontend (estático — atualiza imediatamente)
cd ~/pudim-pool/miningcore-ui
git pull
```

## Parar / Reiniciar

```bash
cd ~/pudim-pool/miningcore
docker compose down        # para os containers (mantém os dados do Postgres)
docker compose restart     # reinicia os serviços
```

---

## Configuração da Pudimcoin

- Definição única em `src/Miningcore/coins.json`: **`pudimcoin`** (`PUDIM`, `Scrypt`, `bechPrefix: "pudim"`, `coinbaseMinConfirmations: 50`, `shareMultiplier: 65536`).
- `getblocktemplate` envia `rules: ["segwit", "mweb"]` (exigido pelo RPC herdado do Litecoin Core `v0.21.5.8`, mesmo com `DEPLOYMENT_MWEB = NEVER_ACTIVE`).

---

## Licença

MIT — veja [LICENSE](LICENSE). Créditos ao [Miningcore](https://github.com/oliverw/miningcore) e ao [fork Bitweb](https://github.com/bitweb-project/miningcore).
