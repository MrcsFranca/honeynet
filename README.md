# Honeynet — Sistema de Monitoramento e Coleta de Eventos

Projeto de implementação de uma **Honeynet utilizando Docker e Cowrie**, com coleta centralizada, armazenamento e visualização de eventos gerados por sensores SSH.

A solução utiliza múltiplos sensores independentes para simular serviços SSH vulneráveis e registrar interações realizadas por possíveis invasores. Os eventos são coletados por agentes responsáveis pela leitura dos logs, enviados para uma API central e armazenados em um banco de dados SQLite.

Uma interface web permite acompanhar as atividades capturadas pelos sensores em tempo quase real.

## Arquitetura do projeto

O projeto é composto por cinco serviços principais:

- **Sensor 01 e Sensor 02:** instâncias independentes do Cowrie responsáveis por simular serviços SSH e registrar as interações recebidas. É possível expandir o número de sensores para a quantidade desejada.
- **Agent 01 e Agent 02:** processos responsáveis por monitorar os arquivos de log dos respectivos sensores e encaminhar os eventos ao coletor. É possível expandir o número de sensores para a quantidade desejada.
- **Collector:** API desenvolvida com FastAPI, responsável por receber, sanitizar e armazenar os eventos.
- **Dashboard:** interface web que consulta a API e apresenta métricas, gráficos e registros das atividades capturadas.

### Fluxo de funcionamento

![Honeynet.png](Honeynet.png)

Cada sensor possui seu próprio agente, permitindo que os logs sejam monitorados independentemente.

Os agentes encaminham os eventos para o mesmo Collector, que centraliza o armazenamento e disponibiliza os dados para consulta.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Python 3.12 | Implementação dos agentes e da API. |
| Docker | Containerização dos serviços. |
| Docker Compose | Orquestração dos containers e redes. |
| Cowrie | Honeypot para simulação de serviços SSH. |
| FastAPI | Implementação da API de coleta e consulta. |
| SQLite | Armazenamento persistente dos eventos. |
| HTML, CSS e JavaScript | Desenvolvimento do dashboard. |
| Requests | Comunicação HTTP entre agentes e Collector. |
| Uvicorn | Servidor ASGI da aplicação FastAPI. |

## Estrutura do repositório

```text
honeynet/
│
├── agents/
│   ├── Dockerfile
│   ├── agent.py
│   └── requirements.txt
│
├── collector/
│   ├── static/
│   │   ├── app.js
│   │   ├── index.html
│   │   └── style.css
│   │
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
│
├── compose.yaml
├── Honeynet.png
└── README.md
```

### Organização dos componentes

