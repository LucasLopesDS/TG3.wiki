# Introdução:

Este documento reúne todos os requisitos funcionais, não funcionais e as regras de negócio para o sistema de gestão de tarefas e projetos. Ele complementa os casos de uso documentados anteriormente e fornece detalhes adicionais sobre os critérios de qualidade e operação do sistema.

# Segurança:

- Todo usuário deve ser autenticado com credenciais exclusivas (nome de usuário e senha) antes de acessar o sistema.
- A troca de senha será exigida a cada 30 dias para todos os usuários, garantindo a segurança da conta.
- Usuários com permissões de Gerente de Projeto e Administrador devem utilizar autenticação de dois fatores (2FA) para acessar suas funções no sistema.
- O sistema deve registrar logs de atividades de todos os usuários, armazenando informações como data, hora e ações realizadas para fins de auditoria e segurança.

# Usabilidade:

### Fatores Humanos:

- O sistema deve ser acessível e visualmente claro, com um layout responsivo que facilite a navegação e a visualização em dispositivos com diferentes tamanhos de tela.
- Cores inadequadas para usuários com daltonismo serão evitadas nas interfaces críticas, como as de atribuição de tarefas e status de projetos.
- O sistema deve fornecer notificações sonoras além das visuais para alertar o Gerente de Projeto ou Funcionários sobre tarefas importantes ou alterações no status.

### Facilidade de Uso:

- O sistema deve garantir que as operações de criação e atribuição de tarefas sejam executadas em, no máximo, 3 cliques a partir da tela inicial.
- O painel de tarefas e projetos deve ser acessível a partir da página inicial do sistema, permitindo uma visão geral imediata para o Gerente de Projeto.

# Confiabilidade:

### Facilidade de Recuperação:

- Em caso de falha de conexão com serviços externos (integração com e-mail ou chat corporativo), o sistema deve permitir que o usuário continue trabalhando offline e enviar as notificações assim que a conexão for restabelecida.
- Caso ocorra uma falha na geração de relatórios, o sistema deve notificar o Administrador e armazenar a tentativa falha para processamento posterior.

# Desempenho:

- 90% das operações de consulta de tarefas e projetos devem ser realizadas em menos de 2 segundos.
- O tempo de resposta para a geração de relatórios detalhados não deve exceder 5 segundos, mesmo para grandes projetos com múltiplas tarefas.
- A integração com serviços de comunicação externa (como e-mail) deve ser concluída em até 30 segundos na maioria dos casos.

# Regras de Negócio:

- Apenas Gerentes de Projeto podem criar novos projetos e atribuir tarefas a funcionários.
- Somente o Administrador pode conceder ou modificar permissões de usuários dentro do sistema.
- Um projeto só pode ser encerrado se todas as suas tarefas associadas estiverem marcadas como concluídas.
- Relatórios de progresso podem ser gerados semanalmente ou sob demanda pelo Gerente de Projeto, e somente por ele ou pelo Administrador do Sistema.