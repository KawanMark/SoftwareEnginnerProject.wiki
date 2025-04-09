# 1. Modelo de Processo de Software

O modelo de processo escolhido é o **Scrum**, um framework ágil de desenvolvimento de software. A escolha do Scrum se deve aos seguintes motivos:

## Flexibilidade 
* Adaptação rápida a mudanças de requisitos

##  Entregas Frequentes 
* Sprints de 2-4 semanas
* Feedback constante

## Colaboração 
* Sprint Reviews regulares
* Validação contínua

## Priorização 
* Product Backlog organizado
* Começando pelas funcionalidades mais importantes

## Transparência 
* Uso de Trello/Jira
* Acompanhamento em tempo real

---

# 2. Stakeholders e seu Impacto

## Professores
- **Impacto:** O chatbot ajuda a tirar dúvidas dos alunos e reforça o conteúdo das aulas, economizando tempo e melhorando a eficiência.

## Alunos
- **Impacto:** Recebem suporte personalizado e contínuo, melhorando o aprendizado e a experiência educacional.

## Empresas
- **Impacto:** Automatizam o atendimento ao cliente, reduzindo custos e aumentando a eficiência operacional.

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

## RF01 – O usuário deverá criar uma conta para acessar o sistema.
- **Who:** Todos os usuários.
- **What:** Criar uma conta com e-mail e senha.
- **Why:** Para garantir acesso seguro e personalizado ao sistema.
- **Relacionado a:** RN03, RN08.

### História de Usuário:
"Como usuário, eu quero criar uma conta com e-mail e senha, porque isso me permite acessar o sistema de forma segura e personalizada."

### Critérios de Aceitação
- O sistema deve validar o formato do e-mail.

- O sistema deve confirmar o cadastro com uma mensagem de sucesso.

- O usuário deve receber um e-mail de confirmação após o cadastro.

### gherkin
Cenário: Criar conta

  Dado que o usuário está na página de cadastro

  Quando ele inserir um e-mail válido e uma senha com no mínimo 8 caracteres

  E clicar em "Cadastrar"

  Então o sistema deve criar a conta com sucesso

  E exibir uma mensagem de confirmação.


## RF02 – O usuário deverá escolher um plano para personalizar o chatbot.
- **Who:** Professor/Empresa.
- **What:** Selecionar um plano (ex: Básico, Premium) com diferentes funcionalidades.
- **Why:** Para oferecer opções de personalização de acordo com as necessidades do cliente.
- **Relacionado a:** RN03, RN07, RN09.

### História de Usuário:
"Como professor, eu quero escolher um plano (Básico ou Premium) para personalizar o chatbot, porque isso me permite ter funcionalidades adequadas às minhas necessidades."

### Critérios de Aceitação
- O sistema deve exibir os planos disponíveis (Básico e Premium).

- O usuário deve poder selecionar um plano antes de ativar o chatbot.

- O sistema deve confirmar a escolha do plano com uma mensagem.

- O chatbot deve ser ativado após a confirmação do pagamento.

### gherkin
Cenário: Escolher plano Premium

  Dado que o professor está logado no sistema

  E deseja personalizar o chatbot

  Quando ele selecionar o plano Premium

  E confirmar o pagamento

  Então o chatbot deve ser ativado com as funcionalidades do plano Premium

  E o sistema deve exibir uma mensagem de confirmação.


## RF03 – O usuário poderá fazer upgrade do seu plano a qualquer momento.

- **Who:** Usuario.  
- **What:** Realizar upgrade de plano.  
- **Why:** Para que o usuário possa acessar novas funcionalidades conforme suas necessidades evoluírem.  
- **Relacionado a:** RF02.

### História de Usuário:

"Como professor, eu quero poder fazer upgrade do meu plano a qualquer momento, para desbloquear mais funcionalidades conforme minha demanda crescer."

### Critérios de Aceitação

- O sistema deve exibir a opção de upgrade.  
- O sistema deve informar as funcionalidades adicionais dos demais planos.  
- O upgrade só será efetivado após a confirmação do pagamento.  
- O sistema deve notificar o usuário com uma mensagem de confirmação do upgrade.  
- O novo plano deve estar disponível imediatamente após a confirmação do pagamento.


### gherkin
Cenário: Realizar upgrade do plano Básico para o Premium

  Dado que o professor está logado no sistema

  E possui atualmente o plano Básico

  Quando ele acessar a opção de upgrade de plano

  E confirmar o pagamento

  Então o sistema deve atualizar o plano do professor

  E exibir uma mensagem de confirmação do upgrade

  E o chatbot deve ser atualizado com as funcionalidades do plano escolhido


