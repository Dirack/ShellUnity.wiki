# Documentação do usuário

## Instalação

A forma mais simples de utilizar a shellunity é chamando a biblioteca de funções no início do Shell Script:

```sh
source shellunity
```

As funções serão carregadas e estarão disponíveis na memória no momento da execução do script com a suíte de testes.
A biblioteca pode ser encontrada na pasta 'shellunity/src' deste repositório.

## Tutorial (Quick Start)

Vá para a pasta raíz do repositório e crie o seguinte shell script com o nome 'olashellunity.sh':

```sh
#!/bin/bash

source src/shellunity

TEST_MESSAGE "Meu primeiro teste com shellunity!"
```

Basta dar permissão de execução e rodar o script com o comandos a seguir:

```sh
chmod +x olashellunity.sh
./olashellunity
```

O primeiro comando do script carrega as definições das funções da biblioteca na memória a partir do arquivo
'src/shellunity'. A linha seguinte é para chamar a função para exibir uma mensagem na tela "Meu primeiro teste com shellunity!".
A saída esperada será:

```
./olashellunity.sh 
./olashellunity.sh:5:INFO: Meu primeiro teste com shellunity!

-----------------------
0 Tests 0 Failures 0 Ignored
PASS
```

Exibindo a mensagem e indicando que todos os testes passaram (mensagem padrão PASS).

## Exemplos de uso

Você encontrará mais exemplos de uso das funções da shellunity e suítes de testes prontas na pasta
[shellunity/test](https://github.com/Dirack/shellUnity/tree/main/test).
Basta dar permissão de execução aos scripts da pasta, e rodar como no exemplo a seguir:

```sh
chmod +x script.sh
./script.sh
```

Estes scripts são exemplos de uso das asserções disponíveis da biblioteca shellunity. Para uma documentação
detalhada das asserções consulte o nosso [tutorial](https://github.com/Dirack/shellUnity/wiki/Tutorial)