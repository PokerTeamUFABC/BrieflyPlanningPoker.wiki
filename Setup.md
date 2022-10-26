Instruções para configurar e rodar o projeto na máquina local

## Dependências
1. Node.js (recomendação [nvm](https://github.com/nvm-sh/nvm))
2. [yarn](https://yarnpkg.com/) (package manager)
3. Docker e docker-compose (alternativas [podman](https://podman.io/) e [podman-compose](https://github.com/containers/podman-compose))

## Ferramentas
1. Gerenciador de banco de dados:
   * [DBeaver](https://dbeaver.io) (windows, mac e linux)
   * [HeidiSQL](https://www.heidisql.com/) (windows)
   * [TablePlus](https://tableplus.com/) (windows, mac e linux)
   * [DataGrip](https://www.jetbrains.com/pt-br/datagrip/) (windows, mac e linux) (pago, mas free com o [student pack](https://education.github.com/pack/offers))
2. API client:
   * [Insomnia](https://insomnia.rest/)
   * [Postman](https://www.postman.com/)

## Navegando no repositório
O repositório possui os projetos de front e back, além de um utilitário para configurar o banco de dados, organizados por meio do [yarn workspaces](https://yarnpkg.com/features/workspaces).
Esses projetos estão no diretório _packages_. Para rodar os comandos de um projeto específico é necessário navegar para o diretório correspondente.

## Executando o projeto
### Banco de dados
Na raiz, copie o arquivo `.env.example` para `.env` e preencha os valores. Sugestão:
```.env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=postgres
POSTGRES_HOST=localhost
DATABASE_URL=postgres://postgres:postgres@localhost:5432/postgres
```

Carregue as variáveis de ambiente definidas acima no terminal atual com `source .env`.


Suba o banco de dados com `docker-compose up -d db`.

Navegue para `packages/store` e execute `yarn db:up` para executar migrations e seeds.

Esse é um bom momento para configurar o cliente de banco de dados e navegar nas tabelas e dados disponíveis.

### Front-end
Navegue para `packages/front`

Copie o arquivo `.env.example` para `.env` preenchendo os valores. Nem todos são necessários, exemplo:
```env
VITE_PROD_API_URL=
VITE_DEV_API_URL=http://localhost:8000
PROD_ENV=
PROCFILE=
PORT=
DEV=true
```

Para rodar, execute `yarn start`

### Back-end
Navegue para `packages/api`

Copie o arquivo `.env.example` para `.env` preenchendo os valores. Nem todos são necessários, exemplo:
```env
PORT=
SECRET=some_value_here
PROD_ENV=
PROCFILE=
SERVICE=
FROM=
PASSWORD=
PROD_ENV=
```

Para rodar, execute `yarn start`

