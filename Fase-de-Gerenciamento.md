# Realizar Pedido (Serviço tarefa)
## Métricas de funcionamento do serviço
1. O tempo de resposta deve ser de 2 segundos.
2. O sistema pode cair 2 vezes no período 8h.
3. O usuário pode tentar fazer o mesmo pedido 3 vezes seguidas.

## Alertas para a equipe do DEVOPS
1. Deverá haver um alerta caso o tempo de resposta passe de 4 segundos.
2. Caso o sistema caia mais de 4 vezes no período de 8h, gere um alerta.
3. Caso o usuário tente realizar o mesmo pedido mais de 3 vezes em seguidas sem sucesso, gere um alerta.
# Incidências e ações corretivas

## Incidências
1. O tempo de resposta do sistema passou de 7 segundos.
2. O sistema ficar fora do ar por mais de 8h.
3. O usuário tente fazer o mesmo pedido 5 vezes em seguida.

## Ações corretivas
1. Caso o tempo de resposta passe dos 7 segundos, gera o erro.
2. Se houver uma queda do sistema que passe de 8h, gera um alerta para o usuário que o sistema está em manutenção.
3. Se o usuário tentar fazer o mesmo pedido 5 vezes seguidas, gere um time out para o usuário.


# Métricas para identificar o sucesso do projeto:
1. Redução do tempo de espera nas filas.
2. Transparência na precificação dos produtos.
3. Agendamento antecipado de pedidos.
4. Visualização do cardápio online. 