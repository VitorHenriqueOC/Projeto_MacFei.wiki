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
1. O usuário possa agendar os seus pedidos com antecedência
2. O usuário pode cancelar o pedido.
3. A lanchonete pode remover itens do cardápio, adicionar e atualizar.
4. O usuário pode visualizar o cardápio no período das 7h até às 22h de segunda a sábado.