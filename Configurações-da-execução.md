
A maior parte das configurações do experimento são passadas para o MiniNetFED por meio de um arquivo .yaml que é mandado como argumento no início da execução

```jsx
sudo python3 main.py config.yaml
```

É possível editar o arquivo deixado na pasta do MiniNetFED como exemplo ou criar seu próprio.

A estrutura do arquivo de configuração é a seguinte

```jsx
general:
experiment:
network:
server:
clients:
```

## General

```jsx
general:
  n_available_cpu: (int)
  broker_image: (string)
  experiments_folder: (string)
```

### *n_available_cpu:*

Número de núcleos lógicos disponíveis no computador. Utilizada como base de cálculo para distribuição de poder de processamento entre os containers.

### *broker_image:*

Imagem que será utilizada para instanciar um container docker para o broker MQTT. É recomendado usar a imagem padrão já fornecida com o MiniNetFED, mas é possível criar o seu próprio broker mqtt customizado modificando essa opção.

### *experiments_folder:*

Onde são criadas as pastas de cada experimento.

## Experiment

```jsx
experiment:
  new_experiment: (true ou false)
  experiment_name: (string)
  trainer_mode: (string)
  max_n_rounds: (int)
  stop_accuracy: (float tal que 0 <= n <= 1)
  min_trainers: (int)
```

### *new_experiment:*

Define se deseja que o MiniNetFED crie automaticamente uma nova pasta para o experimento ou continue a preencher a pasta de um experimento já existente

**True:**

Busca ou cria um diretório para o experimento da seguinte forma:

```bash
(experiments_folder)/YYYY_MM_DD_(experiment_name)
```

**False:**

Busca o diretório do experimento pelo nome.

Note que nesse caso o diretório não existir, o MiniNetFED apresentará erro.

```bash
(experiments_folder)/(experiment_name)
```

### *experiment_name:*

O nome do experimento para referenciar a pasta onde será colocado os resultados dele.

### *trainer_mode:*

Essa opção é entregue diretamente ao Trainer. Seleciona modos pré-definidos de divisão dos dados e modos de operação do Trainer.

### *max_n_rounds:*

Essa opção é passada para o server para definir o número máximo de rounds de comunicação entre o servidor e o cliente, definindo uma condição de parada.

### *stop_accuracy:*

Essa opção define uma condição de parada baseada na acurácia média do modelo gerado pela combinação dos modelos gerados por cada trainer.

### *min_trainers:*

Define o número mínimo de clientes conectados antes de inicializar o treinamento.

### Nota:

A condição de parada que for atingida primeiro será a responsável por interromper a execução. A causa da parada será registrada no log de treinamento.

## Network

```jsx
network_monitor_script: (string)
network_monitor_image: (string)
network_components: (int)
```

### *network_monitor_script*

Endereço do script do monitor de rede. Use o script padrão deixado no arquivo de exemplo ou modifique para criar um monitor customizado.

### *network_monitor_image*

Imagem utilizada no container do monitor de rede. Use a imagem padrão deixada no arquivo de exemplo ou modifique para criar um monitor customizado.

### *network_components*

Número de switch na rede para a criação de topologias de rede complexas. Em uma rede simples, deixe o valor como “1”

## Server

```jsx
  memory: (int)m
  vCPU_percent: (int 0 - 100)
  image: (string)
  volume: (string)
  conection: (int)
  script: (string)
```

### *memory:*

Quantidade de memória máxima a ser usada pelo docker do server

### *vCPU_percentage:*

Porcentagem do poder de processamento disponível dediada ao sever. Para mais detalhes, consulte a seção sobre vCPU na documentação

### *image:*

Imagem docker a ser usada no servidor. Use a imagem padrão deixada no arquivo de exemplo ou modifique para criar um servidor customizado.

### *Connection:*

Define à qual switch você deseja conectar o servidor. O valor é um número de 1 a N que representa o id do swtich. Essa opção é utilizada para criar topologias de rede mais complexas.

### *Script:*

Endereço do arquivo de execução do servidor.

## Clients

Essa opção é dedicada à definir um ou mais tipos de clientes para serem instanciados durante o experimento. 

A estrutura de *clients* compreende uma lista com os tipos de clientes

```jsx
Clients:
-   amount: (int)
    name: (string)
    memory: (string)m
    vCPU_percent: (int 0 - 100)
    image: (string)
    script:(string)
    connection: (int)
    loss: (float 0 <= n <= 1)
    delay: (int)ms
    bw: (int)

  - (outro tipo de cliente)
...
```

### *amount*

Quantidade de clientes do tipo atual que serão instanciados durante a execução do experimento

### *name*

Nome do tipo de cliente. Não use espaço ou caracteres especiais. Em caso de problemas durante a instanciação, cheque se não foi utilizado um nome com caracteres proibidos.

### *memory*

Quantidade de memória máxima a ser usada pelo docker do server

### *vCPU_percentage:*

Porcentagem do poder de processamento disponível dediada a cada instância de cliente. Para mais detalhes, consulte a seção sobre vCPU na documentação

### *image:*

Imagem docker a ser usada no cliente. Use a imagem padrão deixada no arquivo de exemplo ou modifique para criar um cliente customizado.

### *Script:*

Endereço do arquivo de execução do cliente do tipo atual.

### *Connection:*

Define à qual switch você deseja conectar o cliente do tipo atual. O valor é um número de 1 a N que representa o id do swtich. Essa opção é utilizada para criar topologias de rede mais complexas. Por exemplo, um tipo de cliente pode ser conectado ao switch 1, e um outro tipo pode ser conectado ao switch 2, e entre o switch 1 e o 2 existe um delay, um bandwidth, e um loss pré definido.

### *loss*

É a porcentagem de perda de dados entre o cliente e o switch no qual ele está conectado.

### *delay*

É o delay em milisegundos que a conexão entre o switch e o cliente terá

### *bw*

Largura de banda entre o cliente e o switch ao qual ele está conectado. A unidade padrão é Mbps.