## RF04 – O usuário poderá cancelar seu plano atual e retornar ao plano gratuito.

- **Who:** Usuario.  
- **What:** Cancelar o plano atual e retornar ao plano gratuito.  
- **Why:** Para permitir que o usuário tenha flexibilidade e controle sobre sua assinatura conforme suas necessidades.  
- **Relacionado a:** RF02, RF03.

### História de Usuário:

"Como professor, eu quero poder cancelar meu plano e voltar para o plano gratuito, caso eu não precise mais das funcionalidades avançadas."

### Critérios de Aceitação

- O sistema deve exibir a opção de cancelamento de plano.  
- O sistema deve solicitar confirmação antes de realizar o cancelamento.  
- Após o cancelamento, o usuário deve ser migrado imediatamente para o plano gratuito.  
- O sistema deve notificar o usuário com uma mensagem de confirmação do cancelamento.  
- As funcionalidades do plano anterior devem ser desativadas após o cancelamento.

### Gherkin

Cenário: Cancelar o plano Premium e retornar ao plano gratuito

  Dado que o professor está logado no sistema

  E possui atualmente o plano Premium

  Quando ele acessar a opção de cancelamento de plano

  E confirmar o cancelamento

  Então o sistema deve migrar o usuário para o plano gratuito

  E desativar as funcionalidades do plano Premium

  E o sistema deve exibir uma mensagem de confirmação do cancelamento


## RF05 – O usuário deverá carregar materiais para o treinamento do seu chatbot personalizado.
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



## RF06 – O usuário deverá receber uma confirmação após a análise de conteúdo.
- **Who:** Usuário.
- **What:** Receber uma notificação de que o conteúdo foi aprovado ou reprovado.
- **Why:** Para garantir transparência no processo de ativação do chatbot.
- **Relacionado a:** RN04, RN10.

### História de Usuário:
"Como administrador, eu quero analisar o conteúdo carregado pelo usuário antes de ativar o chatbot, porque isso garante que o conteúdo esteja em conformidade com as políticas do sistema."

### Critérios de Aceitação
- O sistema deve analisar o conteúdo carregado pelo usuário.

- O administrador deve receber uma notificação para revisar o conteúdo.

- O sistema deve exibir uma mensagem de aprovação ou reprovação do conteúdo.

- O chatbot só deve ser ativado após a aprovação do conteúdo.

### gherkin
Cenário: Analisar conteúdo carregado

  Dado que o usuário carregou materiais para treinamento

  Quando o sistema analisar o conteúdo

  E o administrador aprovar o conteúdo

  Então o chatbot deve ser ativado

  E o usuário deve receber uma notificação de aprovação.


## RF07 – O chatbot deverá fornecer respostas automáticas com base nos materiais carregados pelo usuário.
- **Who:** Usuário.
- **What:** Receber respostas automáticas.
- **Why:** Para tirar dúvidas de forma rápida e eficiente.
- **Relacionado a:** RN02.

### História de Usuário:
"Como aluno, eu quero receber respostas automáticas do chatbot, porque isso me ajuda a tirar dúvidas de forma rápida e eficiente."

### Critérios de Aceitação
- O chatbot deve responder em menos de 2 segundos.

- As respostas devem ser baseadas nos materiais carregados pelo professor.
 
- O chatbot deve identificar palavras-chave nas perguntas dos alunos.

- O aluno deve poder visualizar a resposta imediatamente.


### gherkin
Cenário: Receber resposta automática

  Dado que o aluno está logado no sistema

  E o chatbot está treinado com materiais

  Quando o aluno fizer uma pergunta

  Então o chatbot deve responder em menos de 2 segundos

  E a resposta deve ser baseada nos materiais carregados.


## RF08 – O chatbot deverá encaminhar dúvidas complexas para um atendente humano.
- **Who:** Usuário.
- **What:** Encaminhar dúvidas complexas.
- **Why:** Para garantir que questões difíceis sejam resolvidas por um humano.
- **Relacionado a:** RN02.

### História de Usuário:
"Como aluno, eu quero que o chatbot encaminhe dúvidas complexas para um atendente humano, porque isso garante que questões difíceis sejam resolvidas de forma adequada."

### Critérios de Aceitação
- O chatbot deve identificar quando uma dúvida é complexa.

- O sistema deve notificar o atendente humano sobre a dúvida.

