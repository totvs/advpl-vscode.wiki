Devido a visual code não possuir uma maneira de customizar a interface gráfica, foi necessário a implementação da geração e aplicação de patch de maneira diferenciada.

A seguir veremos com gerar os patchs e como aplicar os mesmos.

# Configuração
Antes de gerar o patch lembre-se de configurar a seguinte chave nas configurações do Json:

`advpl.pathPatchBuild: c:\\patchs\\`


C:\Patch é o padrão.

Obs. O diretório precisa existir. Ele não será criado.

# Criando um patch

Para gerar um patch devemos criar um novo arquivo de qualquer extensão. E colocarmos o nome com extensão de cada arquivo que queremos gerar, 1 por linha.
Por exemplo, para gerar um patch com com os fontes fwapp e fwformview, criamos um arquivos assim:


`fwapp.prw`

`fwformview.prw`


Apos criar e salvar o arquivo devemos seleciona-lo para a geração.
Para fazer isso, devemos procurar o arquivo no lado esquerdo (no explorer do Vscode) clicar com o botao direto sobre o arquivo, e selecionar a opção:
Advpl - Path Set File to Build - Define qual arquivo texto será usado com a lista de arquivos para se gerar o patch.

Com o arquivo selecionado, utilize o comando(F1 ou CTRL+SHIFT+P):

Advpl - Path Build - Gera um dos fontes selecionados Patch(PTM).

Obs
Dessa maneira, podemos deixar vários arquivos com diversos configurações de patch e selecionar o que precisa para gerar;

# Aplicar

Com o ambiente correto selecionado, basta achar o arquivo do patch no explorer do vscode, clicar com o botão direito clicar em:

Advpl - Path Apply - Aplica um Patch(PTM).


Para visualizar os resultados, abra o console em View->OutPut(Ctrl+Shift+U) do lado direito, escolha no combo box Advpl

# Inspecionar as informações contidas no patch

Com o ambiente correto selecionado, basta achar o arquivo do patch no explorer do vscode, clicar com o botão direito clicar em:

Advpl - Path Info - Mostra o conteúdo de um pacote/Patch(PTM).

Um novo arquivo chamado patchInfo.log será criado na workspace com o resultado da analise do patch, mostando os fontes e suas respectivas datas.
