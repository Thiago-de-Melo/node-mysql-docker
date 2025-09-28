# Node.js + MySQL com Docker Compose

## Descrição

Este projeto demonstra como criar um ambiente multi-container usando Docker Compose, com:

- Aplicação Node.js
- Banco de dados MySQL
- Volumes persistentes
- Rede customizada
- Variáveis de ambiente

## Estrutura


## Como rodar

1. Build e subir containers:

\\\ash
docker-compose up -d --build
\\\

2. Verificar containers:

\\\ash
docker ps
\\\

3. Acessar logs da aplicação:

\\\ash
docker logs app
\\\

4. Parar e remover containers:

\\\ash
docker-compose down
\\\

## Boas práticas aplicadas

- Usuário dedicado no banco (app_user) ao invés de root
- Volumes persistentes (db_data) para o MySQL
- Rede customizada (app-network) para comunicação isolada
- Variáveis de ambiente para configurações sensíveis
- Multi-stage Dockerfile com Alpine para imagens leves

## Observação

Esta configuração é suficiente para desenvolvimento e testes. Para produção, recomenda-se utilizar secret managers e configuração de volumes mais robusta.
