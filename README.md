# API Inteligente com Spring Boot e Spring AI

Desafio final da trilha de Spring Boot da DIO. O projeto consiste em uma API de orçamento financeiro que utiliza Inteligência Artificial Generativa para interpretar comandos de voz, transformá-los em texto, executar funções reais (Tool Calling) e responder ao usuário (inclusive com áudio).

## 🚀 O que o projeto faz
A API recebe um arquivo de áudio, transcreve para texto usando IA, entende a intenção do usuário (ex: "Registre uma compra de 50 reais em mercado"), aciona a ferramenta correta no backend (Spring AI), salva no banco de dados e retorna uma resposta para o usuário.

## 🛠️ Tecnologias Utilizadas
- **Java 17+**
- **Spring Boot 3** (Web, Data JPA)
- **Spring AI** (ChatClient, Tool Calling)
- **Docker** (para o banco de dados PostgreSQL)
- **OpenAI API** (Modelos de linguagem, transcrição e síntese de voz)

## 💡 Melhoria Implementada (Evolução)
Para evoluir o projeto base, implementei duas melhorias focadas em regras de negócio e usabilidade:
1. **Validação de Transação:** Adicionei uma regra de negócio no fluxo de criação de transações que impede o registro de valores menores ou iguais a zero, garantindo a integridade dos dados financeiros.
2. **Endpoint de Listagem:** Criei o endpoint `GET /transactions` no `TransactionController` para permitir a consulta de todo o histórico de transações salvas no banco de dados.

## ⚙️ Como executar a aplicação
1. Suba o banco de dados usando o Docker Compose disponível no projeto: `docker-compose up -d`
2. Configure a sua chave da OpenAI no arquivo `application.properties` ou via variável de ambiente (`OPENAI_API_KEY`).
3. Execute a classe principal do Spring Boot na sua IDE.
4. A API estará disponível em `http://localhost:8080`.

## 🧪 Como testar o fluxo principal
1. Faça uma requisição POST para `/api/audio/transcribe` enviando um arquivo de áudio (`.mp3` ou `.wav`) com um comando (ex: "Crie uma transação de 100 reais para pagar a conta de luz").
2. A API retornará o áudio processado e a resposta em texto/áudio da IA.
3. Para testar a melhoria, faça uma requisição GET para `/transactions` e você verá todas as transações que a IA criou no banco.

## 🧠 O que aprendi durante o desafio
Aprendi a integrar modelos de linguagem (LLMs) a aplicações Java reais usando o Spring AI. O conceito de *Tool Calling* foi o mais fascinante, pois permite que a IA deixe de apenas "conversar" e passe a executar ações reais no sistema (como salvar dados no banco). Também consolidei conhecimentos em arquitetura REST, persistência com Docker e tratamento de exceções em fluxos que envolvem IA.