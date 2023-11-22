# UC-01 Realizar Cadastro
| Identificação | UC-01 Realizar Cadastro |
|---------------|-------------|
| Função | Realizar o cadastro no Sistema |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | Armazenar os dados pessoais do usuário, concedendo a conta criada o acesso ao aplicativo |
| Fluxo Principal |  <p> 1.	O Cliente solicita o cadastro no aplicativo <p> 2.	O Sistema requisita os dados do cliente (Nome, e-mail, CPF e senha)  <p> 3.	O Cliente insere as informações requisitadas <p> 4.	O Sistema valida e armazena os dados do cliente <p> 5. O Sistema envia uma solicitação de verificação no e-mail do cliente <p> 6. O Cliente verifica a solicitação no e-mail <p> 7. O Sistema recebe a resposta da verificação e autoriza o uso da conta |
| Fluxo Alternativo | <p> 3a1.1. O Cliente informa os dados a partir da conta Google  <p> 3a1.2. Retorna ao passo 4 do Fluxo Principal|
| Fluxo de Exceção | <p> 3e1.1. O Cliente não finaliza o preenchimento das caixas de texto de acordo com o requisitado <p> 3e1.2. O Sistema informa que os dados não foram completamente preenchidos <p> 3.1.3. Retorna ao passo 2 do Fluxo Principal <p> <br> 4e1.1. O Cliente preenche dados incorretos (e-mail inexistente e/ou senha muito fraca) <p> 4e1.2. O Sistema informa que os dados do cliente não condizem com o requerido <p> 4e1.3. O Cliente corrige os dados <p> 4e1.4. Retorna ao passo 4 do Fluxo Principal|

# UC-02 Logar
| Identificação | UC-02 Logar |
|---------------|-------------|
| Função | Conceder acesso da conta do cliente no aplicativo |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | O Cliente tem acesso aos dados pessoais |
| Fluxo Principal |  <p> 1.	O Cliente acessa a página de login do aplicativo <p> 2.	O Sistema informa as opções de acesso <p> 3.	O Cliente informa o nome do usuário (e-mail) e a senha <p> 4.	O Sistema verifica as credenciais apresentadas e concede o acesso ao cliente |
| Fluxo Alternativo | <p> 3a1.1. O Cliente acessa a área de cadastro <p> 3a1.2. Extensão para o caso de uso UC-01 Realizar Cadastro <p> 3a1.3. Retornar ao passo 3 do Fluxo Principal <p> <br> 3a2.1. O Cliente acessa a conta com a própria conta Google <p> 3a2.2. Retornar ao passo 4 do Fluxo Principal |
| Fluxo de Exceção | <p> 4e1. O Sistema informa que as credenciais estão erradas <p> <br> 4e1.1.1. O Cliente corrige os dados das credenciais <p> 4e1.1.2. Retornar ao passo 4 do Fluxo Principal <p> <br> 4e1.2.1. O Cliente continua informando as credenciais erradas <p> 4e1.2.2. O Sistema apresenta uma etapa de verificação humana ao cliente |

# UC-03 Comprar Peça
| Identificação | UC-03 Comprar Peça |
|---------------|-------------|
| Função | Comprar uma peça de carro impressa em 3D |
| Atores | Cliente |
| Pré-condição | O Cliente deve estar logado |
| Pós-condição | A peça começa a ser desenvolvida/produzida pela AutoFusion 3D |
| Fluxo Principal |  <p> 1.	O Cliente solicita o catálogo de peças produzidas <p> 2.	O Sistema apresenta o catálogo com as peças oferecidas pela AutoFusion 3D <p> 3.	O Cliente seleciona um produto <p> 4.	O Sistema apresenta as características do produto: Dimensões, fotos, material e preço <p> 5. O Cliente adiciona um produto ao carrinho, informando a quantidade de peças desejadas <p> 6. O Sistema junta todos os produtos adicionados pelo cliente dentro do carrinho, calculando o preço total junto com o frete <p> 7. O Cliente seleciona os produtos que quer comprar no momento e seleciona a forma de pagamento <p> 8. O Cliente realiza a compra do(s) produto(s) <p> 9. O Sistema notifica a compra para o cliente <p> 10. O Sistema envia o pedido para a produção <p> 11. O Sistema atualiza a página de pedidos do cliente|
| Fluxo Alternativo | <p> 1a1.1. O Cliente solicita uma peça customizada <p> 1a1.2. Extensão para o caso de uso UC-04 Solicitar Customização <p> 1a1.3. Retorna ao o passo 6 do Fluxo Principal |
| Fluxo de Exceção | <p> 7e1.1. O cartão do cliente falha na compra <p> 7e1.2. O Sistema informa ao cliente para revisar os dados do cartão <p> 7e1.3. O Cliente edita as informações do cartão <p> 7e1.4. Retorna ao passo 7 do Fluxo Principal |

