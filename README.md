# Projeto MQTT com Python

Este projeto demonstra a comunicação entre dispositivos utilizando o protocolo MQTT em Python.  
Foram implementados dois programas:

- **Publisher** → responsável por enviar mensagens.
- **Subscriber** → responsável por receber mensagens.

A comunicação é feita através de um broker público.

---

## Estrutura do Projeto
atividade2/
 ├── publisher.py
 ├── subscriber.py
 └── README.md

---

## Requisitos
- Python 3 instalado
- Biblioteca paho-mqtt

---

## Instalação

Instale a biblioteca necessária com o comando:

pip install paho-mqtt

ou

pip3 install paho-mqtt

---

## Como executar

### 1. Executar o Subscriber
Abra o terminal na pasta do projeto e execute:

python subscriber.py

Saída esperada:
Inscrito no tópico 'senai/dev', aguardando mensagens...

---

### 2. Executar o Publisher
Em outro terminal, execute:

python publisher.py

Digite uma mensagem para enviar e ela aparecerá no subscriber.

---

## Configuração utilizada

Broker:
broker.hivemq.com

Porta:
1883

Tópico:
senai/dev

---

## Exemplo de funcionamento

Publisher envia:
Olá MQTT

Subscriber recebe:
Mensagem recebida no tópico 'senai/dev': Olá MQTT

---

## Sobre o MQTT
MQTT (Message Queuing Telemetry Transport) é um protocolo leve de comunicação muito utilizado em aplicações de IoT (Internet das Coisas), permitindo a troca de mensagens entre dispositivos de forma rápida e eficiente.