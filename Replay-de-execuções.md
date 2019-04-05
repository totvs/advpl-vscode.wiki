# Replay
O Vscode apartir do 0.11 permite o "debug" de gravações de execuções feita pelo TdsReplay para maiores informações sobre o TDSReplay veja [aqui](http://tdn.totvs.com/display/tec/TDS+Replay).

# Configurando

Esta configuração só precisa ser feita a primeira vez.

Abra a visualização de debug:
![image](https://user-images.githubusercontent.com/4764609/54455296-371f8a80-473a-11e9-9a55-b72f177b44a2.png)

Clique na engrenagem ao lado do combo box de launchs:

![image](https://user-images.githubusercontent.com/4764609/54455313-469ed380-473a-11e9-936e-88abf3242077.png)

Será aberto o arquivo launch.json, para adicionar o launch do replay, clique adicionar configuração (Add Configuration) e selecione o replay debug, o seu arquivo de launch.json deve parecer com o que segue:

```json
{
 
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Replay Debug",            
            "type": "advpl-replay",
            "request": "launch",
            "cwd": "${workspaceFolder}/",
            "stopOnEntry": false,
            "enviromentInfo": "${command:GetEnvInfos}",
            "workspace": "${workspaceFolder}/",
            "ReplayTmpDir": "${command:ReplayTmpDir}",
            "replayExecId": "${command:ReplayExecId}"
        },
        {
            "name": "Advpl Debug",
            "type": "advpl",
            "request": "launch",
            
            "cwd": "${workspaceRoot}",
            "programRun": "${command:AskForProgramName}",
            "stopOnEntry": false,
            "enviromentInfo": "${command:GetEnvInfos}",
            "workspace": "${workspaceRoot}/"
        }
    ]
}


```

# Debugando
Devemos selecionar o arquivo de replay a ser debugado e a execução( dentro do mesmo arquivo pode ter mais do que uma gravação).

Abra o VS Code Quick Open (atalho Ctrl +Shift + P),e selecione Advpl- Select Replay File( Selecione o arquivo de replay)
Será apresentado um file chooser, devemos escolher um arquivo do tipo .trplay.

Após a analise será apresentada uma lista com as execuções disponíveis, escolha a desejada.

![image](https://user-images.githubusercontent.com/4764609/54455598-fe33e580-473a-11e9-9aa4-80987fc1e386.png)

Agora selecione a visualização de debug, e altera o launch para reply debuy, como na imagem abaixo.

![image](https://user-images.githubusercontent.com/4764609/54455734-52d76080-473b-11e9-8c34-8711a1cb9b09.png)

Na barra de views, existira um novo icone onde os fontes do replay com suas informações.
No primeiro nivel da arvore é apresentado os fontes, para ver a data de compilação do fonte, basta colocar o mouse em cima do nome do fonte:

![image](https://user-images.githubusercontent.com/4764609/55646649-1931cc80-57b2-11e9-960c-5fff24778837.png)

A se abrir temos todas as funcoes(linhas) chamadas no tempo daquele fonte:
![image](https://user-images.githubusercontent.com/4764609/55646707-441c2080-57b2-11e9-9d84-493fbe5c538f.png)



Pronto!
Coloque os pontos de paradas que desejar, e execute com F5 (Debugar).

Enjoy!
