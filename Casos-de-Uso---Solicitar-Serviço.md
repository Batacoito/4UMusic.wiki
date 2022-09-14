<h1>Cliente<h1>
<h2>Fluxo Principal<h2>

| Cliente | Sistema |
| --- | --- |
| 1. O cliente solicita uma busca por prestadores | 2. O sistema exibe a aba de busca ao cliente e pede para que preencha o campo de busca
| 3. O cliente preenche o campo de busca com suas preferências | 4. O sistema filtra as informações e fornece os resultados obtidos pela busca
| 5. O cliente seleciona o prestador desejado | 6. O sistema exibe o perfil do prestador selecionado
| 7. O cliente avalia o perfil do prestador e solicita o serviço | 8. O sistema pede para que o cliente escolha em qual festa deseja reservar
| 9. O cliente seleciona a festa desejada | 10. O sistema exibe uma tela para o cliente preencher um breve formulário
| 11. O cliente preenche as informações e envia ao sistema | 12. O sistema confirma a solicitação e envia a proposta ao prestador escolhido ver [Realizar Serviço - Fluxo principal](https://github.com/Batacoito/4UMusic/wiki/Casos-de-Uso-Realizar-Servi%C3%A7o)

<h2>Fluxo Alternativo - Cliente não possui uma festa criada<h2>

| Cliente | Sistema |
| --- | --- |
| 1a. O cliente solicita uma busca por prestadores | 2a. O sistema exibe a aba de busca ao cliente e pede para que preencha o campo de busca
| 3a. O cliente preenche o campo de busca com suas preferências | 4a. O sistema filtra as informações e fornece os resultados obtidos pela busca
| 5a. O cliente seleciona o prestador desejado | 6a. O sistema exibe o perfil do prestador selecionado
| 7a. O cliente avalia o perfil do prestador e solicita o serviço | 8a. O sistema identifica que o cliente não possui uma festa criada e direciona o cliente para a aba de criação de festas

<h2>Fluxo Alternativo - O sistema não encontra o prestador específico<h2>

| Cliente | Sistema |
| --- | --- |
| 1b. O cliente solicita uma busca por prestadores | 2b. O sistema exibe a aba de busca ao cliente e pede para que preencha o campo de busca
| 3b. O cliente preenche o campo de busca com suas preferências | 4b. O sistema não encontra resultados desejados e informa o cliente
| 5b. O cliente recebe a informação e realiza a busca novamente