# UC-04 Solicitar Customização
| Identificação | UC-04 Solicitar Customização |
|---------------|-------------|
| Função | Informar as características do produto a qual quer ser produzido |
| Atores | Cliente <p> Engenheiro/Designer |
| Pré-condição | O Cliente deve estar logado |
| Pós-condição | Não há |
| Fluxo Principal | <p> 1.	O Cliente acessa a área de Peças Customizadas <p> 2.	O Sistema apresenta todos os campos a serem completados pelo cliente (Questionário) <p> 3.	O Cliente informa todas as características do produto customizado <p> 4.	O Sistema informa o envio das especificações ao cliente e direciona as informações para o Engenheiro/Designer <p> 5. Extensão para o caso de uso UC-05 Avaliar Questionário|
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | <p> 3e1.1. O Cliente informa apenas algumas características do produto <p> <br> 3e1.1.1. O Cliente envia o formulário incompleto <p> 3e1.1.2. O Sistema impede o envio das especificações, informando ao cliente que faltam campos a serem completados <p> <br> 3e1.2.1. O Cliente sai da página do questionário <p> 3e1.2.2. O Sistema descarta todas as informações preenchidas |

# UC-05 Avaliar Questionário
| Identificação | UC-05 Avaliar Questionário |
|---------------|-------------|
| Função | Avaliação das respostas do questionário da solicitação de uma peça customizada |
| Atores | Cliente <p> Engenheiro/Designer |
| Pré-condição | O Cliente deve ter enviado um questionário |
| Pós-condição | Não há |
| Fluxo Principal |  <p> 1. O Engenheiro/Designer recebe as respostas do questionário do Cliente <p> 2.	O Engenheiro/Designer avalia as respostas e faz um orçamento do projeto <p> 3.	O Engenheiro/Designer coloca o orçamento no Sistema <p> 4.	O Sistema envia o orçamento do pedido para o Cliente|
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | <p> 3e1.1.  O Engenheiro/Designer informa no Sistema que o produto desejado não pode ser produzido  <p> 3e1.2. O Sistema informa ao Cliente que o produto não pode ser produzido, cancelando o pedido |

# UC-06 Avaliar Protótipo
| Identificação | UC-06 Avaliar Protótipo |
|---------------|-------------|
| Função | Avaliação do protótipo para modelagem personalizada do produto |
| Atores | Cliente <p> Engenheiro/Designer |
| Pré-condição | O Cliente deve ter recebido um protótipo |
| Pós-condição | Notificação para o Engenheiro/Designer iniciar o processo de produção do pedido personalizado |
| Fluxo Principal |  <p> 1.	O Cliente recebe design do protótipo feito pelo Engenheiro/Designer pelo Sistema <p> 2.	O Sistema mostra as fotos e especificações do protótipo <p> 3. O Cliente avalia o protótipo e aprova o protótipo <p> 4.   O Sistema envia a confirmação da produção para o Engenheiro/Designer e notifica o Cliente sobre a produção do protótipo  |
| Fluxo Alternativo | <p> 2a1.1. O Cliente solicita alterações ao protótipo <p> 2a1.2. Extensão para o caso de uso UC-07 Modificações no Protótipo <p> 3a1.3. Retorna ao passo 1 do Fluxo Principal |
| Fluxo de Exceção | <p> 2e1.1. O Cliente não aprova e nem solicita modificações no protótipo <p> 2e1.2. O Sistema armazena o protótipo e mantem o status do pedido como pendente |

