# _**Caso de Solicitar Pedido - Visão Cliente**_
Identificador:	UC001
Nome:	Solicita Pedido
Atores:	Cliente(principal), Atendente
Sumário:	Permitir que o cliente realize com sucesso um pedido no Pizza Delivery
Complexidade	Alta
Regras de Negócio:	RN1, RN2
Pré-condições:	Existe um cadastro do cliente no sistema.
Pós-condição:	É gerado um valor a ser pago e o status do pedido é alterado.
Pontos de Inclusão:	Não há
Pontos de Extensão:	Não há


## Fluxo Principal

| Ações do Ator  |  Ações do Sistema |
| ------------------- | ------------------- |
| 1. Cliente insere seu usuário e senha |  2.	Sistema busca no banco de dados por um usuário equivalente 3.	Sistema autêntica com sucesso e exibe tela de boas-vindas. |
| 4.	Cliente navega pelo sistema até encontrar o menu de produtos e faz seu pedido |  5.	Sistema valida e armazena o pedido 6.	Sistema exibe formas de pagamento e endereço de entrega |
|  7.	Candidato seleciona forma de pagamento e insere endereço |  8.	Sistema valida forma de pagamento e endereço 9.	Sistema altera status do pedido para aprovado |

## Fluxos Alternativos

Fluxo Alternativo - Passo 2 - Usuário não encontrado no banco de dados
| Ações do Ator  |  Ações do Sistema |
| ------------------- | ------------------- |
|  |  2.	Sistema informa que não foi encontrado o usuário no sistema 3.	Sistema pede para que o usuário tente novamente ou crie um login |

Fluxo Alternativo - Passo 5 - Cliente não escolheu produto
| Ações do Ator  |  Ações do Sistema |
| ------------------- | ------------------- |
|   |  5. Sistema informa que nenhum produto foi selecionado e que a compra não pode prosseguir 6. Sistema continua no passo 5 |

Fluxo Alternativo - Passo 8 - Dados Inválidos
| Ações do Ator  |  Ações do Sistema |
| ------------------- | ------------------- |
|  |  8. Sistema informa que o endereço inserido é inválido 9. Sistema solicita que o cliente insira os dados novamente |

Fluxo Alternativo - Passo 8 - Dados Inválidos
| Ações do Ator  |  Ações do Sistema |
| ------------------- | ------------------- |
|   |  8. Sistema informa que os dados de pagamento são inválidos 9. Sistema solicita que o cliente insira os dados novamente |

Fluxo Alternativo - Passo 9 - Status do pedido não foi alterado
| Ações do Ator  |  Ações do Sistema |
| ------------------- | ------------------- |
|   |  9. Sistema informa que não foi possível aprovar o pedido 10. Sistema avisa que a compra não foi aprovada pelo banco e solicita que o cliente tente novamente ou entre em contato com o banco |




