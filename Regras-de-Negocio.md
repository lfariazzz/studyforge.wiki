## 📊 Resumo das Regras

| ID | Título | Foco Técnico |
| :--- | :--- | :--- |
| **RN01** | Controle de Acesso | Hierarquia e Contexto |
| **RN02** | Fluxo de Licitação | Estados e Autorização |
| **RN03** | Alerta de Evasão | Automação e Frequência |
| **RN04** | Validação Pedagógica | Lógica de Persistência |
| **RN05** | Auditoria Crítica | Rastreabilidade (Mixin) |
| **RN06** | Notificação de Urgência | Padrão Observer |
| **RN07** | Integridade Territorial | Validação (Setters) |
| **RN08** | Choque de Horários | Concorrência de Tempo |
| **RN09** | Gestão de Lotação | Capacidade Física |
| **RN10** | Blindagem de Identidade | Tratamento de Exceções |

---

## 📝 Detalhamento das Regras

### **RN01 - Controle de Acesso e Integridade de Contexto**
O sistema deve garantir que cada usuário tenha acesso estrito e exclusivo aos dados vinculados à sua esfera de atuação, impedindo a visualização ou edição de informações de outras unidades administrativas:
* **Secretário:** Visualização e gestão limitadas às escolas e verbas pertencentes ao seu Município de cadastro.
* **Gestor:** Gestão administrativa e financeira restrita à sua Escola associada.
* **Professor:** Acesso às funcionalidades de diário de classe e postagem de materiais restrito às Turmas sob sua regência dentro da sua Escola vinculada.
* **Aluno:** Acesso de visualização de conteúdo acadêmico limitado à sua Turma de matrícula atual.

### **RN02 - Fluxo de Licitação para Infraestrutura**
Caso o custo estimado de uma DemandaInfraestrutura ultrapasse o limite estabelecido pelo sistema, o objeto deve alterar seu estado interno para "Aguardando Licitação" e exige a autorização explícita do Secretário Municipal.

### **RN03 - Gatilho de Alerta de Evasão (Frequência)**
Se a frequência média mensal de uma Turma for inferior a 75%, o sistema gera automaticamente uma DemandaPedagogica de prioridade "Alta" para o Gestor, focada em busca ativa e retenção de alunos.

### **RN04 - Validação de Demanda Pedagógica**
A criação de uma "Aula de Reforço" está condicionada a uma validação lógica: o índice de lacuna de conteúdo da turma deve ser superior a 30%. O sistema deve realizar esse cálculo através de um método específico antes de permitir a persistência do objeto de agendamento.

### **RN05 - Auditoria de Operações Críticas**
Toda alteração em dados sensíveis, como a destinação de verbas educacionais, deve ser registrada por meio de um mecanismo de auditoria. Para isso, as classes envolvidas utilizarão um Mixin (herança múltipla) para capturar automaticamente o identificador do usuário e o timestamp da operação.



### **RN06 - Notificação Automática de Eventos Críticos**
Sempre que uma "Demanda" for classificado com o nível de urgência "Crítico" (ex: falta de merenda), o sistema deve acionar o padrão Observer para disparar notificações simultâneas e automáticas para os painéis do Gestor e do Secretário, garantindo a pronta resposta do município.

### **RN07 - Padronização e Integridade Territorial**
Todo município cadastrado deve obrigatoriamente possuir uma Unidade Federativa (UF) válida, composta por exatamente dois caracteres alfabéticos em caixa alta. O sistema deve validar essa entrada no momento da atribuição (Setter), impedindo a persistência de dados inconsistentes.

### **RN08 - Bloqueio de Choque de Horários**
É impossível alocar um Professor em duas turmas cujos horários se sobreponham. O sistema valida o quadro_horario antes de confirmar o vínculo.

### **RN09 - Gestão de Lotação por Espaço Físico**
A matrícula de novos Alunos é bloqueada assim que a Turma atinge a capacidade máxima configurada para aquela sala na classe Escola.

### **RN10 - Blindagem de Identidade Única**
O sistema impede, via tratamento de exceções, que dois usuários compartilhem o mesmo CPF ou E-mail, garantindo a integridade do login.

---
[[Acesse a Arquitetura UML|Arquitetura-e-UML]] | [[Voltar para a Home|Home]]