# ⚖️ Regras de Negócio e Integridade (RN)

As Regras de Negócio do **StudyForge** garantem que o sistema não seja apenas um cadastro de dados, mas um motor de decisão inteligente que assegura a integridade dos processos educacionais e administrativos.

---

## 📊 Resumo das Regras

| ID | Título | Impacto Técnico |
| :--- | :--- | :--- |
| **RN01** | Controle de Acesso | Hierarquia e Visibilidade |
| **RN02** | Fluxo de Licitação | Mudança de Estado (State) |
| **RN03** | Alerta de Evasão | Automação via Factory |
| **RN04** | Validação Pedagógica | Lógica de Negócio Pré-Persistência |
| **RN05** | Auditoria Crítica | Herança Múltipla (Mixin) |
| **RN06** | Notificação de Urgência | Padrão Observer |
| **RN07** | Integridade Territorial | Validação de Atributos (Setters) |
| **RN08** | Choque de Horários | Validação de Concorrência |
| **RN09** | Gestão de Lotação | Restrição de Agregação |
| **RN10** | Identidade Única | Tratamento de Exceções |

---

## 📝 Detalhamento das Regras

### **RN01 - Controle de Acesso e Contexto**
O sistema garante que cada usuário acesse apenas dados de sua esfera de atuação:
* **Secretário:** Visão macro do Município.
* **Gestor:** Administração restrita à sua Escola.
* **Professor:** Gestão limitada às suas Turmas.
* **Aluno:** Visualização apenas de sua própria Turma.

### **RN02 - Fluxo de Licitação (Infraestrutura)**
Se o custo de uma `DemandaInfraestrutura` for **> R$ 15.000,00**, o sistema bloqueia o envio imediato e altera o status para `Aguardando Licitação`, exigindo assinatura digital do Secretário.

### **RN03 - Gatilho de Alerta de Evasão**
Sempre que a frequência de uma turma cair abaixo de **75%**, a `DemandaFactory` cria automaticamente uma `DemandaPedagogica` com prioridade **Alta** para busca ativa de alunos.

### **RN04 - Validação de Aula de Reforço**
O agendamento de reforço escolar só é permitido se o índice de lacuna de conteúdo ($I_L$) for **> 30%**. O sistema realiza esse cálculo comparando o conteúdo ministrado vs. o planejado.

### **RN05 - Auditoria de Operações Críticas**
Utilizamos o `AuditMixin` para rastrear qualquer alteração em dados sensíveis (verbas e notas). O sistema registra:
* `ID do Usuário`
* `Timestamp` (Data/Hora exata)
* `Valor Anterior` e `Valor Novo`



### **RN06 - Notificação de Eventos Críticos**
Demandas marcadas como **"Críticas"** (ex: falta de merenda ou risco estrutural) acionam o `Notificador (Observer)`, enviando alertas instantâneos para o painel do Secretário e do Gestor.

### **RN07 - Padronização Territorial (UF)**
Todo Município deve possuir uma UF válida. O sistema utiliza **Setters** para garantir que a entrada seja sempre de 2 caracteres alfabéticos em caixa alta (Ex: CE, PB, SP).

### **RN08 - Bloqueio de Choque de Horários**
O sistema impede que um Professor seja alocado em duas turmas diferentes no mesmo horário. A validação ocorre na classe `Escola` antes de confirmar o vínculo.

### **RN09 - Gestão de Lotação Máxima**
A classe `Turma` consulta a capacidade física da `Sala` vinculada. Se o número de alunos matriculados atingir o limite, o sistema bloqueia novas entradas automaticamente.

### **RN10 - Blindagem de Identidade Única**
Através de **Custom Exceptions**, o sistema impede o cadastro de CPFs ou E-mails duplicados, garantindo que cada login seja único e seguro.

---
[[Acesse a Arquitetura UML|Arquitetura-e-UML]] | [[Voltar para a Home|Home]]