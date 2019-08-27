Esta Extensão contribui com suporte a tema de ícones para pastas e extensões de arquivos suportadas.

## Extensões de Arquivos x Ícones
> **Importante!** Esta Extensão suporta mais extensões de arquivos, porém atualmente somente os abaixo estão tratados com ícones personalizados.

Extensão | Ícone | Tipo |
---------|-------|------|
prw | ![image](https://user-images.githubusercontent.com/10109480/63781819-beb01e80-c8c0-11e9-955a-3135ec8d5408.png) | AdvPL
prx | ![image](https://user-images.githubusercontent.com/10109480/63781819-beb01e80-c8c0-11e9-955a-3135ec8d5408.png) | AdvPL
prg | ![image](https://user-images.githubusercontent.com/10109480/63781819-beb01e80-c8c0-11e9-955a-3135ec8d5408.png) | AdvPL
tlpp | ![image](https://user-images.githubusercontent.com/10109480/63781994-0f277c00-c8c1-11e9-91b4-ceef65973ce9.png) | TL++
ptm | ![image](https://user-images.githubusercontent.com/10109480/63782074-32eac200-c8c1-11e9-80b1-2224a42b6336.png) | Ptm
ch | ![image](https://user-images.githubusercontent.com/10109480/63782182-64fc2400-c8c1-11e9-93da-3affd09be57a.png) | Include
aph | ![image](https://user-images.githubusercontent.com/10109480/63781884-e1dace00-c8c0-11e9-96d0-a1c311277505.png) | HTTP
apw | ![image](https://user-images.githubusercontent.com/10109480/63781884-e1dace00-c8c0-11e9-96d0-a1c311277505.png) | HTTP

## Configuração
Existem três formas para habilitar o suporte de ícones desta Extensão.

- Execute o comando `workbench.action.selectIconTheme` usando o comando: `Ctrl + Shift + P` > `Preferences: File Icon Theme` e selecione o ícone `advplIcons`: 

![image](https://user-images.githubusercontent.com/10109480/63792311-aeee0580-c8d3-11e9-9e4e-120729a5cfe5.png)

- Defina o tema de ícones diretamente pelo Gerenciador de Extensões do VsCode clicando no botão `Set File Icon Theme`:

![image](https://user-images.githubusercontent.com/10109480/63792441-e65cb200-c8d3-11e9-940a-7d5a5bd13f32.png)

- Ou diretamente nas configurações do VsCode, definindo a configuração: `"workbench.iconTheme": "advplIcons"`.

## Importante
Habilitando o tema desta extensão, ela irá sobrepor um **tema já existente/configurado**, oferecendo suporte apenas aos ícones registrados e suportados por esta extensão.

Como sugestão, recomendamos utilizar a configuração `"workbench.iconTheme": "advplIcons"` nas configurações do Workspace, e não nas configurações de usuário. Fazendo assim, os ícones desta extensão aparecerão apenas nos projetos TOTVS.

## Colaboração
Caso deseje colaborar com mais ícones, é necessário criar o ícone (recomendamos em SVG) e adicioná-lo no arquivo `advpl-icon-theme.json` presente na raiz do projeto desta Extensão e relacioná-lo com a extensão de arquivo correspondente.

Os ícones devem ficar no diretório `\images\icons\`. 

Caso for utilizar o mesmo ícone, porem somente alterar as cores, recomendamos utilizar o Programa [Inkscape](https://inkscape.org) e alterar a cor utilizando a paleta no formato **Roda**, para assim manter a mesma matriz de cores utilizada nos outros ícones.

> Todos Pull Requests de ícones passarão antes por uma avaliação antes de serem publicados.