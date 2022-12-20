# Endpoints da API

|  verbo | rota                        | descrição                                                                                               | status | requisição/resposta |
|:------:|-----------------------------|---------------------------------------------------------------------------------------------------------|:------:|---------------------|
|   GET  | /talker                     | Retorna um array com os palestrantes cadastrados                                                        |   200  |                     |
|   GET  | /talker                     | Retorna um array vazio caso nenhum palestrante esteja cadastrado                                        |   200  |                     |
|   GET  | /talker/:id                 | Retorna um objeto com os dados do palestrante com o mesmo id informado na rota                          |   200  |                     |
|   GET  | /talker/:id                 | Retorna uma mensagem de erro caso nenhum palestrante seja encontrado                                    |   404  |                     |
|  POST  | /login                      | Retorna um token dado o corpo com os dados corretos                                                     |   200  |                     |
|  POST  | /login                      | Retorna uma mensagem de erro caso algum dado do corpo esteja incorreto                                  |   400  |                     |
|  POST  | /talker                     | Retorna o objeto enviado no corpo com mais o id criado para confirmar o cadastro de um novo palestrante |   201  |                     |
|  POST  | /talker                     | Retorna uma mensagem de erro caso não haja um token nos cabeçalhos da requisição ou ele esteja inválido |   401  |                     |
|  POST  | /talker                     | Retorna uma mensagem de erro caso algum dado do corpo esteja incorreto                                  |   400  |                     |
| PUT    | /talker                     | Retorna o objeto enviado no corpo com mais o id do palestrante para confirmar a atualização             | 200    |                     |
|   PUT  | /talker                     | Retorna uma mensagem de erro caso não haja um token nos cabeçalhos da requisição ou ele esteja inválido |   401  |                     |
|   PUT  | /talker                     | Retorna uma mensagem de erro caso algum dado do corpo esteja incorreto                                  |   400  |                     |
| DELETE | /talker/:id                 | Não retorna dados ao excluir um palestrante                                                             | 204    |                     |
| DELETE | /talker/:id                 | Retorna uma mensagem de erro caso não haja um token nos cabeçalhos da requisição ou ele esteja inválido | 401    |                     |
| GET    | /talker/search?q=searchTerm | Retorna um array com os palestrantes que contenham em seu nome o termo buscado                          | 200    |                     |
| GET    | /talker/search?q=searchTerm | Retorna uma mensagem de erro caso não haja um token nos cabeçalhos da requisição ou ele esteja inválido | 401    |                     |