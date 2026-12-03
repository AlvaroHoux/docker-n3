# Projeto N3 — Sistemas de RH: Cadastro, Ponto e Folha

## 1. Integrantes

- Felipe Yuki Takahashi Vieira
- Ricardo de Paula Garcia da Silva Filho
- Álvaro Victor da Silva Souza
- Guilherme Henrique Ferreira Silva

## 2. Descrição do projeto

O projeto consiste na conteinerização e orquestração de três sistemas independentes: Cadastro, Ponto e Folha.

Cada sistema possui uma API desenvolvida em .NET e uma interface web desenvolvida em React, totalizando seis containers Docker.

A comunicação entre as APIs acontece pela rede interna do Docker Compose. Os dados são armazenados em arquivos JSON e persistidos por meio de volumes.

## 3. Estrutura do projeto

```text
sistemas/
├── cadastro/
│   ├── api/       → API .NET (porta 5001)
│   └── web/       → Interface React (porta 3001)
├── ponto/
│   ├── api/       → API .NET (porta 5002)
│   └── web/       → Interface React (porta 3002)
├── folha/
│   ├── api/       → API .NET (porta 5003)
│   └── web/       → Interface React (porta 3003)
├── dados/
│   ├── cadastro/  → Dados dos funcionários
│   └── ponto/     → Registros de ponto
└── docker-compose.yml
```

## 4. Tecnologias utilizadas

- Docker e Docker Compose
- .NET 10
- React
- Node.js
- Nginx
- JSON para persistência dos dados

## 5. Pré-requisitos

Para executar o projeto com Docker, é necessário ter:

- Docker Desktop instalado e em execução.
- Docker Compose disponível pelo comando `docker compose`.

Não é necessário instalar .NET ou Node.js na máquina hospedeira para executar os sistemas em containers.

## 6. Como executar com Docker

1. Extraia o projeto.
2. Abra um terminal dentro da pasta `sistemas`.
3. Execute:

```bash
docker compose up -d --build
```

4. Para verificar os containers:

```bash
docker compose ps
```

### Endereços dos sistemas

| Sistema | Endereço |
|---|---|
| Cadastro | http://localhost:3001 |
| Ponto | http://localhost:3002 |
| Folha | http://localhost:3003 |

### Portas das APIs

| API | Porta |
|---|---:|
| Cadastro API | 5001 |
| Ponto API | 5002 |
| Folha API | 5003 |

Para encerrar os containers:

```bash
docker compose down
```

## 7. Serviços do Docker Compose

| Serviço | Porta externa | Porta interna | Função |
|---|---:|---:|---|
| cadastro-api | 5001 | 8080 | Gerencia os dados dos funcionários |
| cadastro-web | 3001 | 80 | Interface web do Cadastro |
| ponto-api | 5002 | 8080 | Gerencia os registros de ponto |
| ponto-web | 3002 | 80 | Interface web do Ponto |
| folha-api | 5003 | 8080 | Processa os dados da folha de pagamento |
| folha-web | 3003 | 80 | Interface web da Folha |

Os seis serviços estão conectados à rede padrão criada pelo Docker Compose. A comunicação interna entre os containers utiliza os nomes dos serviços.

O arquivo também configura dependências com `depends_on` e política de reinicialização `unless-stopped`.

## 8. Variáveis de ambiente das APIs

| Variável | Utilizada por | Finalidade |
|---|---|---|
| `DATA_DIR` | cadastro-api e ponto-api | Define o diretório de armazenamento dos dados |
| `CADASTRO_API_URL` | ponto-api e folha-api | Define o endereço da API de Cadastro |
| `PONTO_API_URL` | folha-api | Define o endereço da API de Ponto |
| `VITE_API_URL` | Interfaces React | Define o endereço da API utilizado no build do frontend |

No ambiente Docker, as APIs utilizam os nomes dos serviços para comunicação interna. As interfaces React utilizam `localhost` e as portas publicadas, pois as requisições são realizadas pelo navegador do usuário.

## 9. Respostas às questões técnicas

### a) Por que o frontend utiliza `http://localhost:5001`, enquanto a Ponto API utiliza `http://cadastro-api:8080`?

