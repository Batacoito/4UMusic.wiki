<h1>Prestador<h1>
<h2>Fluxo Principal<h2>

| Prestador | Sistema |
| --- | --- |
|| 1. O sistema informa que a festa foi finalizada e pede a comprovação de presença ao prestador
| 2. O prestador recebe a solicitação e envia o comprovante de presença | 3. O sistema recebe a comprovação e avalia
| 4. O prestador aguarda a avaliação | 5. O sistema valida o comprovante e notifica o cliente 

<h2>Fluxo Alternativo - Prestador não consegue comprovar presença<h2>

| Prestador | Sistema |
| --- | --- |
|| 1a. O sistema informa que a festa foi finalizada e pede a comprovação de presença ao prestador
| 2a. O prestador recebe a solicitação e envia o comprovante de presença | 3a. O sistema recebe a comprovação e avalia
| 4a. O prestador aguarda a avaliação | 5a. O sistema invalida o comprovante e solicita novamente
| 6a. O prestador não consegue enviar o comprovante | 7a. O sistema então aplica uma penalidade ao prestador (Ver [Pagar Taxa - Fluxo Principal](https://github.com/Batacoito/4UMusic/wiki/Casos-de-Uso-Pagar-Multa)) e notifica o cliente