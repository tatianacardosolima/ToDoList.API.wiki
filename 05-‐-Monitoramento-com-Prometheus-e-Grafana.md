# 1. Configurado no docker-composer o Prometheus e o Grafana
![image](https://github.com/user-attachments/assets/63bb93f7-fbd2-483d-bc67-93d934a5c6b9)

![image](https://github.com/user-attachments/assets/cd89c6f1-4b4a-4109-a8b7-5edcf29a2103)

# 2. Configurado o Prometheus para monitorar a aplicação TodoList.API
![image](https://github.com/user-attachments/assets/7c3802a6-fc94-4dc8-819c-589068d821c4)

# 3. Acessar as métricas da aplicação
http://localhost:5005/metrics

# 4. Acessar o Prometheus
http://localhost:9090/

# 5. Acessar o Grafana
http://localhost:3000/

# 6. Observações sobre Monitoramento

Como exemplo criei um Middleware para adicionar novas métricas, porém como é um sistema simples não faz muito sentindo ter métricas, além daquelas que o Prometheus já disponibiliza como padrão. Portanto, esse Middleware serve apenas como demonstração de código.