- O aluno deve receber uma confirmação de que a dúvida foi encaminhada.

- O atendente humano deve poder responder à dúvida em até 24 horas.

### gherkin
Cenário: Encaminhar dúvida complexa

  Dado que o aluno está logado no sistema

  E o chatbot não consegue responder à dúvida

  Quando o chatbot identificar a dúvida como complexa

  Então ele deve encaminhar a dúvida para um atendente humano

  E o aluno deve receber uma confirmação de encaminhamento.

## RF09 – O usuário deverá integrar-se com plataformas como WhatsApp, Telegram e Moodle.
- **Who:** Professor/Empresa.
- **What:** Integrar o chatbot com WhatsApp, Telegram e Moodle.
- **Why:** Para oferecer suporte onde os usuários já estão.
- **Relacionado a:** RN03, RN06, RN07.

### História de Usuário:
"Como professor, eu quero integrar o chatbot com WhatsApp, Telegram e Moodle, porque isso permite oferecer suporte onde os alunos já estão."

### Critérios de Aceitação
- O sistema deve permitir a integração com WhatsApp, Telegram e Moodle.

- O chatbot deve funcionar corretamente em todas as plataformas integradas.

- O professor deve poder configurar as integrações de forma simples.

- O sistema deve exibir uma mensagem de confirmação após a integração.

### gherkin
Cenário: Integrar chatbot com WhatsApp

  Dado que o professor está logado no sistema

  E possui permissão para configurar integrações

  Quando ele selecionar a opção "Integrar com WhatsApp"

  E inserir as credenciais necessárias

  Então o chatbot deve ser integrado com sucesso

  E o sistema deve exibir uma mensagem de confirmação.






## RF10 – O sistema deve permitir que o usuário compartilhe o chatbot com outros usuários por meio de um email.

- **Who:**  Usuário  
- **What:** Compartilhar o chatbot com outros usuários.  
- **Why:**  Para permitir que múltiplos usuários utilizem o chatbot após a ativação.  

### História de Usuário  
"Como usuário, eu quero compartilhar o chatbot com outras pessoas, para que elas também possam utilizá-lo."  

### Critérios de Aceitação  
- O chatbot só pode ser compartilhado após a aprovação e revisão do conteúdo.  
- O sistema deve permitir que o usuário compartilhe o chatbot aprovado.  
- O chatbot deve estar visível para todos os usuários que receberam o email.  

### gherkin  

Cenário: Compartilhar chatbot com outros usuários  

  Dado que o conteúdo do chatbot foi aprovado e revisado  
  
  Quando o usuário desejar compartilhar o chatbot  
  
  Então o sistema deve permitir a o compartilhamento por meio de um email 
  
  E os demais usuários podem ter acesso ao chatbot.  
 

## RF11 – Todos os usuários que receberam o emal poderão acessar os chatbots compartilhados.

- **Who:**  Usuários que recebaram o email de compartilhamento do chatbot

- **What:** Acessar, por meio do email, os chatbots compartilhados por outros usuários.  

- **Why:**  Para permitir que qualquer usuário que recebeu o email possa interagir com os chatbots compartilhados. 

### História de Usuário  
"Como usuário, eu quero poder acessar os chatbots compartilhados por outros usuários para que eu possa interagir com diferentes chatbots disponíveis no sistema."  

### Critérios de Aceitação  
- Qualquer usuário que recebeu o email pode acessar chatbots compartilhados por outros usuários.  
- O sistema deve garantir que o chatbot esteja disponível para acesso assim que o email for compartilhado.  
 

### gherkin  

Cenário: Acessar chatbot compartilhado  

  Dado que o chatbot foi aprovado e compartilhado
  
  Quando o usuário desejar acessar o chatbot

  Então o sistema deve permitir que o usuário interaja com o chatbot compartilhado
 
  E o usuário deve ter acesso total ao chatbot compartilhado.  


## RF12 – O sistema deve permitir que usuários vendam seus chatbots

- **Who:** Usuários que criam chatbots  

- **What:** Vender seus chatbots na plataforma  

- **Why:** Para permitir a monetização dos chatbots desenvolvidos e compartilhados pelos usuários  

### História de Usuário  
"Como criador de chatbot, eu quero poder vender meus chatbots por meio da plataforma para que eu possa monetizar as soluções que desenvolvi."  

