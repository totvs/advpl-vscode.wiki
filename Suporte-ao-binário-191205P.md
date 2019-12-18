# Usando o binário 191205P sem SSL
Caso seja utilizado o appserver SEM SSL na sua porta principal (o padrão da versão 191205P é utilizar) é possível utilizar sem alterar o Bridge de Compilação.

# Usando o binário 191205P com SSL
## Windows
É necessário alterar o Bridge para o Alpha.

`"advpl.alpha_compile": true,`

É necessário refazer o passwordCipher. Pois não é possível migrar a senha antiga.

### Caminhos com acentos no Windows e o Alpha Compile
O Alpha compile hoje possui restrição quanto a uso de path com acentuação.
Caso for utilizar o mesmo, verifique se no seu settings não tem algum caminho com (ç,á,ã,é, etc)

## Mac e Linux
Usuários de Mac e Linux já utilizam o novo modelo, não precisando alterar nada.