# UC-07 Modificações no Protótipo
| Identificação | UC-07 Modificações no Protótipo |
|---------------|-------------|
| Função | Realização de modificações no protótipo a pedido do Cliente |
| Atores | Cliente <p> Engenheiro/Designer |
| Pré-condição | O Cliente deve ter solicitado modificações no protótipo |
| Pós-condição | Não há |
| Fluxo Principal |  <p> 1. O Engenheiro/Designer recebe o pedido de alterações do Cliente pelo Sistema <p> 2. O Engenheiro/Designer realiza as alterações finais da peça customizada e faz upload no Sistema  <p> 3. O Sistema envia protótipo com as alterações para o Cliente <p> 4. O Sistema atualiza a página do histórico de modificações  |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | <p> 2e1.1.  O Engenheiro/Designer verifica que as alterações não são possíveis, rejeitando as alterações <p> 2e1.2. O Sistema envia uma notificação para o Cliente informando que as modificações não são possíveis |

# UC-08 Acompanhar Entrega
| Identificação | UC-08 Acompanhar Entrega |
|---------------|-------------|
| Função | Possibilitar ao cliente de acompanhar o status do envio do produto até a entrega |
| Atores | Cliente |
| Pré-condição | O Cliente necessitar ter comprado um produto / Existe um pedido |
| Pós-condição | Atualização do status de entrega do pedido do cliente |
| Fluxo Principal | <p> 1.  O Cliente verifica o status do envio <p> 2. O Sistema apresenta ao Cliente o status atual a entrega <p> 3. O Sistema informa a entrega do produto <p> 4. O Cliente confirma a recepção do produto <p> 5. O Sistema envia uma notificação para o Cliente pedindo para avaliar o produto <p> 6.  Extensão para o caso de uso UC-09 Avaliar Produto|
| Fluxo Alternativo | <p> 3a1.1. O Sistema informa que o Cliente não estava na residência na hora da entrega <p> 3a1.2. O Sistema informa ao Cliente que será realizada uma nova tentativa de entrega no endereço de entrega <p> 3a1.3. Retornar ao passo 2 do Fluxo Principal |
| Fluxo de Exceção | <p> 2e1.1. O Sistema informa ao Cliente que o endereço de entrega não existe <p> 2e1.2. O Sistema informa ao Cliente para trocar o endereço de entrega, mantendo o status de envio como pendente <p> <br> 3e1.1. O Sistema informa ao Cliente que o mesmo não estava na residência na hora da entrega após a terceira tentativa <p> 3e1.2. O Sistema informa ao cliente que o produto ficará armazenado até que o cliente confirme que estará na residência para receber o produto |

# UC-09 Avaliar Produto
| Identificação | UC-09 Avaliar Produto |
|---------------|-------------|
| Função | Avaliação do produto entregue |
| Atores | Cliente <p> Engenheiro/Designer  |
| Pré-condição | O Produto deve ter sido entregue ao cliente |
| Pós-condição | A avaliação é postada nas avaliações dos produtos |
| Fluxo Principal |  <p> 1. O Cliente confirma o recebimento do produto <p> 2. O Sistema pede para o Cliente avaliar o produto entregue <p> 3. O Cliente aceita em avaliar o produto <p> 4. O Sistema pede a avaliação e comentários do produto para o Cliente <p> 5. O Cliente informa a qualidade da peça produzida, comentando e indicando a qualidade de ruim (1 estrela) a perfeito (5 estrelas) <p> 6. O Sistema recebe a avaliação do Cliente e repassa os comentários ao Engenheiro/Designer |
| Fluxo Alternativo | <p> 5a1.1. O Cliente informa que a peça está com defeito <p> 5a1.2. O Sistema repassa a informação para o Engenheiro/Designer para realizar a nova produção do produto <p> 5a1.3. Extensão para o caso de uso UC-08 Acompanhar Entrega |
| Fluxo de Exceção | <p> 1e1.1. O Cliente não recebe a peça final que foi enviada dentro do prazo de entrega. <p> 1e1.2. O Cliente faz a avaliação do não recebimento da peça final <p> 1e1.3. O Sistema envia a avaliação para o Engenheiro/Designer para realizar uma nova produção e entrega do produto <p> <br> 3e1.1. O Cliente não faz a avaliação do produto <p> 3e1.2. O Sistema finaliza o pedido sem avaliação|









