# Budgeting API — Spring AI

API de controle financeiro com integração de IA, desenvolvida durante o **Bootcamp NTT Data — Java com Spring Boot** (DIO).

## Sobre

A aplicação permite registrar transações financeiras via JSON ou áudio. O áudio é transcrito pela OpenAI (Whisper), interpretado pelo GPT-4o-mini que categoriza o gasto automaticamente, e a resposta é devolvida em MP3.

## Tecnologias

- Java 25 / Spring Boot 4.0.5
- Spring AI 2.0.0-M4 + OpenAI
- Spring Data JPA + MySQL
- Docker Compose

## Como executar

```bash
export OPENAI_API_KEY=sua-chave
./gradlew bootRun
```

O MySQL sobe automaticamente via Docker Compose.