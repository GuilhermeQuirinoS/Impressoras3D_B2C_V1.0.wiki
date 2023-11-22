## Modelo de Domínio
![](https://github.com/GuilhermeQuirinoS/Impressoras3D_B2C_V1.0/blob/main/Modelo%20de%20Dominio.drawio.png)

| Classe            | Descrição                                                 |
|-------------------|-----------------------------------------------------------|
| Cliente            | A classe Cliente é responsável por armazenar o nome, CPF e email de cada usuário. O Cliente avalia o(s) Protótipo(s); O Cliente realiza Pedido(s); O Cliente tem Residência(s); O Cliente possui Conta. |
| Orçamento         | A classe Orçamento é responsável por armazenar as informações relacionadas ao orçamento do Carrinho. O Orçamento possui Protótipo; O Orçamento contém um Carrinho; |
| Peça Produzida    | A classe Peça Produzida é responsável por armazenar as informações relacionadas a especificações e detalhamento. A Peça Produzida contém um Carrinho; A Peça Produzida faz parte de um Catálogo; |
| Catálogo          | A classe Catálogo é responsável por armazenar as informações sobre as peças em exposição disponíveis para compra. O Catálogo possui Peça Produzida; |
| Pagamento         | A classe Pagamento é responsável por armazenar as informações relacionadas ao método de pagamento que será utilizado pelo Cliente. O Pagamento é pago em Pedido; |
| Entrega           | A classe Entrega é responsável por armazenar as informações relacionadas ao status do envio. A Entrega possui Pedido; A Entrega possui ou não uma ou várias Avaliação; A Entrega é enviada para Residência;|
| Pedido                | A classe Pedido é responsável por armazenar as informações relacionadas à compra total do Cliente. O Pedido transforma em Carrinho; O Pedido é pago em formas de Pagamento; O Pedido possui uma Entrega; |
| Residência            | A classe Residência é responsável por armazenar as informações relacionadas ao endereço do cliente. A Residência possui um Cliente; |
| Conta                 | A classe Conta é responsável por armazenar as informações relacionadas ao usuário e senha do Cliente. A Conta possui Engenheiro/Designer. A Conta possui Cliente; |
| Engenheiro/Designer   | A classe Engenheiro/Designer é responsável por armazenar as informações relacionadas ao nome e experiência do profissional. Engenheiro/Designer possui Conta; Engenheiro/Designer desenvolve Protótipo; |
| Carrinho              | A classe Carrinho é responsável por armazenar as informações relacionadas ao valor individual da peça. O Carrinho contém Orçamento(s); O Carrinho contém ou não uma ou várias Peça(s) produzida(s); O Carrinho transforma em Pedido; |
| Avaliação             | A classe Avaliação é responsável por armazenar as informações relacionadas ao feedback do Cliente em relação aos produtos entregues. A Avaliação possui uma Entrega; |
| Protótipo             | A classe Protótipo é responsável por armazenar as informações relacionadas a alterações solicitadas, especificações e aprovação do cliente e data de produção. O Protótipo é avaliado pelo Cliente; O Protótipo é desenvolvido pelo Engenheiro/Designer.|

