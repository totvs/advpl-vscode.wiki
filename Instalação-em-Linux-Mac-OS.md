# Procedimento necessario para Linux ou Mac

A extensão usa o OpenSSL, portanto instale no seu sistema, caso não esteja instalado.

Depois de instalar a extensão é necessario descompactar a pasta que esta dentro de:

~/.vscode/extension/killerall.x.x.x/bin/alpha/linux ou /mac

e decompactar o executavel:

tar -vzxf AdvplDebugBridge-linux.tar.gz ou AdvtecDebugBridgeMAC.zip

## Observação para o Linux

O binario do linux é compilado em x86, caso esteja usando um linux 64 bits, é necessário instalar as libs para 32 bits:
No ubuntu se faz dessa maneira:

#apt-get install ia32-libs 

A extensão foi testada no ubuntu e no mint.

