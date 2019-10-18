# O que é?
O WEBAPP é o suporte nativo do appserver para servir um smartclient HTML sem a necessidade de fazer instalações de outras coisas no ambiente.
Para informação detalhadas como habilitar o WEBAPP no seu serve visite o TDN em:

https://tdn.totvs.com/display/tec/WebApp+-+Configurando+nativamente+o+Application+Server+como+servidor+Web

#Debugando ou Executando via VSCODE.
Uma vez o WEBAPP configurado com o link acima, podemos configurar a extensão para ao dar F5 debugar abrindo esse smartclient.

Para tanto, precisamos fazer 2 coisas.

Adicionar o parametro "webapp": true no launch.
Exemplo de launch para web:

```
   {
            "name": "Advpl WEB",
            "type": "advpl",
            "request": "launch",
            "args": [],
            "cwd": "",
            "programRun": "${command:AskForProgramName}",
            "stopOnEntry": false,
            "enviromentInfo": "${command:GetEnvInfos}",
            "workspace": "${workspaceFolder}/",
            "webapp": true
        }

```

E na configuração do ambiente é necessário dizer a porta que o webapp usa:

```
"webappPort": "8486"
```