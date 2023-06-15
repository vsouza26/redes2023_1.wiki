# Master

O servidor mestre é composto de um arquivo chamado `master.py`.

Como usar:

`python3 master.py --ip <IP da interface desejada> --porta <porta do socket>`


## SeverSocket
Situado em "./server_socket_module" na pasta master.

### close_connection(socket)
Fecha conexão com um socket. 

### send_header_to_minion(header, socket)
header é um array de strings precedido por um comando do servidor. É utilizado para enviar todas as informações necessárias para a execução de um comando no minion. (Alguns comandos não precisam mais que o header, como o de remover).
Exemplo:
```python
        minion_msg = [self._addcmd]
        minion_msg.append(nome_arq)
        minion_msg.append(tam_arq)
```