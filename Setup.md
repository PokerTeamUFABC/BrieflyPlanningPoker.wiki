Instruções para configurar e rodar o projeto na máquina local

## Dependências
1. Node.js (recomendação [nvm](https://github.com/nvm-sh/nvm))
2. [yarn](https://yarnpkg.com/) (package manager)
3. Docker e docker-compose (alternativas [podman](https://podman.io/) e [podman-compose](https://github.com/containers/podman-compose))

## Ferramentas
1. Gerenciador de banco de dados. Recomendações:
   * [DBeaver](https://dbeaver.io) (linux, windows e mac)
   * [HeidiSQL](https://www.heidisql.com/) (windows)
   * [TablePlus](https://tableplus.com/) (mac, windows e linux) ou outros.
2. Cliente API. Recomendações:
   * [Insomnia](https://insomnia.rest/)
   * [Postman](https://www.postman.com/)

## Navegando no repositório
O repositório possui os projetos de front e back, além de um utilitário para configurar o banco de dados, organizados por meio do yarn workspaces.
Esses projetos estão no diretório _packages_. Para rodar os comandos de um projeto específico é necessário navegar para o diretório correspondente.
> Note: Talvez tenha outra forma mas eu não conheço, se alguém souber coloca ai.

## Executando o projeto
### Arquivos para alterar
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
Suba o banco de dados com `docker-compose up db`.

No arquivo `packages/store/knexfile.ts`, adicione as configurações de conexão para acessar o banco.
> Note: deve ter outra forma de fazer isso sem precisar alterar esse arquivo
```javascript
  // ...
  client: 'pg',
  connection: {
    user: 'postgres',
    password: 'postgres',
    host: 'localhost',
    port: 5432,
    ssl: // ...
  }
  // ...
```
Navegue para `packages/store` e rode `yarn db:up` para subir migrations e seeds.