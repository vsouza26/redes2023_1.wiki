# Master

O servidor mestre é composto de um arquivo chamado `master.py`.

Como usar:

`python3 master.py --ip <IP da interface desejada> --porta <porta do socket>`


## SeverSocket
Situado em "./server_socket_module" na pasta master.

### Definições
#### minion_list
Uma lista contendo tuplas de (hostname, socket) disponíveis para o mestre


#### reg_list
Uma lista contendo registros de todos os arquivos que o mestre precisa gerenciar. O registro de um arquivo é definido como: 
`<nome do arquivo>,<host1>,<host2>,...\n`
O arquivo de registro obrigatoriamente se chama ".registerlist".

#### round_robing
Um inteiro usado para escalonar os minions. **Importante na operação de add**
### close_connection(socket)
Fecha conexão com um socket. 

#### Header
Header é um array de strings precedido por um comando do servidor. É utilizado para enviar todas as informações necessárias para a execução de um comando no minion. (Alguns comandos não precisam mais que o header, como o de remover).

### send_header_to_minion(header, socket)

Exemplo:
```
minion_msg = [self._addcmd]
minion_msg.append(nome_arq)
minion_msg.append(tam_arq)
```

### add_cmd(socket)
Socket iniciou uma conexão para executar o comando "add".

### add_minion(socket,addr)
Adiciona minion a lista de minions utilizáveis pelo mestre.

### start_server()
Inicia o servidor