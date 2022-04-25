| Título | Explicação |
| --- | --- |
| Nome | Avaliar Propostas |
| Descrição | O prestador avalia as propostas feitas pelo cliente, e decide se vai aceitar ou não |
| Ator | Prestador |
| Pré-Condição | O cliente já deve ter tentado reservar prestador |
| Pós-Condição | Notifica o cliente sobre a resposta da proposta |

• Fluxo Principal

        1.    O prestador solicita ver as propostas
        2.    O sistema mostra as propostas
        3.    O prestador seleciona uma proposta de festa
        4.    O sistema mostra uma descrição da proposta de festa
        5.    O prestador aceita a proposta de festa
        6.    O sistema confirma a resposta
        7.    O sistema confirma o prestador na festa
        8.    O sistema notifica o cliente

• Fluxo Alternativo

       3a.    O prestador seleciona uma proposta de alteração
       3a1.   O sistema mostra a descrição da proposta de alteração
       3a2.   O prestador aceita a proposta de alteração
       3a3.   Retorna ao passo 6 do fluxo principal

       5a.    O prestador rejeita a proposta de festa
       5a1.   O sistema notifica o cliente
       5a2.   Retorna ao passo 2 do fluxo principal

       7a.    O sistema confirma a alteração na festa
       7a1.   Retorna ao passo 8 do fluxo principal

       3a2.   O prestador rejeita a proposta de alteração
       3a2.1. O sistema notifica o cliente
       3a2.2. O sistema cancela a presença da banda na festa
       3a2.3  Retorna ao passo 2 do fluxo principal
	

• Extensões
       -Nenhum


• Inclusões
       -Nenhum
