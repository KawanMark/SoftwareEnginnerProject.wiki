# 0. Introdução:
![Syndra](https://github.com/user-attachments/assets/86623252-6734-46f7-9707-028caa2decf4)



# Bem-vindo à SyndraIA

## Transformando a realidade.

Na **SyndraIA**, acreditamos que a tecnologia deve ser adaptada às necessidades específicas de cada pessoa ou organização. Foi a partir de um problema real que identificamos que surgiu a ideia para o nosso projeto: durante uma conversa com um professor anônimo, ele compartilhou que adoraria ter um **chatbot personalizado** para ajudar em suas aulas. Esse chatbot poderia tirar dúvidas dos alunos, reforçar o conteúdo das aulas e até mesmo ser treinado com os slides e materiais que ele utiliza.

Foi assim que percebemos que muitas pessoas e empresas precisam de soluções de **Inteligência Artificial (IA)** que sejam **específicas** e **personalizadas**, e não apenas ferramentas generalizadas como as que existem hoje.

## Nossa Missão

Na SyndraIA, desenvolvemos **chatbots personalizados** que são treinados para atender às necessidades exclusivas de cada cliente. Seja para:
- **Professores:** Que desejam um assistente virtual para auxiliar nas aulas e tirar dúvidas dos alunos.
- **Empresas:** Que precisam de um atendimento ao cliente eficiente e personalizado.
- **Pessoas:** Que querem uma IA para ajudar em tarefas específicas do dia a dia.

Nossos chatbots são criados para aprender com os dados e materiais que você fornece, garantindo uma solução **única** e **eficiente** para o seu contexto.

## Como Funciona?

1. **Personalização:** Você nos fornece os dados e materiais que deseja que o chatbot utilize (slides, FAQs, documentos, etc.).
2. **Treinamento:** Nossa IA é treinada com base nesses dados, criando um chatbot que entende o seu contexto específico.
3. **Implementação:** O chatbot é integrado às plataformas que você utiliza (WhatsApp, Telegram, Moodle, etc.).
4. **Operação:** O chatbot está pronto para ajudar! Ele interage com os usuários, tira dúvidas e aprende continuamente.

## Por que SyndraIA?

- **Soluções Personalizadas:** Não acreditamos em "tamanho único". Cada chatbot é criado sob medida para atender às suas necessidades.
- **Tecnologia de Ponta:** Utilizamos as mais avançadas técnicas de IA para garantir eficiência e precisão.
- **Suporte Contínuo:** Estamos sempre aqui para ajudar, seja para ajustes, atualizações ou dúvidas.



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

## 3.3. Processo do Usuário:
### Atores Envolvidos:
- **Cliente (Empresa/Professor):** Ajusta o ChatBot da meneira desejada.
- **ChatBot:** Retorna ao cliente como ele ira atender a pessoa.

### Tarefas do Processo de Negócio

| **Nome da Tarefa**            | **Dados de Entrada**                          | **Dados de Saída**                          | **Sequência**                                                                 |
|--------------------------------|-----------------------------------------------|---------------------------------------------|-------------------------------------------------------------------------------|
| **Criar Conta**                | Dados pessoais do usuário.                    | Validação da conta.                         | 1. Confirmação da nova conta. <br> 2. Encaminhamento do usuário para selecionar um plano. |
| **Treinar e Personalização do ChatBot** | Instruções do cliente para o ChatBot.         | Retorno do ChatBot com as personalizações desejadas pelo cliente. | 1. Caso haja dúvidas, o cliente é direcionado para a central de dúvidas. |
| **Operação**                   | O que o usuário deseja como resposta.         | As respostas fornecidas pelo ChatBot.       | 1. O usuário envia a mensagem. <br> 2. O ChatBot personalizado envia a resposta para o usuário. |
| **Armazenamento de Configurações** | Dados e configurações fornecidos pelo cliente. | Configurações armazenadas no sistema.       | 1. Cliente fornece dados e configurações. <br> 2. Sistema armazena as configurações. |
| **Integração com Plataformas** | Credenciais de integração (chaves de API, etc.). | ChatBot integrado com as plataformas(WhatsApp, Telegram, Moodle etc.)       | 1. Sistema recebe credenciais. <br> 2. Realiza a integração com as plataformas. |



## Diagrama
![atividadeEngSoftwareFINAL drawio](https://github.com/user-attachments/assets/f15ddb72-d6e8-441a-8df2-598203c8f15e)





