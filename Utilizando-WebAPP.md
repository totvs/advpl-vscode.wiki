# O que é?
O WEBAPP é o suporte nativo do appserver para servir um smartclient HTML sem a necessidade de fazer instalações de outras coisas no ambiente.
Para informação detalhadas como habilitar o WEBAPP no seu serve visite o TDN em:

https://tdn.totvs.com/display/tec/WebApp+-+Configurando+nativamente+o+Application+Server+como+servidor+Web

#Debugando ou Executando via VSCODE.
Uma vez o WEBAPP configurado com o link acima, podemos configurar a extensão para ao dar F5 debugar abrindo esse smartclient.

Para tanto, precisamos fazer 2 coisas.

1. Adicionar o parametro "webapp": true no launch.

**Exemplo** de launch para web:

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
            "webapp": true,
            "webappUrl": "http://localhost:1234/webapp"
        }

```

2. ~E na configuração do ambiente é necessário dizer a porta que o webapp usa:~

```
"webappPort": "8486"
```

A partir da versão **0.17.0** não existe mais a necessidade de definir a configuração `webappPort`, pois ela foi substituída pela `webappUrl` no launch, permitindo assim definir outras necessidades com debug via WebApp como: protocolo (HTTP/HTTPS), server/dns e porta (Multi protocolo ou WebApp) além do path do Webapp.

> Obs.: Em ambientes com Porta Multi Protocolo e APP_ENVIRONMENT ativos, o comportamento do WebApp muda, não funcionando mais o acesso pela porta do WebApp, e sim pela porta MPP com path `/webapp` na URL.