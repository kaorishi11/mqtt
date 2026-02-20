# Projeto MQTT com Python

Este projeto demonstra como utilizar o protocolo MQTT em Python para enviar e receber mensagens em um tópico utilizando um broker público.

O programa:
- Conecta a um broker MQTT público.
- Se inscreve em um tópico.
- Permite enviar mensagens pelo terminal.
- Recebe e exibe mensagens publicadas no mesmo tópico.

O broker utilizado é o público da HiveMQ.

---

## Estrutura

mqtt/
│
├── mqtt.py
└── README.md

---

## Requisitos

Antes de executar o projeto, você precisa ter instalado:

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

Abra o terminal na pasta do projeto e execute:

python mqtt.py

Se tudo estiver correto, aparecerá:

Conectado ao broker e inscrito no tópico 'senai/dev'

---

## Como testar o envio e recebimento de mensagens

## Teste 1

- Execute o programa.
- Digite uma mensagem no terminal.
- A mensagem será publicada no tópico e recebida pelo próprio programa.

*Exemplo:*

Digite uma mensagem para enviar: Olá MQTT
Mensagem recebida no tópico 'senai/dev': Olá MQTT

## Teste 2 (mais de um computador ou terminal)

Este é o teste mais interessante.

- Abra dois terminais.
- Execute o programa nos dois:

python mqtt.py

- Digite uma mensagem em um deles.
- O outro terminal também receberá a mensagem.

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
