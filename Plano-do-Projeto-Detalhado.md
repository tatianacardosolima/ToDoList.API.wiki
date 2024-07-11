## Definição detalhada dos requisitos

**RQF001: As tarefas devem conter: Título, Descrição, URL, Data e Hora do Tarefa**

Uma tarefa deve ter as seguintes propriedades
1. Título, com 120 caracteres e valor obrigatório
2. Descrição, com 500 caracteres, e valor opcional,
3. URL, varchar 2083, e opcional
4. Data e Hora do início da tarefa


**RQF002: O workflow das tarefas serão: Para fazer(To Do), Fazendo (Doing) e Feito (Done)**

O sistema deve disponibilizar um endpoint para alterar o status da tarefa.
O usuário poderá avançar no status ou voltar conforme for necessário.

**RQF003: Cada tarefa deve estar associada a uma lista.

O sistema deve disponibilizar endpoints para gerenciamento da lista.
Essa lista servirá para agrupar as tarefas. Por exemplo: Compras, Trabalho, Estudo.

RQF004: Cada tarefa deve conter um checklist

O checklist é uma subdivisão da tarefa. Por exemplo

-> Lista: Estudo

---> Tarefa "Entregar o TechChanllenge da Pós-Gradução Fiap"

----> Checklist "Entregar fase 1"

----> Checklist "Entregar fase 2"

----> Checklist "Entregar fase 3"

