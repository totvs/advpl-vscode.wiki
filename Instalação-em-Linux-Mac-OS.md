# Procedimento necessario para Linux ou Mac

A extensão usa o OpenSSL, portanto instale no seu sistema, caso não esteja instalado.

## Observação para o Linux

O binario do linux é compilado em x86, caso esteja usando um linux 64 bits, é necessário instalar as libs para 32 bits:
No mint:

`#apt-get install ia32-libs `

No Ubuntu:

`$sudo dpkg --add-architecture i386`

`$sudo apt-get update`

`$sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386`


A extensão foi testada no ubuntu e no mint.

