#Replay
O Vscode apartir do 0.11 permite o "debug" de gravações de execuções feita pelo TdsReplay
Para maiores informações sobre o TDSReplay veja 

#Configurando

Abra a visualização de debug:
![image](https://user-images.githubusercontent.com/4764609/54455296-371f8a80-473a-11e9-9a55-b72f177b44a2.png)

Clique na engrenagem ao lado do combo box de launchs:

![image](https://user-images.githubusercontent.com/4764609/54455313-469ed380-473a-11e9-936e-88abf3242077.png)
Será aberto o arquivo launch.json, para adicionar o launch do replay, clique adicionar configuraçã (Add Configuration) e selecione o replay debug, o seu arquivo de launch.json deve parecer com o que segue:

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

#Debugando

![image](https://user-images.githubusercontent.com/4764609/54455598-fe33e580-473a-11e9-9aa4-80987fc1e386.png)

![image](https://user-images.githubusercontent.com/4764609/54455734-52d76080-473b-11e9-8c34-8711a1cb9b09.png)
