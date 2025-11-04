# ⚽ Sprint 4: Aplicação Prática da Arquitetura IoT (Projeto "Passa a Bola")

Prova de Conceito (PoC) funcional para a disciplina de *Edge Computing and Computer Systems*, demonstrando a comunicação completa entre dispositivos IoT simulados e uma plataforma de visualização e controle.

---

## 👨‍💻 Integrantes

* Caio Nascimento Caminha
* Gabriel Alexandre Fukushima Sakura
* Gabriel Oliveira Amaral
* Lucas Henrique Viana Estevam Sena
* Rafael Tavares Santos

---

## 🎯 Objetivo

Este projeto implementa uma arquitetura IoT completa para o monitoramento de dados de um "jogador" em um campo de futebol simulado.

O sistema coleta dados ambientais (temperatura, umidade) e de movimento (distância, velocidade) em tempo real. Esses dados são enviados via MQTT para a plataforma Node-RED, que os processa, exibe em um dashboard e dispara alertas inteligentes. Além disso, o projeto implementa controle bidirecional, permitindo que o dashboard envie comandos de volta ao dispositivo.

---

## 🛠️ Tecnologias Utilizadas

* **Simulação de Dispositivo:** Wokwi
* **Hardware (Simulado):** ESP32, Sensor DHT22 (Temperatura e Umidade), Sensor Ultrassônico HC-SR04 (Distância), LED.
* **Protocolo de Comunicação:** MQTT (utilizando o broker público `test.mosquitto.org`)
* **Plataforma IoT/Dashboard:** Node-RED
* **Bibliotecas:** `PubSubClient`, `ArduinoJson`

---

## 🏗️ Arquitetura e Detalhes da Implementação

A arquitetura é dividida em duas frentes principais:

### 1. Dispositivo (Publisher) - Wokwi (ESP32)

O ESP32 simulado no Wokwi é responsável por:

* 📡 **Conectar** ao WiFi ("Wokwi-GUEST") e ao broker MQTT (`test.mosquitto.org`).
* 🌡️ **Ler os Sensores:** Coleta dados de temperatura/umidade (DHT22) e calcula a velocidade do "jogador" usando duas leituras do sensor de distância (HC-SR04) e o tempo (`millis()`).
* 📦 **Publicar Dados:** Formata todos os dados (Temperatura, Umidade, Velocidade, Distancia1, Distancia2, Tempo) em um objeto JSON e o publica no tópico MQTT: `sensor/dht/rafaelts`.
* 👂 **Subscrever a Comandos:** O ESP32 também subscreve ao tópico `led/control/rafaelts` para receber comandos da plataforma e controlar um LED (indicando "Sistema Ligado/Desligado").

### 2. Plataforma (Subscriber) - Node-RED

O Node-RED atua como o cérebro da operação, recebendo e processando os dados:

* 📥 **Recebimento de Dados:** Um nó `mqtt in` subscreve ao tópico `sensor/dht/rafaelts` e converte o JSON recebido em um objeto JavaScript.
* 📊 **Visualização (Dashboard):** Os dados são separados (com nós `function`) e exibidos em tempo real no dashboard (`/ui`) usando medidores (`ui_gauge`) para Temperatura, Umidade e Velocidade, e textos (`ui_text`) para as Distâncias e o Tempo.
* 🧠 **Lógica de Alertas (Melhoria 1):**
    * Um nó `switch` verifica se a `Temperatura > 40`. Se sim, um nó `change` formata uma mensagem de **erro** (`msg.topic = "error"`) e a envia para um pop-up (`notification`).
    * Um segundo `switch` verifica se a `Velocidade == 0`. Se sim, um nó `change` formata uma mensagem de **aviso** (`msg.topic = "warning"`) e a envia para um pop-up.
* 🕹️ **Controle Bidirecional (Melhoria 2):**
    * Um interruptor (`ui_switch`) no dashboard envia os valores de texto `"1"` (Ligado) ou `"0"` (Desligado).
    * Um nó `mqtt out` publica esses valores no tópico `led/control/rafaelts`, completando o ciclo e acendendo/apagando o LED no Wokwi.


---

## 🚀 Garantia de Replicabilidade (Como Rodar o Projeto)

Para replicar este projeto, siga os passos abaixo:

### Pré-requisitos

* Ter o [Node-RED](https://nodered.org/docs/getting-started/local) instalado e rodando.
* Ter a biblioteca `node-red-dashboard` instalada no Node-RED (`Menu > Manage Palette > Install`).

### Passos

1.  **Clone este repositório:**
    ```bash
    git clone (https://github.com/Dormamos64/Sprint-4-Edge-Computing.git)
    ```

2.  **Configure o Wokwi:**
    * Abra o [Wokwi](https://wokwi.com/).
    * Crie um novo projeto de ESP32.
    * Copie o conteúdo dos arquivos `wokwi/sketch.ino` e `wokwi/diagram.json` deste repositório para o seu projeto Wokwi.
    * Adicione as bibliotecas `PubSubClient` e `ArduinoJson` (via "Library Manager" no Wokwi).
    * Inicie a simulação (botão "play").

3.  **Configure o Node-RED:**
    * Abra o seu editor do Node-RED (ex: `http://localhost:1880`).
    * Vá em **Menu (☰) > Importar**.
    * Selecione o arquivo `node-red/flow.json` deste repositório e importe.
    * Clique no botão vermelho **Implementar (Deploy)**.

4.  **Veja a Mágica Acontecer!** ✨
    * Acesse o dashboard no seu navegador em `http://localhost:1880/ui`.
    * Você verá os dados do Wokwi chegando em tempo real. Teste os alertas (aumentando a temperatura no Wokwi) e o botão de ligar/desligar o LED.
