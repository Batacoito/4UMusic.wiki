<h1>Cliente<h1>
<h2>Fluxo Principal<h2>

| Cliente | Sistema |
| --- | --- |
| 1. O cliente solicita exibir o perfil | 2. O sistema mostra o perfil do cliente
| 3. O cliente escolhe a opção de pagamentos | 4. O sistema acessa a aba de pagamentos
| 5. O cliente seleciona uma das opções de pagamento | 6. O sistema informa o método desejado
| 7. O cliente solicita adicionar uma nova forma de pagamento (cartão de crédito ou chave pix) | 8. O sistema solicita um preenchimeto de formulário ao cliente
| 9. O cliente preenche o formulário e envia ao sistema | 10. O sistema valida as informações e pede confirmação 
| 11. O cliente confirma os dados | 12. O sistema salva as informações e encerra o procedimento

<h2>Fluxo Alternativo - Cliente cancela operação<h2>

| Cliente | Sistema |
| --- | --- |
| 1a. O cliente solicita exibir o perfil | 2a. O sistema mostra o perfil do cliente 
| 3a. O cliente escolhe a opção de pagamentos | 4a. O sistema acessa a aba de pagamentos
| 5a. O cliente seleciona uma das opções de pagamento | 6a. O sistema informa o método desejado
| 7a. O cliente solicita adicionar uma nova forma de pagamento (cartão de crédito ou chave pix) | 8a. O sistema solicita um preenchimeto de formulário ao cliente
| 9a. O cliente preenche o formulário e envia ao sistema | 10a. O sistema valida as informações e pede confirmação 
| 11a. O cliente não confirma os dados e cancela a operação | 12a. O sistema recebe a mensagem de cancelamento e encerra o processo

<h2>Fluxo Alternativo - Cliente envia informações incorretas no formulário<h2>

| Cliente | Sistema |
| --- | --- |
| 1b. O cliente solicita exibir o perfil | 2b. O sistema mostra o perfil do cliente 
| 3b. O cliente escolhe a opção de pagamentos | 4b. O sistema acessa a aba de pagamentos
| 5b. O cliente seleciona uma das opções de pagamento | 6b. O sistema informa o método desejado
| 7b. O cliente solicita adicionar uma nova forma de pagamento (cartão de crédito ou chave pix) | 8b. O sistema solicita um preenchimeto de formulário ao cliente 
| 9b. O cliente preenche o formulário e envia ao sistema | 10b. O sistema  não valida as informações e pede reeprenchimento do formulário
| 11b. Ver Fluxo Principal

Alterações - Ver [Alteração Recebimento Cliente- Fluxo Principal](https://github.com/Batacoito/4UMusic/wiki/Casos-de-Uso-Altera%C3%A7%C3%B5es-Pagamento-Recebimento)