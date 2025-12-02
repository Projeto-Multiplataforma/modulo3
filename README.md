# Kafka Consumer

Kafka consumer desenvolvida em **Spring Boot 3+**, responsável por consumir mensagens de um tópico Kafka.

---

## Tecnologias utilizadas

- Java 17
- Spring Boot 3+
- kafka Consumer
- Docker
---

# Funcionalidade
- Cria um listener que consome mensagens enviadas a um tópico Kafka 

## Como executar

1. Clonar o repositório:
    ```bash
    git clone https://github.com/Projeto-Multiplataforma/modulo3
    cd modulo3
    ```

# Estrutura
Explicação dos packages utilizados.

## configuration
Configuração do listener Kafka (grupos, tópicos, factory).

## consumer
Classe que recebe e processa mensagens enviadas ao tópico.

## entity
Estrutura de dados utilizadas pelo consumidor.