**agents/**

Contém a implementação dos agentes responsáveis por monitorar os arquivos JSON gerados pelo Cowrie e encaminhar os eventos ao Collector.

**collector/**

Contém a API central, responsável pelo recebimento, tratamento e armazenamento dos eventos, além dos arquivos responsáveis pela interface web.

**compose.yaml**

Define os serviços, volumes, variáveis de ambiente e redes necessárias para executar toda a infraestrutura.

## Configuração e execução

### Pré-requisitos

- Docker
- Docker Compose

### 1. Clonar o repositório

```bash
git clone https://github.com/MrcsFranca/honeynet.git
```

Acesse a pasta do projeto:

```bash
cd honeynet
```

### 2. Iniciar a infraestrutura

Execute:

```bash
docker compose up -d --build
```

O Docker Compose irá construir as imagens dos agentes e do Collector, baixar a imagem do Cowrie e iniciar todos os serviços.

### 3. Verificar os containers

```bash
docker compose ps
```

Para acompanhar os logs:

```bash
docker compose logs -f
```

Para acompanhar um serviço específico:

```bash
docker compose logs -f agent-01
```

Outros serviços podem ser acompanhados utilizando seus respectivos nomes.

### 4. Acessar o dashboard

Com os serviços em execução, acesse:

```text
http://localhost:8000
```

A interface apresenta os eventos recebidos pelo Collector e atualiza automaticamente a cada cinco segundos.

### 5. Encerrar a infraestrutura

Para interromper os serviços:

```bash
docker compose down
```

Os dados persistidos nos volumes nomeados são mantidos.

Para remover também os volumes e seus dados:

```bash
docker compose down -v
```

**Atenção:** o último comando remove os dados persistidos, incluindo o banco SQLite e os logs armazenados nos volumes.

## Sensores Cowrie

O projeto utiliza duas instâncias independentes do <a href="https://github.com/cowrie/cowrie">Cowrie</a>.

O Cowrie é um honeypot que simula serviços SSH, permitindo registrar atividades como:

- Tentativas de conexão.
- Tentativas de autenticação.
- Credenciais utilizadas.
- Comandos executados durante as sessões.
- Informações relacionadas às sessões estabelecidas.

Cada sensor possui volumes próprios para armazenar seus logs e configurações.

| Sensor | Porta interna | Porta no host |
|---|---|---|
| Sensor 01 | 2222 | 2222 |
| Sensor 02 | 2222 | 2224 |

Os mapeamentos de portas são realizados em `127.0.0.1`, permitindo acesso local ao ambiente.

Os logs são armazenados em arquivos JSON, utilizados posteriormente pelos agentes.

## Agentes de coleta

Cada sensor possui um agente independente responsável por monitorar seu arquivo de log.

Os agentes utilizam leitura incremental (*tailing*), acompanhando os novos registros adicionados ao arquivo JSON do Cowrie.

### Funcionamento

1. O agente aguarda a criação do arquivo de log do sensor.
2. Recupera a última posição de leitura armazenada.
3. Lê os novos registros disponíveis.
4. Interpreta cada linha como um evento JSON.
5. Envia o evento ao Collector por meio de uma requisição HTTP POST.
6. Aguarda a confirmação do recebimento.
7. Atualiza o offset somente após o envio bem-sucedido.

Caso ocorra uma falha na comunicação, o agente mantém a posição anterior e tenta enviar novamente o evento na próxima leitura.

### Persistência do offset

Cada agente possui seu próprio volume de estado:

- `agent-state-01`
- `agent-state-02`

O arquivo `offset` registra a posição em bytes até onde o agente conseguiu processar o log.

Isso permite que os agentes retomem a leitura após reinicializações dos containers, sem precisar começar novamente do início do arquivo.

## Collector — API central

O Collector foi desenvolvido utilizando FastAPI e possui a responsabilidade de centralizar os eventos recebidos pelos agentes.

### Endpoints disponíveis

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/` | Disponibiliza o dashboard web. |
| GET | `/health` | Verifica a disponibilidade da API. |
| POST | `/events` | Recebe e armazena um evento. |
| GET | `/events` | Consulta os eventos armazenados. |

### Recebimento de eventos

Os agentes enviam os registros por meio de requisições HTTP POST para:

```text
http://collector:8000/events
```

O Collector realiza algumas operações antes de armazenar os dados:

1. Verifica se o evento recebido não está vazio.
2. Remove campos diretamente identificados como credenciais, como `password` e `key`.
3. Aplica uma expressão regular para redigir possíveis senhas presentes em mensagens.
4. Gera um identificador único para o evento.
5. Armazena as informações no banco SQLite.

### Banco de dados

Os eventos são armazenados em um banco SQLite chamado:

```text
events.db
```

A tabela principal possui os seguintes campos:

| Campo | Descrição |
|---|---|
| `id` | Identificador único do evento. |
| `sensor` | Sensor responsável pelo registro. |
| `eventid` | Tipo do evento registrado pelo Cowrie. |
| `timestamp` | Data e horário do evento. |
| `payload` | Conteúdo completo do evento em formato JSON, após sanitização. |

O banco é armazenado no volume persistente `collector-data`.

### Exemplos de utilização da API

Verificar a disponibilidade:

```bash
curl http://localhost:8000/health
```

Consultar os eventos:

```bash
curl "http://localhost:8000/events?limit=100"
```

O parâmetro `limit` permite controlar a quantidade de registros retornados, aceitando valores entre 1 e 1000.

## Dashboard de monitoramento

O projeto possui uma interface web desenvolvida com HTML, CSS e JavaScript.

O dashboard consulta periodicamente a API do Collector e apresenta informações sobre os eventos recebidos.

### Métricas apresentadas

- **Total de eventos:** quantidade de eventos carregados pela consulta.
- **Sensores identificados:** quantidade de sensores distintos presentes nos registros.
- **Sessões SSH:** quantidade de identificadores de sessão distintos encontrados.
- **Tentativas de login:** quantidade de eventos de autenticação bem-sucedidos ou malsucedidos.

### Visualizações

- Gráfico de eventos agrupados por sensor.
- Gráfico dos tipos de eventos mais frequentes.
- Tabela com os registros recebidos.

### Filtros

A interface permite filtrar os registros por:

- Sensor de origem.
- Tipo de evento.
- Pesquisa textual sobre o conteúdo dos eventos.

A atualização automática ocorre a cada cinco segundos, consultando os últimos 1000 eventos disponibilizados pela API.

## Redes Docker

A arquitetura utiliza duas redes bridge independentes para separar a comunicação entre os componentes.

| Rede | Serviços conectados | Responsabilidade |
|---|---|---|
| `honeynet` | Sensores e agentes | Comunicação entre os sensores e seus respectivos agentes. |
| `telemetry` | Agentes e Collector | Encaminhamento dos eventos para o sistema central. |

Os agentes participam das duas redes, funcionando como intermediários entre os sensores e o Collector.

O Collector não precisa estar diretamente conectado à rede dos sensores, reduzindo a exposição desnecessária dos componentes centrais.

## Volumes persistentes

O Docker Compose define volumes independentes para preservar os dados dos serviços.

| Volume | Finalidade |
|---|---|
| `cowrie-logs-01` | Logs do Sensor 01. |
| `cowrie-logs-02` | Logs do Sensor 02. |
| `cowrie-etc-01` | Configurações do Sensor 01. |
| `cowrie-etc-02` | Configurações do Sensor 02. |
| `collector-data` | Banco de dados SQLite. |
| `agent-state-01` | Estado de leitura do Agent 01. |
| `agent-state-02` | Estado de leitura do Agent 02. |

Essa separação permite que os dados sejam preservados mesmo quando os containers são removidos e recriados.

## Segurança e isolamento

Algumas decisões foram adotadas para reduzir a exposição dos componentes:

- Separação da rede dos sensores e da rede de telemetria.
- Comunicação entre agentes e Collector por redes Docker internas.
- Montagem dos logs dos sensores em modo somente leitura nos agentes.
- Persistência independente dos dados de cada componente.
- Remoção de campos de credenciais e sanitização de mensagens antes do armazenamento.

As portas dos sensores e do Collector estão vinculadas ao endereço `127.0.0.1` do host por padrão. Portanto, não ficam diretamente disponíveis para conexões externas.

Para transformar o ambiente em uma Honeynet acessível por outras máquinas, é necessário planejar a exposição dos serviços e aplicar regras de firewall e isolamento adequadas.

## Objetivo acadêmico

O projeto foi desenvolvido no contexto da disciplina de Sistemas Distribuídos, com o objetivo de implementar uma infraestrutura de monitoramento baseada em Honeynet.

A implementação explora conceitos importantes da disciplina:

- Containerização e isolamento de serviços.
- Comunicação entre componentes distribuídos.
- Separação de responsabilidades.
- Comunicação por meio de APIs HTTP.
- Processamento incremental de logs.
- Persistência de dados.
- Recuperação de estado após interrupções.
- Monitoramento e visualização centralizada de eventos.

A arquitetura demonstra como diferentes serviços independentes podem trabalhar em conjunto para construir uma solução distribuída de coleta e análise de eventos de segurança.

## Referências

- [Cowrie — SSH/Telnet Honeypot](https://github.com/cowrie/cowrie)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
