# Infraestrutura e deploy

Como as APIs chegam à VPS Hostinger e ficam no ar com HTTPS. Dados sensíveis (IP, IDs, domínio,
usuário SSH) ficam no **registro privado do usuário** — nunca nesta skill nem nos repositórios
públicos além do inevitável (o subdomínio público da API é, por natureza, público).

> Tudo aqui tem efeito externo: **confirmação explícita do usuário a cada passo**.

## 1. Arquitetura na VPS

```
internet → VPS :80/:443
         └─ nginx-proxy (container) — roteia por subdomínio
            ├─ acme-companion (container) — certificados Let's Encrypt automáticos
            ├─ api-fidelidade (container) → Neon
            └─ api-<outro>   (container) → Neon
```

- **nginx-proxy** (`nginxproxy/nginx-proxy`): descobre containers pela env `VIRTUAL_HOST` —
  nenhuma config de nginx é editada ao adicionar app. É nginx, como decidido, com automação.
- **acme-companion** (`nginxproxy/acme-companion`): emite e renova certificados para os hosts
  declarados em `LETSENCRYPT_HOST`.
- Rede docker compartilhada `web` — todos os containers entram nela.
- **Banco não vai container**: é Neon. A VPS só roda proxies e APIs.

## 2. Setup único da VPS (uma vez na vida)

Pré-requisito: acesso SSH à VPS (credenciais no registro privado). Passos:

1. Docker + plugin compose instalados; usuário de deploy no grupo `docker`.
2. `docker network create web`.
3. Diretório `/opt/proxy` com um `docker-compose.yml` de infra:

```yaml
services:
  nginx-proxy:
    image: nginxproxy/nginx-proxy:1.6-alpine
    ports: ['80:80', '443:443']
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - certs:/etc/nginx/certs
      - vhost:/etc/nginx/vhost.d
      - html:/usr/share/nginx/html
    networks: [web]
  acme:
    image: nginxproxy/acme-companion:2.5
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - certs:/etc/nginx/certs
      - vhost:/etc/nginx/vhost.d
      - html:/usr/share/nginx/html
      - acme:/etc/acme.sh
    networks: [web]
volumes: { certs: {}, vhost: {}, html: {}, acme: {} }
networks: { web: { external: true } }
```

4. Firewall: só 22/80/443 abertas (MCP da Hostinger ou ufw).
5. DNS: para cada API, um registro `A` de `api-<nome>.<domínio>` apontando para o IP da VPS
   (o domínio está no registro privado do usuário).

## 3. Chave SSH de deploy (uma vez)

1. Gere um par dedicado (`ssh-keygen -t ed25519 -C "github-actions-deploy"`) **sem senha**.
2. A pública vai para `~/.ssh/authorized_keys` do usuário de deploy na VPS.
3. A **privada** vai para o secret `VPS_SSH_KEY` de cada repositório de API — nunca em arquivo no repo.
4. Restrinja o que o usuário de deploy pode fazer (grupo docker, sem sudo irrestrito) conforme
   maturidade — no mínimo, documente a escolha na memória da infra.

## 4. Por API: CI/CD (`.github/workflows/deploy.yml`)

Fluxo: push na `main` → verify → imagem no GHCR → SSH na VPS → pull + up.

```yaml
name: deploy
on: { push: { branches: [main] } }
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npm run verify   # lint + typecheck + testes + build — testes usam banco efêmero do CI
  deploy:
    needs: verify             # só deploya com verify verde — decisão do usuário
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: ${{ github.actor }}, password: ${{ secrets.GITHUB_TOKEN }} }
      - run: docker build -t ghcr.io/ramersonrodrigues/<nome>-api:${{ github.sha }} -t ghcr.io/ramersonrodrigues/<nome>-api:latest .
      - run: docker push ghcr.io/ramersonrodrigues/<nome>-api --all-tags
      - uses: webfactory/ssh-agent@v0.9.0
        with: { ssh-private-key: ${{ secrets.VPS_SSH_KEY }} }
      - run: |
          ssh -o StrictHostKeyChecking=accept-new ${{ secrets.VPS_USER }}@${{ secrets.VPS_HOST }} \
            "cd /opt/<nome>-api && docker compose pull && docker compose up -d"
```

**Testes no CI**: precisam de Postgres. Opção do padrão: service container `postgres:18` no job de
verify (grátis, isolado, sem tocar no Neon) — o banco efêmero sobe por job e morre com ele. A branch
dev do Neon fica só para desenvolvimento local e probes do verificador.

Secrets por repositório: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY` (+ o compose de produção carrega os
envs sensíveis — ver §5).

## 5. Por API: compose de produção na VPS

Em `/opt/<nome>-api/docker-compose.yml` na VPS (criado uma vez, editado raramente):

```yaml
services:
  api:
    image: ghcr.io/ramersonrodrigues/<nome>-api:latest
    restart: unless-stopped
    env_file: .env            # segredos de produção ficam SÓ na VPS — nunca no repo
    environment:
      VIRTUAL_HOST: api-<nome>.<dominio>
      LETSENCRYPT_HOST: api-<nome>.<dominio>
      LETSENCRYPT_EMAIL: <email do usuário>
    networks: [web]
networks: { web: { external: true } }
```

- O `.env` de produção (DATABASE_URL da branch **production**, APP_KEY, JWT_SECRET, CORS_ORIGINS
  com o domínio do front) é criado manualmente na VPS no primeiro deploy.
- **Migrations de produção**: passo do CI ou comando manual controlado
  (`docker compose exec api node ace migration:run --force`) — decisão consciente a cada schema novo,
  nunca automático cego no boot.
- GHCR: se o pacote for privado, a VPS precisa de `docker login ghcr.io` com um PAT read-only —
  documente a escolha. Pacote público simplifica (a imagem não contém segredos; segredos estão no .env).

## 6. Verificação pós-deploy

1. `https://api-<nome>.<dominio>/health` → `{"status":"ok"}` com certificado válido.
2. Probe de login com um usuário demo real → tokens no formato do contrato.
3. `docker compose logs --tail 50` sem erros.
4. Frontend apontado para a URL passa no smoke test (login + uma lista).

## 7. Operação do dia a dia

- **Logs**: `ssh` → `docker compose -f /opt/<nome>-api/docker-compose.yml logs --tail 100 -f`.
- **Rollback**: a imagem é tagueada por sha do commit — aponte `image:` para o sha anterior e
  `up -d` (ou re-deploy de um commit antigo pelo GitHub Actions).
- **Recursos**: VPS KVM 1 (1 vCPU, 4 GB). APIs AdonisJS em produção consomem ~100-200 MB cada;
  monitore `docker stats` ao passar de 4-5 APIs. Limite de memória por serviço (`mem_limit` ou
  deploy.resources) é bem-vindo quando o número de apps crescer — registrar como evolução de padrão.
