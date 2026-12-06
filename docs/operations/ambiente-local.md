# Ambiente local

Detalhes do ambiente de desenvolvimento com Docker Compose. O passo a passo para subir está no [README principal](../../README.md#como-executar-localmente).

Todos os comandos abaixo são executados na raiz do projeto.

## Arquivos

| Arquivo | Função |
|---|---|
| `docker-compose.yml` | Define os serviços `web`, `db` e `redis`. |
| `infra/docker/Dockerfile` | Imagem de desenvolvimento da aplicação web. Não serve para produção. |
| `apps/web/nacos-web-app/.dockerignore` | O que fica fora do build da aplicação web. |
| `.env.example` | Modelo das variáveis de ambiente, sem segredos. |
| `.env` | Valores locais. Não é versionado. |

## Variáveis de ambiente

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DB_USER` | Sim | Usuário do PostgreSQL. |
| `DB_PASSWORD` | Sim | Senha do PostgreSQL. |
| `DB_NAME` | Sim | Nome do banco. |
| `DB_PORT` | Não (padrão `5432`) | Porta do banco no computador local. |

O PostgreSQL usa usuário, senha e nome do banco somente na primeira criação do volume. Alterar esses valores depois não atualiza um banco já existente.

## Serviços

| Serviço | Endereço no computador | Endereço entre containers |
|---|---|---|
| `web` | `http://localhost:5173` | `web:5173` |
| `db` | `localhost:5432` (ou `DB_PORT`) | `db:5432` |
| `redis` | `localhost:6379` | `redis:6379` |

As portas são publicadas apenas em `127.0.0.1`, portanto não ficam acessíveis por outros dispositivos da rede.

## Comandos úteis

Ver o estado dos serviços:

```powershell
docker compose ps
```

Acompanhar os logs:

```powershell
docker compose logs -f
```

Depois de alterar o `package.json`, reconstruir e renovar o `node_modules` do container:

```powershell
docker compose up --build -V
```

## Apagar os dados

O comando abaixo remove os containers **e os volumes**. Todos os dados locais do PostgreSQL e do Redis são perdidos.

```powershell
docker compose down -v
```

## Problemas comuns

- **`defina DB_... no .env`:** o `.env` não existe na raiz ou a variável está vazia.
- **Porta do banco em uso:** altere `DB_PORT` no `.env`.
- **Alterações no código não aparecem no navegador (Windows):** ative `server.watch.usePolling` no `vite.config.ts`.
