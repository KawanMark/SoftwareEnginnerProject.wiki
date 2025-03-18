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

## RF01 – Carregar Materiais para Treinamento
- **Who:** Professor.
- **What:** Carregar slides e documentos.
- **Why:** Para treinar o chatbot com materiais específicos.
- **Relacionado a:** RN01, RN07.

## RF02 – Respostas Automáticas
- **Who:** Aluno.
- **What:** Receber respostas automáticas.
- **Why:** Para tirar dúvidas de forma rápida e eficiente.
- **Relacionado a:** RN02.

## RF03 – Encaminhamento para Atendente Humano
- **Who:** Aluno.
- **What:** Encaminhar dúvidas complexas.
- **Why:** Para garantir que questões difíceis sejam resolvidas por um humano.
- **Relacionado a:** RN02.

## RF04 – Integração com Plataformas
- **Who:** Professor/Empresa.
- **What:** Integrar o chatbot com WhatsApp, Telegram e Moodle.
- **Why:** Para oferecer suporte onde os usuários já estão.
- **Relacionado a:** RN03, RN06, RN07.

---

# 5. Requisitos Não Funcionais (RNF)

## RNF01 – Tempo de Resposta
- **Who:** Aluno.
- **What:** Resposta rápida do chatbot.
- **Why:** Para garantir uma experiência de usuário fluida.
- **Relacionado a:** RN02.

## RNF02 – Criptografia de Dados
- **Who:** Todos os usuários.
- **What:** Proteção de dados.
- **Why:** Para garantir a segurança e privacidade das informações.
- **Relacionado a:** RN04.

## RNF03 – Alta Disponibilidade
- **Who:** Todos os usuários.
- **What:** Sistema sempre disponível.
- **Why:** Para garantir que o chatbot esteja sempre acessível.
- **Relacionado a:** RN03, RN06.

## RNF04 – Interface Intuitiva
- **Who:** Todos os usuários.
- **What:** Interface amigável.
- **Why:** Para garantir uma boa experiência de usuário.
- **Relacionado a:** RN05.

---

# 6. Regras de Negócio (RN)

## RN01
- **Descrição:** O chatbot só pode ser treinado com materiais fornecidos pelo professor.
- **Relacionado a:** RF01, RNF02.

## RN02
- **Descrição:** O atendimento humano só deve ser acionado se o chatbot não resolver a dúvida.
- **Relacionado a:** RF02, RF03, RNF01.

## RN03
- **Descrição:** O pagamento do plano deve ser confirmado antes da ativação do chatbot.
- **Relacionado a:** RF04, RNF03.

## RN04
- **Descrição:** O sistema deve garantir a privacidade e segurança dos dados dos usuários.
- **Relacionado a:** RNF02.

## RN05
- **Descrição:** O sistema deve ser acessível e fácil de usar para todos os usuários.
- **Relacionado a:** RNF04.

## RN06
- **Descrição:** O chatbot deve estar disponível nas plataformas mais utilizadas pelos usuários.
- **Relacionado a:** RF04, RNF03.

## RN07
- **Descrição:** O sistema deve permitir a personalização do chatbot de acordo com as necessidades do cliente.
- **Relacionado a:** RF01, RF04.