O frontend é acessado pelo navegador da máquina do usuário, por isso utiliza `localhost` e a porta publicada pelo Docker. Já a comunicação entre containers utiliza o nome do serviço na rede interna do Docker Compose, como `cadastro-api:8080`.

### b) Qual a diferença entre `docker pause` e `docker stop`? O que o usuário percebe?

O comando `pause` suspende temporariamente os processos do container, permitindo retomá-los com `unpause`. Já o `stop` encerra o container, que precisa ser iniciado novamente com `start`. Nos testes, verificamos que a API continuou funcionando mesmo quando o frontend foi pausado ou parado.

### c) Se a API de Cadastro falhar, o que continua funcionando no Sistema 2? Por quê?

O frontend do Sistema de Ponto continua em execução, pois está em outro container independente. Entretanto, as funcionalidades que dependem da API de Cadastro ficam indisponíveis, pois a Ponto API precisa consultar os dados dos funcionários. Isso foi confirmado no teste de indisponibilidade da Cadastro API.

### d) O que acontece com os dados se um container for excluído sem volume e com volume?

Sem volume, os dados gravados apenas na camada interna do container são perdidos quando ele é removido. Com volume ou bind mount, os arquivos permanecem armazenados fora do container e podem ser utilizados por uma nova instância. No projeto, os arquivos JSON são persistidos por meio de bind mounts.

### e) Por que utilizar build multi-stage? Quais são os tamanhos das imagens?

O build multi-stage separa a etapa de compilação da etapa de execução, evitando incluir ferramentas de desenvolvimento desnecessárias nas imagens finais. Isso ajuda a reduzir o tamanho das imagens e torna a distribuição mais eficiente.

Tamanhos observados:

| Imagens | Tamanho aproximado |
|---|---:|
| APIs (Cadastro, Ponto e Folha) | 342 MB cada |
| Frontends (Cadastro, Ponto e Folha) | 73,8 MB cada |

Os valores podem variar conforme a reconstrução das imagens e as versões das dependências.

## 10. Testes realizados

Foram realizados testes para verificar a disponibilidade dos serviços, a comunicação entre containers, a persistência dos dados e a recuperação após falhas.

| Teste | Descrição | Resultado |
|---|---|---|
| T2 | Pausar o frontend de Cadastro e verificar a disponibilidade da API | Aprovado |
| T3 | Parar o frontend de Cadastro e verificar os demais serviços | Aprovado |
| T4 | Interromper a Cadastro API e verificar o comportamento do Sistema de Ponto | Aprovado |
| T6 | Corromper temporariamente o arquivo JSON e verificar o tratamento do erro | Aprovado |
| T7 | Remover e recriar os containers, verificando a persistência dos dados | Aprovado |
| T8 | Provocar uma falha intencional na Cadastro API e verificar o reinício automático | Aprovado |
| T9 | Alterar temporariamente a URL interna para `localhost` e verificar a falha de comunicação | Aprovado |

Após os testes, as configurações originais foram restauradas e os serviços voltaram a funcionar normalmente.

## 11. Persistência dos dados

A persistência é realizada por meio dos seguintes mapeamentos:

```yaml
./dados/cadastro:/app/dados
./dados/ponto:/app/dados
```

Dessa forma, os arquivos JSON permanecem armazenados no diretório do projeto, mesmo quando os containers são removidos e recriados.

## 12. Execução opcional sem Docker

Também é possível executar os sistemas diretamente na máquina, desde que estejam instalados:

- .NET 10 SDK.
- Node.js 20 ou superior.

Nesse caso, são necessários seis terminais: três para as APIs e três para as interfaces React.

### APIs

```bash
cd sistemas/cadastro/api
dotnet run
```

```bash
cd sistemas/ponto/api
dotnet run
```

```bash
cd sistemas/folha/api
dotnet run
```

### Interfaces React

```bash
cd sistemas/cadastro/web
npm install
npm run dev
```

```bash
cd sistemas/ponto/web
npm install
npm run dev
```

```bash
cd sistemas/folha/web
npm install
npm run dev
```

Depois, acesse os endereços locais configurados para cada interface.

## 13. Considerações finais

O projeto demonstrou como utilizar Docker e Docker Compose para organizar sistemas independentes em uma arquitetura distribuída.

Os testes permitiram verificar a comunicação entre serviços, o isolamento dos containers, a persistência dos dados e a recuperação automática após falhas.
