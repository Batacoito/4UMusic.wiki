<h1>Cliente<h1>
<h2>Fluxo Principal<h2>

| Cliente | Sistema |
| --- | --- |
| 1. O cliente solicita vizualizar suas festas | 2. O sistema exibe as festas do cliente
| 3. O cliente seleciona uma de suas festas | 4. O sistema exibe as informações da festa selecionada

<h2>Fluxo Alternativo - O Cliente deseja criar uma festa<h2>

| Cliente | Sistema |
| --- | --- |
| 1a. O cliente solicita vizualizar suas festas | 2a. O sistema exibe as festas do cliente
| 3a. O cliente decide criar uma nova festa | 4a. O sistema exibe as informações para criação da festa
| 5a. O cliente preeenche as informações para criação da festa | 6a. O sistema confirma a criação da festa

<h2>Fluxo Alternativo - O Cliente deseja alterar as informações da festa<h2>

| Cliente | Sistema |
| --- | --- |
| 1b. O cliente solicita vizualizar suas festas | 2b. O sistema exibe as festas do cliente
| 3b. O cliente seleciona uma de suas festas | 4b. O sistema exibe as informações da festa selecionada
| 5b. O cliente solicita fazer uma alteração na festa selecionada | 6b. O sistema libera a edição da festa ao cliente
| 7b. O cliente realiza as alterações na festa e finaliza | 8b. O sistema pede uma confirmação das alterações
| 9b. O cliente confirma as alterações | 10b. O sistema notifica o prestador
| 11b. O cliente aguarda a confirmação do prestador para alteração

<h2>Fluxo Alternativo - O Cliente cancela alteração na festa<h2>

| Cliente | Sistema |
| --- | --- |
| 1.1b. O cliente solicita vizualizar suas festas | 2.1b. O sistema exibe as festas do cliente
| 3.1b. O cliente seleciona uma de suas festas | 4.1b. O sistema exibe as informações da festa selecionada
| 5.1b. O cliente solicita fazer uma alteração na festa selecionada | 6.1b. O sistema libera a edição da festa ao cliente
| 7.1b. O cliente realiza as alterações na festa e finaliza | 8.1b. O sistema pede uma confirmação das alterações
| 9.1b. O cliente não confirma as alterações e cancela | 10.1b. O sistema finaliza o processo e retorna para a tela de vizualização da festa

<h2>Fluxo Alternativo - O Cliente deseja cancelar a festa<h2>


Ver [Cancelamento de festa](https://github.com/Batacoito/4UMusic/wiki/Casos-de-Uso-Cancelamento-de-Festa)