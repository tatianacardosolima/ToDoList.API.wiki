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

**RQF003: Cada tarefa deve estar associada a uma lista.**

O sistema deve disponibilizar endpoints para gerenciamento da lista.
Essa lista servirá para agrupar as tarefas. Por exemplo: Compras, Trabalho, Estudo.

**RQF004: Cada tarefa deve conter um checklist**

O checklist é uma subdivisão da tarefa. Por exemplo

-> Lista: Estudo

---> Tarefa "Entregar o TechChanllenge da Pós-Gradução Fiap"

----> Checklist "Entregar fase 1"

----> Checklist "Entregar fase 2"

----> Checklist "Entregar fase 3"

**RQF005: O sistema deve ser acessado através de autenticação por e-mail e senha.**

O sistema deve armazenar os dados de cada usuário: email, senha e nome completo.

**RQF006: O sistema deve ser permitir marcar uma pessoa como responsável dessa tarefa.**

Você pode escolher pessoas conhecidas para realizar uma determinada tarefa.


## Definição da Arquitetura

Serão 3 microserviços:

1. API de Autenticação
2. API(gRPC) de Usuários
3. API(Rest) de Lista de Tarefas 

E uma API Gateway para gerenciar as 2 APIs: Usuários e Lista de Tarefas
--> ToDoList.Aggregator

![TodoList drawio](https://github.com/user-attachments/assets/abf9b0e8-83ef-4edd-a26f-ea141850d74b)


_A escolha do framework gRPC serve apenas como demonstração de código. Para este caso, também seria uma solução válida uma API Rest._


***
### GRPC USER API
Para este projeto defini que arquitetura será baseada no framework gRPC, o motivo é apenas para demonstração de como poderíamos utilizar esse framework no nosso dia-a-dia como desenvolvedores.



***
### TODO LIST API
Para esse projeto foi definido uma arquitetura simples baseada em camadas seguindo o padrão da arquitetura limpa com testes e fácil de manter.

_A solution ficará divida em 7 projetos_

1. API: Projeto responsável pelos endpoints.
2. Domain: Projeto responsável pelas regras de negócio.
3. Shared: Projeto responsável por guardar as classes abstratas, interfaces e funções úteis para o projeto.
4. Infrastructure.Read: responsável por prover as consultas na base de dados.
5. Infrastructure.Write: responsável por guarantir a persistência dos dados.
6. Testes Unitários: Projeto responsável por testes sem acesso ao banco ou dado externo.
7. Testes de Integração: Projeto responsável por testes na api com acesso ao banco de dados ou dados externo.

![image](https://github.com/tatianacardosolima/ToDoList.API/assets/166625560/9a45d10a-33d3-4afd-8b4f-53ac5d2dc08c)

Os principais patterns usados são:

1. Entity: Utilizado para representar objetos de negócio ou dados persistentes com suas propriedades e métodos associados, mapeados para entidades de banco de dados.
2. Factory: Implementado para criar entitades.
3. Repository: Usado para abstrair o acesso aos dados, é uma interface comum para operações de consulta, inserção, atualização e exclusão de entidades. 
4. Provider: Empregado para encapsular as queries de consulta aos dados
5. Service: Contém a lógica de negócio.

## Diagrama das classes Services
![image](https://github.com/user-attachments/assets/2d8c4f1d-d194-4b55-876d-5cb3d94b8642)


## Principais bibliotecas utilizados no projeto

1. Carter: Utilizada para organizar os endpoints na API.
2. FuentValidation: Executa as validações dos campos da entidade.
3. EntityFramework: Executa a conexão com o banco para fins de persistência.
4. Dapper: Executa a conexão com o banco para consulta.
5. Bogus: Dados "fake" para teste.
6. FluentAssertions:  Oferece um código de teste "fluído" e mais fácil de ler as asserções.
7. Moq: Permite testar classes sem executar aquelas que fazem acesso ao dado como a repository.
8. xUnit: Biblioteca de testes.


## Observações

1. O uso da bilbioteca Dapper e EntityFramework juntas foi apenas para demonstração do código, foi inspirada no estilo arquitetural CQRS, mas a base de dados é a mesma.
2. O uso da biblioteca Carter foi para mostrar uma outra forma de criar endpoints, como contraponto da classe Controller.





