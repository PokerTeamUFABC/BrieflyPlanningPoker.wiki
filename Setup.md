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
```

Também na raiz, no arquivo `docker-compose.yml`, altere as envs do db para os mesmos valores definidos acima.
> Note: deve ter uma forma de usar as envs e não precisar alterar esse arquivo.
```yaml
    environment:
      - POSTGRES_USER=postgres   
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=postgres
```
Suba o banco de dados com `docker-compose up -d db`.

No arquivo `packages/store/knexfile.ts`, altere as configurações de conexão para acessar o banco.
> Note: deve ter outra forma de fazer isso sem precisar alterar esse arquivo
```diff
const config = {
  client: 'pg',
  connection: {
+   user: 'postgres',
+   password: 'postgres',
+   host: 'localhost',
+   port: 5432,
-   connectionString: process.env.DATABASE_URL,
    ssl: process.env.NODE_END ...
```

Navegue para `packages/store` e execute `yarn db:up` para subir migrations e seeds.

Esse é um bom momento para configurar o cliente de banco de dados e navegar nas tabelas e dados disponíveis.

### Front-end
> TODO: preencher .env

Navegue para `packages/front` e execute `yarn start`

### Back-end
> TODO: preencher .env

Navegue para `packages/api` e execute `yarn start`
