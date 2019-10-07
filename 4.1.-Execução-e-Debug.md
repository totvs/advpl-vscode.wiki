# Debug
Para iniciar o debug pelo VSCode utilize a tecla de atalho F5.
Caso seja a primeira vez que inicia a execução do debug, selecione a opção ADVPL Debug, dessa forma o VSCode irá criar um arquivo de configuração. Apenas feche-o e selecione F5 novamente. Na Command Palette digite o nome do programa inicial.

# Configurações adicionais do Debug
Existe diversas chaves de configurações disponveis, que mudam o comportamento do debug:
* advpl.debug_multiThread - Habilita Debug multi Thread. Valor padrão false;
* advpl.debug_ignoreSourceNotFound - Ignorar os fontes não encontrados no debug. Valor padrão false;
* advpl.debug_showTables - Mostra as tabelas abertas.Valor padrão false;
* advpl.debug_showPrivates - Mostra as variáveis Privates. Valor padrão false;
* advpl.debug_showPublic - Mostra as variáveis Publicas. Valor padrão false;
* advpl.debug_showStatics - Mostra as variáveis Estáticas. Valor padrão false;

Por padrão apenas as variaveis locais são mostradas na aba de Debug.

# Execução
Para executar o client pelo VSCode utilize as teclas de atalho CTLR + F5