### Critérios de Aceitação  
- O usuário criador deve poder definir um preço para o chatbot.  
- O sistema deve disponibilizar o chatbot na loja ou seção de venda após aprovação.  
- Outros usuários devem poder adquirir o chatbot.  
- O sistema deve registrar a compra e liberar o acesso ao comprador.  
- O criador deve ter acesso às informações de vendas (quantidade e valor).  

### gherkin  

Cenário: Vender chatbot pela plataforma  

  Dado que o usuário criou um chatbot e definiu um preço  

  E o chatbot foi aprovado pela moderação  

  Quando outro usuário visualizar o chatbot na loja e decidir comprá-lo  

  Então o sistema deve processar a compra  

  E liberar o acesso do chatbot ao comprador  

  E registrar a venda para o criador do chatbot  


## RF13 – O sistema deve permitir que usuários comprem chatbots

- **Who:** Usuários que desejam utilizar chatbots criados por outros  

- **What:** Comprar chatbots disponíveis na plataforma  

- **Why:** Para permitir que usuários adquiram soluções prontas e utilizem os chatbots em seus próprios contextos  

### História de Usuário  
"Como usuário, eu quero poder comprar chatbots criados por outros usuários para que eu possa utilizá-los de acordo com as minhas necessidades."  

### Critérios de Aceitação  
- O usuário deve conseguir visualizar os chatbots disponíveis para compra na plataforma.  
- O sistema deve exibir o valor do chatbot antes da confirmação da compra.  
- O sistema deve processar o pagamento e confirmar a transação.  
- O sistema deve liberar o acesso ao chatbot imediatamente após a compra.   

### gherkin  

Cenário: Comprar chatbot pela plataforma  

  Dado que existem chatbots disponíveis para compra na plataforma  

  E o usuário está logado no sistema  

  Quando o usuário selecionar um chatbot e confirmar a compra  

  Então o sistema deve processar o pagamento  

  E liberar o acesso ao chatbot adquirido  

  E registrar a compra na conta do usuário  


## RF14 – O sistema deve permitir que o usuário saia do aplicativo

- **Who:** Usuários logados no sistema  
- **What:** Sair do aplicativo  
- **Why:** Para garantir a segurança e privacidade dos dados do usuário ao encerrar a sessão  

### História de Usuário  
"Como usuário, eu quero poder sair do aplicativo para garantir que meus dados fiquem protegidos e minha sessão seja encerrada corretamente."

### Critérios de Aceitação  
- O sistema deve apresentar uma opção visível de logout para o usuário logado  
- Ao selecionar a opção de logout, a sessão do usuário deve ser encerrada  
- O sistema deve redirecionar o usuário para a tela de login após o logout  

### Gherkin  
Cenário: Sair do aplicativo

  Dado que o usuário está logado no sistema

  Quando o usuário selecionar a opção de logout

  Então o sistema deve encerrar a sessão atual

  E redirecionar o usuário para a tela de login

  E garantir que nenhum dado da sessão anterior permaneça armazenado


---

# 5. Requisitos Não Funcionais (RNF)

## RNF01 – O sistema deve validar o número de cartão de crédito em todas as operações de criação de usuário.
- **Who:** Sistema.
- **What:** Validar o número de cartão de crédito.
- **Why:** Para garantir que o pagamento seja processado corretamente.
- **Relacionado a:** RN03.

### Critérios de Aceitação:

- Validar formato do número (16-19 dígitos)

- Rejeitar números inválidos imediatamente

- Aceitar apenas cartões válidos de bandeiras reconhecidas

### Gherkin:
Cenário: Rejeitar cartão inválido

  Dado que o usuário está no processo de pagamento

  Quando ele inserir um número de cartão inválido

  Então o sistema deve rejeitar o cartão

  E solicitar um novo número

## RNF02 – O sistema deve permitir apenas um e-mail para cada conta cadastrada.
- **Who:** Sistema.
- **What:** Verificar a unicidade do e-mail.
- **Why:** Para evitar duplicação de contas.
- **Relacionado a:** RN08.

### Critérios de Aceitação:

- Verificar se e-mail já está cadastrado

- Bloquear cadastro com e-mail duplicado

- Oferecer recuperação de conta quando e-mail existir

### Gherkin:
Cenário: Tentativa de cadastro com e-mail existente

  Dado que o e-mail "user@example.com" já está cadastrado

  Quando um novo usuário tentar cadastrar com o mesmo e-mail

  Então o sistema deve exibir mensagem "E-mail já cadastrado"

  E oferecer opção de recuperação de senha

