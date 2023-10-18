# UC-02 Logar
| Identificação | UC-02 Logar |
|---------------|-------------|
| Função | Conceder acesso da conta do cliente no aplicativo |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | O Cliente tem acesso aos dados pessoais |
| Fluxo Principal |  <p> 1.	O Cliente acessa a página de login do aplicativo <p> 2.	O Sistema informa as opções de acesso <p> 3.	O Cliente informa o nome do usuário e a senha <p> 4.	O Sistema verifica as credenciais apresentadas e concede o acesso ao cliente |
| Fluxo Alternativo | <p> 3a1. O Cliente acessa a área de cadastro <p> 3a1.1. Extensão para o caso de uso UC-01 Realizar Cadastro <p> 3a1.2. Retornar ao passo 3 do fluxo principal <p> <br> <p> 3a2. O Cliente acessa a conta com a própria conta Google <p> 3a2.1. Retornar ao passo 4 do fluxo principal|
| Fluxo de Exceção | <p> 4e1. O Sistema informa que as credenciais estão erradas <p> <br> <p> 4e1.1. O Cliente corrige os dados das credenciais <p> 4e1.1.1 Retornar ao passo 4 do fluxo principal <p> <br> <p> 4e1.2. O Cliente continua informando as credenciais erradas <p> 4e1.2.1. O Sistema apresenta uma etapa de verificação humana ao cliente|





