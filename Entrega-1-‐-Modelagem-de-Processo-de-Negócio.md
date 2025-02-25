# 0. Introdução

# 1. Tema.
O tema do projeto é: Desenvolvimento de um Sistema de Automação de Chatbots para Atendimento ao Cliente e Educação. O sistema permitirá que empresas e educadores criem chatbots personalizados para automatizar atendimento ao cliente, suporte técnico, treinamento de alunos e geração de questões práticas.

# 2.Processos de Negócio.
Os principais processos de negócio relacionados são: 
1. **Processo de Atendimento**: Este processo é responsável por gerenciar as interações entre o ChatBot e os usuários finais (clientes ou alunos), além de lidar com dúvidas, problemas e suporte.
2. **Processo de Pagamento**: Este processo gerencia as transações financeiras relacionadas à assinatura dos planos do sistema.
3. **Processo do Usuário**: Este processo representa as interações dos usuários finais com o ChatBot.

# 3. Modelando os processos de negócio e detalhamento.
## 3.1. Processo de Atendimento:
### Atores Envolvidos:
- **ChatBot:** Responsável por fornecer respostas automáticas e encaminhar problemas complexos.
- **Atendente Humano:** Responsável por resolver problemas que o ChatBot não consegue resolver.
- **Usuário Final (Cliente/Aluno):** Interage com o ChatBot para tirar dúvidas ou resolver problemas.

### Tarefas e Sequência:

| **Nome da Tarefa**            | **Dados de Entrada**                          | **Dados de Saída**                          | **Sequência**                                                                 |
|--------------------------------|-----------------------------------------------|---------------------------------------------|-------------------------------------------------------------------------------|
| **Interação com o ChatBot**    | Mensagem do usuário final.                   | Resposta automática ou encaminhamento.      | 1. Usuário envia mensagem. <br> 2. ChatBot processa e responde.               |
| **Encaminhamento para Atendente Humano** | Mensagem não resolvida pelo ChatBot.          | Solução do problema.                        | 1. ChatBot identifica problema. <br> 2. Encaminha para atendente humano.      |
| **Resolução do Problema**      | Mensagem encaminhada pelo ChatBot.            | Solução fornecida ao usuário.               | 1. Atendente humano / ChatBot resolve o problema. <br> 2. Registra a solução.           |

## 3.2. Processo de Pagamento:

### Atores Envolvidos:
- **Cliente (Empresa/Professor):** Realiza o pagamento do plano escolhido.
- **Sistema de Pagamento:** Processa a transação financeira.
- **Administrativo (Sistema de ChatBot):** Valida o pagamento e ativa o plano.

### Tarefas e Sequência:

| **Nome da Tarefa**            | **Dados de Entrada**                          | **Dados de Saída**                          | **Sequência**                                                                 |
|--------------------------------|-----------------------------------------------|---------------------------------------------|-------------------------------------------------------------------------------|
| **Selecionar Plano**           | Escolha do plano pelo cliente.                | Detalhes do plano e valor.                  | 1. Cliente escolhe o plano. <br> 2. Sistema exibe detalhes e valor.           |
| **Realizar Pagamento**         | Dados de pagamento (cartão, PayPal, etc.).    | Confirmação de pagamento.                   | 1. Cliente insere dados de pagamento. <br> 2. Sistema processa o pagamento.   |
| **Ativar Plano**               | Confirmação de pagamento.                     | Plano ativado no sistema.                   | 1. Sistema valida o pagamento. <br> 2. Ativa o plano para o cliente.          |




                                                   
Detalhes da tarefa:
| Nome da tarefa | x|
| ---      | ---       |
| dados de entrada | `   x      |
| Dados de saída    | \|   x     |






