## Gerando ID para chave de compilação

Abra o VS Code Quick Open (atalho Ctrl +Shift + P),e escolher:

`Advpl - Compiler Auth - ID Code Authorization to be requested by Totvs.`


## Preenchendo as configurações de chave de compilação
As variáveis abaixo devem ser preenchidas caso você tenha uma senha de compilação. Caso você deseje pegar o ID utilizado pelo VSCODE para gerar uma nova chave, veja o comando getAuthorizationId

    advpl.authorization_generation: Data de geração da chave no formato yyyyMMdd  
    advpl.authorization_validation: Data de validade da chave no formato yyyyMMdd  
    advpl.authorization_permission: 1 - Para permitir substituir fontes TOTVS, 0 - para não pemitir  
    advpl.authorization_code: Chave de Autorização

## Preenchimento baseado no arquivo de chave de compilação (*.aut)
Caso possua o arquivo de chave de compilação (*.aut) é possível utilizar o comando **advpl.generateAuthorizationConfig** - **Advpl - Gera informações de autorização baseada no arquivo .aut**. Ele irá solicitar o caminho do arquivo (Ex.: "C:\autoriza.aut") e com isso as informações serão geradas no arquivo de configurações da *workspace*.