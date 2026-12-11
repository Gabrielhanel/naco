# Ambiente local

Detalhes do ambiente de desenvolvimento. O Docker Compose sobe apenas a infraestrutura (PostgreSQL e Redis); a aplicação web roda direto na máquina com Node.js. O passo a passo para subir está no [README principal](../../README.md#como-executar-localmente).

Todos os comandos abaixo são executados na raiz do projeto.

## Arquivos

| Arquivo | Função |
|---|---|
| `docker-compose.yml` | Define os serviços `db` e `redis`. |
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
| `db` | `localhost:5432` (ou `DB_PORT`) | `db:5432` |
| `redis` | `localhost:6379` | `redis:6379` |

A aplicação web (`npm run dev` em `apps/web`) fica em `http://localhost:5173`, fora do Docker. As portas dos serviços são publicadas apenas em `127.0.0.1`, portanto não ficam acessíveis por outros dispositivos da rede.

## Comandos úteis

Ver o estado dos serviços:

```powershell
docker compose ps
```

Acompanhar os logs:

```powershell
docker compose logs -f
```

Subir o banco e o cache em segundo plano:

```powershell
docker compose up -d
```

Iniciar a aplicação web:

```powershell
cd apps/web
npm install
npm run dev
```

## Apagar os dados

O comando abaixo remove os containers **e os volumes**. Todos os dados locais do PostgreSQL e do Redis são perdidos.

```powershell
docker compose down -v
```

## Problemas comuns

- **`defina DB_... no .env`:** o `.env` não existe na raiz ou a variável está vazia.
- **Porta do banco em uso:** altere `DB_PORT` no `.env`.
