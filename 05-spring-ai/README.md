# API de Orçamento Inteligente com Spring Boot e Spring AI

## 📌 O que o projeto faz
Esta é uma API desenvolvida em Java com Spring Boot que integra recursos de Inteligência Artificial utilizando o **Spring AI**. O sistema é capaz de processar comandos de transações financeiras (via texto ou áudio), interpretar a intenção através de modelos de linguagem e executar funções reais na aplicação (*Tool Calling*) para persistir e consultar dados de orçamento.

## 🛠️ Tecnologias Utilizadas
* Java 17+ / Spring Boot
* Spring AI (Integração com LLM e Tool Calling)
* Spring Data / JPA
* Gradle
* Arquitetura baseada em DDD (Domain-Driven Design)

## ✨ Melhoria Implementada
Foi adicionada uma **validação de negócio** robusta no caso de uso de persistência (`PersistTransactionUseCase.java`). Antes que a transação interpretada pela IA seja salva no banco de dados, o código valida se:
1. O valor da transação é estritamente maior que zero (`> 0`).
2. A descrição fornecida não está vazia ou em branco (`isBlank()`).

Isso evita que dados inconsistentes ou gerados incorretamente por falhas de interpretação da IA sejam persistidos na base de dados.

## 🚀 Como Executar a Aplicação
1. Clone o repositório para a sua máquina.
2. Configure as chaves de API necessárias para o provedor de IA no arquivo de propriedades (`application.properties` ou `application.yml`).
3. Execute o projeto usando o Gradle:
   ```bash
   ./gradlew bootRun