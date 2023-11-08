# UC-01 Realizar Cadastro
| Identificação | UC-01 Realizar Cadastro |
|---------------|-------------|
| Função | Realizar o cadastro no Sistema |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | Armazenar os dados pessoais e autenticar o usuário, concedendo acesso ao aplicativo |
| Fluxo Principal |  <p> 1.	O Cliente solicita o cadastro no aplicativo <p> 2.	O Sistema requisita os dados do cliente (Nome, e-mail, senha)  <p> 3.	O Cliente insere as informações requisitadas <p> 4.	O Sistema valida e armazena os dados do cliente <p> 5. O Sistema envia a confirmação do cadastro no aplicativo ao cliente |
| Fluxo Alternativo | <p> 3a1. O Cliente informa os dados a partir da conta Google  <p> 3a1.1 Retorna ao passo 4 do Fluxo Principal|
| Fluxo de Exceção | <p> 3e1. O Cliente não finaliza o preenchimento das caixas de texto de acordo com o requisitado <p> 3e1.1 O Sistema informa que os dados não foram completamente preenchidos <p> 3.1.2 Retorna ao passo 2 do Fluxo Principal <p> <br> 4e1. O Cliente preenche dados incorretos (e-mail inexistente e/ou senha muito fraca) 4e1.1 O Sistema informa que os dados do cliente não condizem com o requerido <p> 4e1.2 O Cliente corrige os dados <p> 4e1.3 Retorna ao passo 4 do Fluxo Principal|

# UC-02 Logar
| Identificação | UC-02 Logar |
|---------------|-------------|
| Função | Conceder acesso da conta do cliente no aplicativo |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | O Cliente tem acesso aos dados pessoais |
| Fluxo Principal |  <p> 1.	O Cliente acessa a página de login do aplicativo <p> 2.	O Sistema informa as opções de acesso <p> 3.	O Cliente informa o nome do usuário e a senha <p> 4.	O Sistema verifica as credenciais apresentadas e concede o acesso ao cliente |
| Fluxo Alternativo | <p> 3a1. O Cliente acessa a área de cadastro <p> 3a1.1. Extensão para o caso de uso UC-01 Realizar Cadastro <p> 3a1.2. Retornar ao passo 3 do fluxo principal <p> <br> <p> 3a2. O Cliente acessa a conta com a própria conta Google <p> 3a2.1. Retornar ao passo 4 do fluxo principal |
| Fluxo de Exceção | <p> 4e1. O Sistema informa que as credenciais estão erradas <p> <br> <p> 4e1.1. O Cliente corrige os dados das credenciais <p> 4e1.1.1 Retornar ao passo 4 do fluxo principal <p> <br> <p> 4e1.2. O Cliente continua informando as credenciais erradas <p> 4e1.2.1. O Sistema apresenta uma etapa de verificação humana ao cliente |

# UC-03 Comprar Peça
| Identificação | UC-03 Comprar Peça |
|---------------|-------------|
| Função | Comprar uma peça de carro impressa em 3D |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | A peça começa a ser desenvolvida/produzida pela AutoFusion 3D |
| Fluxo Principal |  <p> 1.	O Cliente solicita o catálogo de peças produzidas <p> 2.	O Sistema apresenta o catálogo com as peças oferecidas pela AutoFusion 3D <p> 3.	O Cliente seleciona um produto <p> 4.	O Sistema apresenta as características do produto: Dimensões, fotos, material e preço <p> 5. O Cliente adiciona um produto ao carrinho, informando a quantidade de peças desejadas <p> 6. O Sistema junta todos os produtos adicionados pelo cliente dentro do carrinho, calculando o preço total junto com o frete <p> 7. O Cliente seleciona os produtos que quer comprar no momento, seleciona o cartão e realiza a compra <p> 8. O Sistema envia o pedido para a produção |
| Fluxo Alternativo | <p> 1a1. O Cliente solicita uma peça customizada <p> 1a1.1. Extensão para o caso de uso UC-04 Solicitar Customização <p> 1a1.2. Retorna ao o passo 6 do Fluxo Principal |
| Fluxo de Exceção | <p> 7e1. O cartão do cliente falha na compra <p> 7e1.1. O Sistema informa ao cliente para revisar os dados do cartão <p> 7e1.2. O Cliente realiza as mudanças necessárias no cartão <p> 7e1.3. Retorna ao passo 7 do Fluxo Principal |

# UC-04 Solicitar Customização
| Identificação | UC-04 Solicitar Customização |
|---------------|-------------|
| Função | Informar as características do produto a qual quer ser produzido |
| Atores | Cliente <p> Engenheiro/Designer |
| Pré-condição | O cliente deve estar logado |
| Pós-condição | O carrinho de compras é atualizado |
| Fluxo Principal | <p> 1.	O Cliente acessa a área de Peças Customizadas <p> 2.	O Sistema apresenta todos os campos a serem completados pelo cliente (Questionário) <p> 3.	O Cliente informa todas as características do produto customizado <p> 4.	O Sistema informa o envio das especificações ao cliente e direciona as informações para o Engenheiro/Designer <p> 5.	O Engenheiro/Designer valida as informações e faz um orçamento do projeto <p> 6.	O Sistema envia o orçamento do projeto ao cliente e adiciona o orçamento dentro do carrinho da conta do cliente |
| Fluxo Alternativo | <p> 3a1. O Cliente informa apenas algumas características do produto e tenta enviar o formulário <p> 3a1.1. O Sistema impede o envio das especificações, informando ao cliente que faltam campos a serem completados <p> 3a1.2. Retorna ao passo 3 do fluxo principal |
| Fluxo de Exceção | <p> 3e1. O Cliente informa apenas algumas características do produto <p> <br> <p> 3e1.1. O Cliente envia o formulário incompleto <p> 3e1.1.1. O Sistema impede o envio das especificações, informando ao cliente que faltam campos a serem completados <p> <br> <p> 3e1.2. O Cliente sai da página do questionário <p> 3e1.2.1. O Sistema descarta todas as informações preenchidas |

