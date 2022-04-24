
### Cadastro
1. O Sistema apresenta duas opções de cadastro para o cliente/prestador:<br/>
       - Cadastro como cliente<br/>
       - Cadastro como prestador<br/>
2. O cliente/prestador escolhe qual vai ser o tipo de cadastro dele.
3. O Sistema com base na informação do tipo de cadastro dele, vai retornar um formulário para ser preenchido com os dados:<br/>
       • Cliente:<br/>
               - Nome (editável)<br/>
               - Endereço (editável)<br/>
               - CPF/CNPJ (editável)<br/>
               - Username (editável)<br/>
               - Email (editável) <br/>
               - Senha (editável)<br/>
               - Confirmação de senha (editável)<br/>
       • Prestador:<br/>
               - O Sistema pergunta para o prestador, se ele vai se cadastrar como um grupo ou prestador individual.<br/>
               - O Prestador responde ao formulário<br/>
               - O Sistema Envia um formulário com base na informação fornecida pelo Prestador:<br/>
                       o Grupo:<br/>
                               - Nome do grupo (editável)<br/>
                               - Número de integrantes (editável)<br/>
                               - Email (editável)<br/>
                               - Estilo Musical (editável) <br/>
                               - Localização (editável)<br/>
                               - Senha (editável)<br/>
                               - Preço/hora (editável)<br/>
                        o Sozinho:<br/>
                               - Nome (editável) <br/>
                               - Endereço (editável) <br/>
                               - CPF/CNPJ (editável)<br/>
                               - Username (editável)<br/>
                               - Email (editável) <br/>
                               - Senha (editável)<br/>
                               - Confirmação de senha (editável)<br/>
                               - Nome artístico (editável)<br/>
                               - Estilo Musical (editável)<br/>
                               - Localização (editável)<br/>
                               - Preço/hora (editável)


4. O cliente/prestador devolve o formulário preenchido para o Sistema.
5. O Sistema verifica os dados.
6. O Sistema envia um e-mail para o Cliente/Prestador com o Código que deve ser utilizado para preencher o formulário de verificação de e-mail. 
7. O Sistema envia um formulário de verificação de email para o Cliente/Prestador. 
8. O Cliente/Prestador verifica o seu e-mail e preenche o formulário com o Código informado. 
9. O cliente/prestador devolve o formulário preenchido para o Sistema
10. O Sistema verifica os dados e o Código.
11. O Sistema finaliza o Cadastro de usuário.

### Login
1. O Sistema Envia um formulário para o Cliente/Prestador solicitando: 
       - Username (editável)
       - Senha (editável)
2. O Cliente/Prestador preenche o formulário de login e devolve para o sistema
3. O sistema verifica os dados recebidos
4. O Sistema libera o acesso para o Cliente/Prestador
