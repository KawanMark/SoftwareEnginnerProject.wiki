# 1. Modelo de Processo de Software

O modelo de processo escolhido é o **Scrum**, um framework ágil de desenvolvimento de software. A escolha do Scrum se deve aos seguintes motivos:

## Flexibilidade
Os requisitos podem mudar ao longo do tempo, especialmente com as necessidades específicas de professores, empresas e alunos. O Scrum permite adaptações rápidas a essas mudanças.

## Entregas Frequentes
O projeto é dividido em **sprints** (ciclos de 2 a 4 semanas), com entregas de funcionalidades ao final de cada um. Isso permite feedback constante dos stakeholders.

## Colaboração
Reuniões regulares, como o **Sprint Review**, garantem que os stakeholders validem as funcionalidades e o produto atenda às expectativas.

## Priorização
As funcionalidades são organizadas em um **Product Backlog**, começando pelas mais importantes, como integração com WhatsApp e treinamento do chatbot.

## Transparência
Ferramentas como **Trello** ou **Jira** são utilizadas para acompanhar o progresso em tempo real.

---

# 2. Stakeholders e seu Impacto

## Professores
- **Impacto:** O chatbot ajuda a tirar dúvidas dos alunos e reforça o conteúdo das aulas, economizando tempo e melhorando a eficiência.

## Alunos
- **Impacto:** Recebem suporte personalizado e contínuo, melhorando o aprendizado e a experiência educacional.

## Empresas
- **Impacto:** Automatizam o atendimento ao cliente, reduzindo custos e aumentando a eficiência operacional.

## Equipe de Desenvolvimento
- **Impacto:** Responsável por implementar e manter o sistema, garantindo a qualidade e a funcionalidade do produto.

---

# 3. Técnica de Coleta de Requisitos

Escolhemos a técnica de **questionários** por ser abrangente e eficiente.

## Por que Questionários?
1. **Abrangência:** Atinge um grande número de stakeholders de forma simultânea.
2. **Eficiência:** Coleta dados de forma rápida e organizada.
3. **Anonimato:** Permite feedbacks honestos e sem viés.
4. **Custo-benefício:** Ferramentas online são gratuitas ou de baixo custo.

## Como Aplicamos
1. **Definimos os objetivos:** Descobrir necessidades de professores, alunos e empresas.
2. **Criamos perguntas objetivas:**
   - Para professores: "Quais funcionalidades você considera essenciais em um chatbot para educação?"
   - Para alunos: "Como você gostaria de interagir com o chatbot?"
   - Para empresas: "Quais são os principais desafios no atendimento ao cliente?"
3. **Usamos ferramentas online:** Google Forms para criar e distribuir os questionários.
4. **Analisamos as respostas:** Identificamos padrões e insights para definir os requisitos do sistema.

---
# 4. Requisitos Funcionais (RF)

## RF01 – O usuário deverá carregar materiais para o treinamento do seu chatbot personalizado.
- **Who:** Usuário.
- **What:** Carregar slides e documentos.
- **Why:** Para treinar o chatbot com materiais específicos.
- **Relacionado a:** RN01, RN07.
### História de Usuário:
"Como usuário, eu quero carregar slides e documentos para treinar o chatbot, porque isso permite que ele responda às dúvidas dos clientes."
### Critérios de Aceitação:
- O sistema deve aceitar arquivos nos formatos PDF, PPT e DOCX.
- O tamanho máximo do arquivo deve ser 50MB.
- O sistema deve exibir uma mensagem de confirmação após o upload.
- O professor deve poder visualizar os arquivos carregados.

### Gherkin:
 Cenário: Carregar materiais para treinamento
  Dado que o professor está logado no sistema
  E possui permissão para carregar materiais
  Quando ele selecionar o arquivo e clicar em "Enviar"
  E o sistema verificar o formato e o tamanho do arquivo
  Então o arquivo deve ser carregado com sucesso
  E o sistema deve exibir uma mensagem de confirmação.



## RF02 – O chatbot deverá fornecer respostas automáticas com base nos materiais carregados pelo usuário.
- **Who:** Usuário.
- **What:** Receber respostas automáticas.
- **Why:** Para tirar dúvidas de forma rápida e eficiente.
- **Relacionado a:** RN02.

## RF03 – O chatbot deverá encaminhar dúvidas complexas para um atendente humano.
- **Who:** Usuário.
- **What:** Encaminhar dúvidas complexas.
- **Why:** Para garantir que questões difíceis sejam resolvidas por um humano.
- **Relacionado a:** RN02.

## RF04 – O usuário deverá integrar-se com plataformas como WhatsApp, Telegram e Moodle.
- **Who:** Professor/Empresa.
- **What:** Integrar o chatbot com WhatsApp, Telegram e Moodle.
- **Why:** Para oferecer suporte onde os usuários já estão.
- **Relacionado a:** RN03, RN06, RN07.

