# 📐 Arquitetura e UML

Nesta seção, detalhamos a estrutura fundamental do **StudyForge**, justificando as escolhas arquiteturais e apresentando a modelagem de classes que sustenta o sistema.

---

## 🏗️ Justificativa da Complexidade do Projeto

O projeto Study Forge apresenta uma complexidade não trivial que justifica o uso do paradigma orientado a objetos através dos seguintes pontos:

**Comportamentos Polimórficos e Tomada de Decisão:** O sistema não possui um fluxo único. A lógica de processamento de uma "Demanda" muda radicalmente conforme sua categoria (Infraestrutura vs. Pedagógico). Enquanto uma demanda de infraestrutura exige cálculos de orçamento e fluxos de licitação, um pedagógico foca em índices de aprendizagem e alocação de reforço escolar.

**Regras de Negócio Explícitas:** Existem regras que dependem do estado e do tipo dos objetos, como a priorização dinâmica de urgências (ex: falta de merenda) que altera o ciclo de vida da demanda, pulando etapas burocráticas.

**Hierarquias de Especialização:** O sistema gerencia múltiplos perfis de usuários (Professor, Gestor, Secretário, Aluno) com permissões e métodos distintos, exigindo uma estrutura de herança robusta para evitar a duplicação de código e garantir a extensibilidade.

**Relações de Dependência Complexas:** A utilização de relações de composição e agregação demonstra uma modelagem de dados que reflete a interdependência do mundo real, indo muito além de um cadastro simples (CRUD).

**Arquitetura e Padrões de Projeto:** Para manter o sistema desacoplado, serão aplicados padrões como o Factory (para criação de diferentes tipos de demandas) e Observer (para notificações automáticas ao Secretário), garantindo que o software seja robusto e fácil de manter.

---

## 📊 Diagrama de Classes (UML)

O diagrama abaixo representa a estrutura consolidada do sistema, incluindo as hierarquias de usuários, demandas, mixins de auditoria e os padrões de projeto aplicados.

<img width="2820" height="3098" alt="Diagrama UML StudyForge" src="https://github.com/user-attachments/assets/25b640c7-01f9-45fb-8c3c-5ab45dfcc334" />




---

## 🔝 Hierarquias Previstas

### **Hierarquia de Perfis de Usuário**
* **Classe Base (Abstrata):** Usuário
* **Subclasses:** Secretário, Gestor, Professor e Aluno
* **Justificativa:** Ao mesmo tempo que cada pessoa/usuário no sistema deve possuir dados semelhantes, como CPF, ID e login, o sistema orientado a objetos possui 4 perfis de pessoas diferentes, cada um com seus papéis individuais e distintos (métodos próprios). O secretário é quem tem uma visão macro e maior poder administrativo sobre o programa, o gestor tem um visão direcionada à escola que pertence e permissões apenas sobre a mesma, professores tem que ter permissões concedidas pelos gestores de suas escolas e alunos só podem visualizar e interagir com ferramentas que são concedidas pelos gestores e professores. A divisão do sistema em níveis de acesso hierárquico e a manutenibilidade justifica o uso de diferentes níveis de pessoas/usuários. Essa hierarquia cumpre o requisito de abstração conceitual exigido.

### **Hierarquia de Demandas**
* **Classe Base (Abstrata):** Demanda
* **Subclasses:** DemandaInfraestrutura e DemandaPedagógica
* **Justificativa:** Existem dois tipos de ações no programa, uma voltada para a parte de infraestrutura escolar (solicitação de verba, reparo de recursos etc) e outra voltada para a educação em si (relatórios de desempenhos, solicitação de reforço etc). Embora as demandas possuam características semelhantes, existe a necessidade da hierarquia para ocorrência do polimorfismo, individualizando o comportamento da demanda à depender do tipo dela. Essa hierarquia cumpre o requisito de variação de comportamento fundamental no sistema.

---
[[Acesse os Padrões e SOLID|Padroes-e-SOLID]] | [[Voltar para a Home|Home]]