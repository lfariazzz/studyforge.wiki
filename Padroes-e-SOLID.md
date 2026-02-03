# 🧩 Padrões de Projeto e Princípios SOLID

Nesta seção, detalhamos os fundamentos técnicos que garantem a escalabilidade e a robustez do **StudyForge**.

---

## 🏗️ Padrões de projeto planejados:

**Factory:** Centraliza a lógica de criação das diferentes demandas. Permite a identificação de qual subclasse cada instância criada pertencerá e automatiza a validação das regras de negócio no momento da criação do objeto.



**Observer:** Permite a notificação da criticidade de uma demanda aos usuários observadores (interessados), no caso, gestor e secretário, notificando automaticamente sem haver ligação direta entre eles.



**Singleton:** Garante que todo o software opere sob as mesmas regras definidas pelas configurações globais do sistema (tetos, limites, frequências).



---

## 📐 Princípios SOLID que serão aplicados:

**Single Responsability Principle (Responsabilidade Única):** Cada classe terá apenas uma função. Por exemplo, a classe `RepositorioGeral` é a única responsável pelo acesso ao disco (salvar/carregar), enquanto o `Configurador` gerencia apenas os parâmetros globais do sistema. Isso evita a existência de "God Classes" (classes que fazem tudo) e facilita a manutenção.

**Open/Closed Principle (Aberto/Fechado):** O sistema será aberto para extensão, mas fechado para modificações. Se precisarmos criar um novo tipo de demanda (ex: “DemandaAlimentação”), não precisaremos alterar o código da subclasse base `Demanda`, apenas criar uma nova subclasse.

**Liskov Substitution Principle (Substituição de Liskov):** Garantiremos que qualquer subclasse (ex: `DemandaInfraestrutura`) possa substituir a classe mãe (`Demanda`) sem quebrar o sistema. Isso permite que o `Notificador` processe uma lista mista de solicitações e chame o método `emitir_notificacao_critica()` sem se preocupar com o tipo específico do objeto.

**ISP - Interface Segregation Principle (Princípio da Segregação de Interface):** Em vez de uma classe gigante com todos os métodos, usaremos **Mixins**. Assim evitando que um Professor tenha métodos que só fariam sentido para um Secretario, por exemplo.

**DIP - Dependency Inversion Principle (Princípio da Inversão de Dependência):** O nosso `Notificador` não sabe se vai enviar um e-mail ou um SMS. Ele apenas sabe que precisa enviar uma "Mensagem". Assim, mudar a forma de aviso não exige reescrever o sistema todo.

---
[[Arquitetura e UML|Arquitetura-e-UML]] | [[Voltar para a Home|Home]]