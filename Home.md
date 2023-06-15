# Página inicial
Bem vindos ao trabalho de Redes 2023.1.
Esse trabalho tem como objetivo fixar o objeto de estudo do curso (que é redes).
Esse trabalho consiste de fazer 3 agentes diferentes: o cliente, o mestre e o minion.
Um cliente pode fazer o upload de um arquivo para o mestre, que guarda um número qualquer de réplicas do arquivo enviado em seus minions.


A conexão entre cliente e mestre é implementado com o paradigma de conexão orientada a comando, isso significa dizer que cada conexão do cliente carrega apenas um comando específico. Todavia, a conexão do minion com o mestre não segue esse paradigma, já que um minion sempre fica conectado ao mestre esperando um comando.