# UC-05 Avaliar Protótipo
| Identificação | UC-05 Avaliar Protótipo |
|---------------|-------------|
| Função | Avaliação do protótipo para modelagem personalizada do produto |
| Atores | Cliente e Engenheiro/Designer |
| Pré-condição | Pedido com status de produto recebido pelo cliente |
| Pós-condição | Notificação ao setor de produção de Protótipo aprovado |
| Fluxo Principal |  <p> 1.	O Sistema envia o protótipo de peças customizadas ao cliente <p> 2.	Cliente recebe design do protótipo feito pelo Engenheiro/Designer <p> 3.	Cliente avalia o protótipo <p> 4.	Cliente solicita as alterações ao Engenheiro/Designer para que o mesmo atenda suas demandas <p> 5.   O sistema envia solicitação de alterações ao Engenheiro/Designer <p> 6.  Engenheiro/Designer recebem a avaliação <p> 7. Engenheiro/Designer realizam as alterações finais da peça customizada  <p> 8. O sistema envia protótipo com alerações, ao cliente <p> 9. O cliente avalia o protótipo com as alterações <p> 10. Cliente finaliza a customização <p> 11. Vai para o UC-03 Comprar a Peça onde será realizado a compra do produto customizado  |
| Fluxo Alternativo | <p> 6a1. O Cliente avalia o protótipo com as alterações <p> 6a1.1. O Cliente solicita novas alterações ao protótipo <p> 6a1.2. Engenheiro/Designer realizam novamente as alterações solicitadas <p> 6a1.3. O Cliente avalia novamente o protótipo. <p> 6a1.4. Cliente finaliza a customização. |
| Fluxo de Exceção | <p> 4e1. O Cliente não preenche corretamente o formulário de alterações <p> 4e1.1. O Sistema mantem as solicitações escritas do produto como pendente na tela de avaliação

# UC-06 Avaliar Produto
| Identificação | UC-06 Avaliar Produto |
|---------------|-------------|
| Função | Avaliação do produto entregue |
| Atores | Cliente <p> Engenheiro/Designer  |
| Pré-condição | Produto enviado ao cliente |
| Pós-condição | Pedido com status de concluído |
| Fluxo Principal |  <p> 1.	O Sistema notifica o cliente que o produto foi entregue no endereço de destino <p> 2.	O Cliente confirma o recebimento do produto <p> 3.	 O Sistema pede para o cliente avaliar o produto entregue <p> 4.	O Cliente informa a qualidade da peça produzida, comentando e indicando a qualidade de ruim (1 estrela) a perfeito (5 estrelas) <p> 5.   O Sistema recebe a avaliação do cliente e repassa os comentários ao Engenheiro/Designer <p> 6.  O Engenheiro/Designer recebe a avaliação para futuros aprimoramentos do produto |
| Fluxo Alternativo | <p> 3a1. O Cliente informa que a peça está com defeito <p> 3a1.1. O Sistema repassa a informação para o Engenheiro/Designer <p> 3a1.2. O Engenheiro/Designer recebe a informação e começa a produção de um novo produto para a entrega <p> 6a1.3. Retorna ao passo 1 do fluxo principal |
| Fluxo de Exceção | <p> 1e1. Cliente não recebe a peça final que foi enviada dentro do prazo de entrega. <p> 1e1.1. O Cliente faz a avaliação do não recebimento da peça final para o Engenheiro/Designer <p> 1e1.2. Engenheiro/Designer recebem a avaliação. <p> 1e1.3. Auto Fusion 3D entra e contato com Sistema de Entrega <p> 1e1.4 Sistema de Entrega paga multa de atraso.

# UC-07 Acompanhar Entrega
| Identificação | UC-07 Acompanhar Entrega |
|---------------|-------------|
| Função | Possibilitar ao cliente de acompanhar o status do envio do produto até a entrega |
| Atores | Cliente <p> Sistema de Entrega |
| Pré-condição | O Cliente necessitar ter comprado um produto / Existe um pedido |
| Pós-condição | Atualização do status de pedido do cliente |
| Fluxo Principal | <p> 1.	O Sistema informa o envio da peça ao cliente, com os dados do envio e a previsão de entrega <p> 2.	O Cliente verifica o status do envio <p> 3.	O Sistema de entrega envia o status do envio ao Sistema <p> 4.	O Sistema apresenta ao cliente o status atual a entrega <p> 5.	O Sistema de entrega informa a entrega do produto <p> 6.	O Sistema informa ao cliente que o produto foi entregue <p> 7.	O Cliente confirma a recepção do produto |
| Fluxo Alternativo | <p> 5a1. O Sistema de entrega informa que o cliente não estava na residência na hora da entrega <p> 5a1.1. O Sistema informa ao cliente que será realizada uma nova tentativa de entrega à residência do cliente <p> 5a1.2. Retornar ao passo 4 do Fluxo Principal |
| Fluxo de Exceção | <p> 3e1. O Sistema de entrega informa que o endereço de entrega não existe <p> 3e1.1. O Sistema informa ao usuário para trocar o endereço de entrega, mantendo o status de envio como pendente <p> <br> <p> 5e1. O Sistema de entrega informa que o cliente não estava na residência na hora da entrega após a terceira tentativa <p> 5e1.1. O Sistema informa ao cliente que o produto ficará armazenado até que o cliente confirme que estará na residência para receber o produto |