## RF05 – O usuário deverá criar uma conta para acessar o sistema.
- **Who:** Todos os usuários.
- **What:** Criar uma conta com e-mail e senha.
- **Why:** Para garantir acesso seguro e personalizado ao sistema.
- **Relacionado a:** RN03, RN08.

## RF06 – O usuário deverá escolher um plano para personalizar o chatbot.
- **Who:** Professor/Empresa.
- **What:** Selecionar um plano (ex: Básico, Premium) com diferentes funcionalidades.
- **Why:** Para oferecer opções de personalização de acordo com as necessidades do cliente.
- **Relacionado a:** RN03, RN07, RN09.

## RF07 – O usuário deverá receber uma confirmação após a análise de conteúdo.
- **Who:** Usuário.
- **What:** Receber uma notificação de que o conteúdo foi aprovado ou reprovado.
- **Why:** Para garantir transparência no processo de ativação do chatbot.
- **Relacionado a:** RN04, RN10.

---

# 5. Requisitos Não Funcionais (RNF)

## RNF01 – O sistema deve validar o número de cartão de crédito em todas as operações de criação de usuário.
- **Who:** Sistema.
- **What:** Validar o número de cartão de crédito.
- **Why:** Para garantir que o pagamento seja processado corretamente.
- **Relacionado a:** RN03.

## RNF02 – O sistema deve permitir apenas um e-mail para cada conta cadastrada.
- **Who:** Sistema.
- **What:** Verificar a unicidade do e-mail.
- **Why:** Para evitar duplicação de contas.
- **Relacionado a:** RN08.

## RNF03 – O sistema deve criptografar os dados dos usuários em trânsito e em repouso.
- **Who:** Sistema.
- **What:** Proteger os dados dos usuários.
- **Why:** Para garantir a segurança e privacidade das informações.
- **Relacionado a:** RN04.

## RNF04 – O sistema deve estar disponível 99,9% do tempo.
- **Who:** Sistema.
- **What:** Garantir alta disponibilidade.
- **Why:** Para garantir que o chatbot esteja sempre acessível.
- **Relacionado a:** RN03, RN06.

## RNF05 – O sistema deve analisar o conteúdo carregado pelo usuário antes de ativar o chatbot.
- **Who:** Sistema.
- **What:** Analisar o conteúdo para conformidade.
- **Why:** Para garantir que o conteúdo esteja em conformidade com as políticas do sistema.
- **Relacionado a:** RN04, RN10.

---

# 6. Regras de Negócio (RN)

## RN01 – O chatbot só pode ser treinado com materiais fornecidos pelo professor.
- **Descrição:** O treinamento do chatbot é limitado aos materiais carregados pelo professor.
- **Relacionado a:** RF01, RNF03.

## RN02 – O atendimento humano só deve ser acionado se o chatbot não resolver a dúvida.
- **Descrição:** O chatbot deve tentar resolver a dúvida antes de encaminhar para um humano.
- **Relacionado a:** RF02, RF03, RNF01.

## RN03 – O pagamento do plano deve ser confirmado antes da ativação do chatbot.
- **Descrição:** O chatbot só é ativado após a confirmação do pagamento.
- **Relacionado a:** RF04, RF05, RF06, RNF01, RNF04.

## RN04 – O sistema deve garantir a privacidade e segurança dos dados dos usuários.
- **Descrição:** Todos os dados devem ser protegidos.
- **Relacionado a:** RNF03, RNF05.

## RN05 – O sistema deve ser acessível e fácil de usar para todos os usuários.
- **Descrição:** A interface deve ser intuitiva.
- **Relacionado a:** RNF04.

## RN06 – O chatbot deve estar disponível nas plataformas mais utilizadas pelos usuários.
- **Descrição:** O suporte deve ser oferecido nas plataformas preferenciais dos usuários.
- **Relacionado a:** RF04, RNF04.

## RN07 – O sistema deve permitir a personalização do chatbot de acordo com as necessidades do cliente.
- **Descrição:** O chatbot deve ser personalizável.
- **Relacionado a:** RF01, RF04, RF06.

## RN08 – O usuário deve criar uma conta para acessar o sistema.
- **Descrição:** A criação de conta é obrigatória.
- **Relacionado a:** RF05, RNF02.

## RN09 – O usuário deve escolher um plano para personalizar o chatbot.
- **Descrição:** A escolha do plano é obrigatória.
- **Relacionado a:** RF06.

## RN10 – Todo conteúdo carregado para treinamento do chatbot será analisado antes da ativação.
- **Descrição:** O conteúdo será revisado para conformidade.
- **Relacionado a:** RF07, RNF05.