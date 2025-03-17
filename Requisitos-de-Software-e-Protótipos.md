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

# Como Aplicamos o Scrum na SyndraIA

## Product Backlog
Listamos as funcionalidades prioritárias, como:
- Integração com WhatsApp, Telegram e Moodle.
- Treinamento do chatbot com slides e documentos.
- Respostas automáticas e encaminhamento para atendentes humanos.

## Sprints
- **Sprint 1:** Integração com WhatsApp e respostas automáticas.
- **Sprint 2:** Treinamento do chatbot com slides e documentos.
- **Sprint 3:** Integração com Moodle e Telegram.

## Reuniões
- **Daily Scrum:** Alinhamento diário da equipe.
- **Sprint Planning:** Planejamento do sprint.
- **Sprint Review:** Apresentação das funcionalidades desenvolvidas.
- **Retrospectiva:** Avaliação do sprint e identificação de melhorias.

## Entregas Incrementais
- Após o **Sprint 1**, os professores já podem usar o chatbot no WhatsApp.
- Após o **Sprint 2**, o chatbot é treinado com slides e documentos.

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

# 4. Requisitos Funcionais

- O chatbot deve responder perguntas dos alunos com base nos materiais fornecidos pelo professor.
- O sistema deve permitir que o professor carregue slides e documentos para treinar o chatbot.
- O chatbot deve integrar-se com plataformas como WhatsApp, Telegram e Moodle.
- O chatbot deve encaminhar questões complexas para atendentes humanos.

---

# 5. Requisitos Não Funcionais

## 1. Performance
- **Tempo de Resposta:** Menos de 2 segundos.
- **Escalabilidade:** Suportar inicialmente até 1.000 usuários simultâneos.
- **Linguagem de Programação:** Python com frameworks como FastAPI ou Flask.

## 2. Segurança
- **Criptografia:** Dados criptografados em trânsito (HTTPS) e em repouso (AES-256).
- **Autenticação:** 2FA (Autenticação de Dois Fatores) para acesso administrativo.
- **Banco de Dados:** PostgreSQL com backups regulares.
- **Proteção contra Ataques:** Defesa contra SQL Injection e XSS.

## 3. Disponibilidade
- **Uptime:** 99,9% de disponibilidade.
- **Infraestrutura:** AWS ou Google Cloud com balanceamento de carga.
- **Monitoramento:** Alertas em caso de falhas.

## 4. Usabilidade
- **Interface Intuitiva:** Respostas claras e opções de menu organizadas.
- **Acessibilidade:** Segue diretrizes WCAG (Web Content Accessibility Guidelines).
- **Documentação:** Clara e detalhada para usuários finais.

## 5. Interoperabilidade
- **Integração com Plataformas:** WhatsApp, Telegram e Moodle.
- **Padrões de Comunicação:** RESTful APIs ou WebSockets.
- **Formato de Dados:** JSON para troca de dados.

---

# 6. Regras de Negócio

- O chatbot só pode ser treinado com materiais fornecidos pelo professor.
- O atendimento humano só deve ser acionado se o chatbot não resolver a dúvida.
- O pagamento do plano deve ser confirmado antes da ativação do chatbot.