## RNF03 – O sistema deve criptografar os dados dos usuários em trânsito e em repouso.
- **Who:** Sistema.
- **What:** Proteger os dados dos usuários.
- **Why:** Para garantir a segurança e privacidade das informações.
- **Relacionado a:** RN04.

### Critérios de Aceitação:

- Criptografar dados sensíveis no banco (AES-256)

- Nunca armazenar senhas em texto claro (usar bcrypt)

- Certificado SSL válido e atualizado

### Gherkin:
Cenário: Verificar segurança dos dados

  Dado que o usuário está cadastrando uma senha

  Quando o sistema armazenar a senha

  Então ela deve estar criptografada no banco de dados

  E não deve ser legível em nenhum momento

## RNF04 – O sistema deve estar disponível 99,9% do tempo.
- **Who:** Sistema.
- **What:** Garantir alta disponibilidade.
- **Why:** Para garantir que o chatbot esteja sempre acessível.
- **Relacionado a:** RN03, RN06.

### Critérios de Aceitação:
- Tempo de inatividade máximo de 43 minutos/mês

- Plano de contingência para falhas

### Gherkin:

Cenário: Verificar disponibilidade do sistema

  Quando ocorrer uma requisição ao servidor

  Então a resposta deve ser recebida em menos de 2 segundos

  E com código de status 200

## RNF05 – O sistema deve analisar o conteúdo carregado pelo usuário antes de ativar o chatbot.
- **Who:** Sistema.
- **What:** Analisar o conteúdo para conformidade.
- **Why:** Para garantir que o conteúdo esteja em conformidade com as políticas do sistema.
- **Relacionado a:** RN04, RN10.

### Critérios de Aceitação:
- Verificar conteúdo contra lista de termos proibidos

- Identificar material potencialmente ofensivo

- Permitir revisão manual quando necessário

- Notificar usuário sobre resultado em até 24h

### Gherkin:

Cenário: Análise automática de conteúdo

  Dado que o usuário carregou um material

  Quando o sistema analisar o conteúdo

  E não encontrar violações

  Então o conteúdo deve ser aprovado automaticamente

  E o usuário notificado

---

# 6. Regras de Negócio (RN)

## RN01 – O chatbot só pode ser treinado com materiais fornecidos pelo usuário.
- **Descrição:** O treinamento do chatbot é limitado aos materiais carregados pelo usuário.
- **Relacionado a:** RF01, RNF03.

### Critérios de Aceitação:
- Validar autoria dos materiais carregados

- Permitir apenas formatos pré-aprovados (PDF, PPT, DOCX)

- Limitar tamanho dos arquivos (50MB)

- Registrar log de todos os materiais utilizados

### Gherkin:
Cenário: Tentativa de usar material não autorizado

  Dado que o professor tentou carregar um link externo

  Quando o sistema verificar o conteúdo

  Então deve rejeitar o material

  E solicitar upload de arquivo próprio



## RN02 – O atendimento humano só deve ser acionado se o chatbot não resolver a dúvida.
- **Descrição:** O chatbot deve tentar resolver a dúvida antes de encaminhar para um humano.
- **Relacionado a:** RF02, RF03, RNF01.

### Critérios de Aceitação:
- Definir limiar de confiança para respostas (80%)

- Registrar motivo do encaminhamento

- Garantir resposta humana em até 24h

- Notificar usuário sobre o encaminhamento

### Gherkin:

Cenário: Encaminhamento para atendente humano

  Dado que o chatbot não reconhece a pergunta

  Quando a confiança na resposta for abaixo de 80%

  Então a dúvida deve ser encaminhada

  E o usuário notificado sobre o prazo

## RN03 – O pagamento do plano deve ser confirmado antes da ativação do chatbot.
- **Descrição:** O chatbot só é ativado após a confirmação do pagamento.
- **Relacionado a:** RF04, RF05, RF06, RNF01, RNF04.

### Critérios de Aceitação:
- Integração com gateway de pagamento confiável

- Validar confirmação antes de ativar

- Permitir apenas períodos pagos

- Cancelar automaticamente em caso de não pagamento

### Gherkin:
Cenário: Ativação pós-pagamento

  Dado que o usuário selecionou um plano

  Quando o pagamento for confirmado

  Então o chatbot deve ser ativado

  E enviar e-mail de confirmação

## RN04 – O sistema deve garantir a privacidade e segurança dos dados dos usuários.
- **Descrição:** Todos os dados devem ser protegidos.
- **Relacionado a:** RNF03, RNF05.

### Critérios de Aceitação:
- Cumprir LGPD para tratamento de dados

