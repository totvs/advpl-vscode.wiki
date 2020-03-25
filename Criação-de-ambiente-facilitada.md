Para criar um ambiente, ao invés de editar o `.json` de configuração é possível utilizar um wizard que facilita alguns passos.

## Importante saber!
Ao utilizar esse wizard, todas as configurações de ambiente passam para a configuração de workspace, mesmo que você esteja utilizando de usuário. 

## Como usar?
Aperte `Ctrl+Shift+P` e procure o comando `Advpl - Cria environment para conexão` ou vá no **Gerenciador de Ambientes** da aba Explorer, e clique no `+` da barra de título (Adicionar novo ambiente).

Após isso serão apresentadas as seguintes perguntas:

1.  **Environment Appserver**: Ambiente configurado no appserver
2.  **Nome**: Nome que será usado para seleção dentro do `vscode`. **default**: ambiente configurado
3.  **Smartclient Path**: Path completo do Smartclient. Ex.: C:\bin\smartclient\
4.  **AppServer Version**: Versão do appserver
5.  **Server IP**: IP de conexão para o appserver. **default**: localhost
6.  **Porta do appserver**: Porta de conexão com o appserver
7.  **Usuário Protheus**: Usuário usado para conexão. **default**: Admin
8.  **Senha**: Senha usada para conexão (é executado automaticamente o comando de `cipher`)
9.  **Ambiente Habilitado**: Define se o ambiente estará habilitado para seleção. **default**: true
10. **Include list**: Lista de diretório de include. Ex.: C:\include1\;C:\include2\
11. **SSL**: Define se o ambiente utilizará conexão SSL (aparecerá somente se a versão do AppServer for 191205P)

## Editando
Todas as informações são gravadas nas **configurações da workspace**, portanto podem ser editadas normalmente posteriormente pelo usuário.