- Controle de acesso baseado em roles

- Registrar todos os acessos a dados sensíveis

- Permitir exclusão de dados quando solicitado

### Gherkin:
Cenário: Solicitação de exclusão de dados

  Dado que o usuário solicitou exclusão

  Quando o processamento for concluído

  Então todos os dados pessoais devem ser removidos

  E confirmar por e-mail a exclusão

## RN05 – O sistema deve ser acessível e fácil de usar para todos os usuários.
- **Descrição:** A interface deve ser intuitiva.
- **Relacionado a:** RNF04.

### Critérios de Aceitação:

- Taxa de sucesso >90% em testes de usabilidade

- Feedback positivo em 85% das pesquisas

### Gherkin:
Cenário: Navegação por usuário com deficiência visual

  Dado que um usuário utiliza leitor de tela

  Quando acessar a interface

  Então todos os elementos devem ser anunciados corretamente

  E a navegação por teclado deve funcionar

## RN06 – O chatbot deve estar disponível nas plataformas mais utilizadas pelos usuários.
- **Descrição:** O suporte deve ser oferecido nas plataformas preferenciais dos usuários.
- **Relacionado a:** RF04, RNF04.

### História de Usuário:
"Como professor, eu quero escolher um plano (Básico ou Premium) para personalizar o chatbot, porque isso me permite ter funcionalidades adequadas às minhas necessidades."

### Critérios de Aceitação
- O sistema deve exibir os planos disponíveis (Básico e Premium).

- O usuário deve poder selecionar um plano antes de ativar o chatbot.

- O sistema deve confirmar a escolha do plano com uma mensagem.

- O chatbot deve ser ativado após a confirmação do pagamento.

### gherkin

Cenário: Escolher plano Premium
  Dado que o professor está logado no sistema

  E deseja personalizar o chatbot

  Quando ele selecionar o plano Premium

  E confirmar o pagamento

  Então o chatbot deve ser ativado com as funcionalidades do plano Premium

  E o sistema deve exibir uma mensagem de confirmação.



## RN07 – O sistema deve permitir a personalização do chatbot de acordo com as necessidades do cliente.
- **Descrição:** O chatbot deve ser personalizável.
- **Relacionado a:** RF01, RF04, RF06.

### Critérios de Aceitação
- O sistema deve analisar o conteúdo carregado pelo usuário.

- O administrador deve receber uma notificação para revisar o conteúdo.

- O sistema deve exibir uma mensagem de aprovação ou reprovação do conteúdo.

- O chatbot só deve ser ativado após a aprovação do conteúdo.

### gherkin
Cenário: Analisar conteúdo carregado

  Dado que o usuário carregou materiais para treinamento

  Quando o sistema analisar o conteúdo

  E o administrador aprovar o conteúdo

  Então o chatbot deve ser ativado

  E o usuário deve receber uma notificação de aprovação.


## RN08 – O usuário deve criar uma conta para acessar o sistema.
- **Descrição:** A criação de conta é obrigatória.
- **Relacionado a:** RF05, RNF02.

### Critérios de Aceitação
- O sistema deve permitir que o usuário insira seus dados para cadastro.
- O sistema deve validar os dados fornecidos pelo usuário.
- O sistema deve enviar um e-mail de verificação para confirmação da conta.
- O usuário só deve poder acessar o sistema após a verificação do e-mail.

### gherkin
Cenário: Criar conta para acessar o sistema

 Dado que o usuário preencheu o formulário de cadastro

 Quando o sistema validar os dados fornecidos

 E enviar um e-mail de verificação
 
 E o usuário confirmar o e-mail

 Então a conta deve ser ativada
 
 E o usuário deve ter acesso ao sistema.


## RN09 – Todo conteúdo carregado para treinamento do chatbot será analisado antes da ativação.
- **Descrição:** O conteúdo será revisado para conformidade.
- **Relacionado a:** RF07, RNF05.

### Critérios de Aceitação
- O sistema deve analisar todo o conteúdo carregado pelo usuário para treinamento do chatbot.

- O sistema deve exibir uma mensagem de aprovação ou reprovação após a análise do conteúdo.

- O chatbot só deve ser ativado após a aprovação do conteúdo.


### gherkin
Cenário: Analisar conteúdo carregado

 Dado que o usuário carregou materiais para treinamento

 Quando o sistema analisar o conteúdo

 E o conteúdo for aprovado

 Então o chatbot deve ser ativado

 E o usuário deve receber uma notificação de aprovação
