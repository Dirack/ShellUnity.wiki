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

## Exemplos de uso

Você encontrará exemplos de uso das funções e suítes de testes prontas na pasta 'shellunity/test'.

## Saída esperada

A shellUnity é baseada no projeto [Unity](http://www.throwtheswitch.org/unity), um framework para testes unitários em C. A saída esperada para uma suíte de testes é semelhante a do Unity. A seguir um exemplo de saída esperada após rodar a suíte de testes:

```
./test_example.sh 
./test_example.sh:24:INFO: Mensagem qualquer
./test_example.sh:27:TEST_ASSERT_EQUAL:PASS
./test_example.sh:28:TEST_PASS:PASS
./test_example.sh:29:PASS: Mensagem passou
./test_example.sh:29:TEST_PASS_MESSAGE:PASS
./test_example.sh:30:TEST_ASSERT_NOT_EQUAL:PASS
./test_example.sh:31:TEST_ASSERT_TRUE:PASS
./test_example.sh:32:TEST_ASSERT_FALSE:PASS
./test_example.sh:33:TEST_ASSERT_EQUAL_STRING:PASS
./test_example.sh:36:INFO: TESTES IGNORADOS
./test_example.sh:38:TEST_PASS:IGNORED
./test_example.sh:39:TEST_FAIL:IGNORED
./test_example.sh:43:TEST_ASSERT_EQUAL:FAIL
./test_example.sh:44:TEST_FAIL:FAIL
./test_example.sh:45:FAIL: Mensagem falhou
./test_example.sh:45:TEST_FAIL_MESSAGE:FAIL
./test_example.sh:46:TEST_ASSERT_NOT_EQUAL:FAIL
./test_example.sh:47:TEST_ASSERT_TRUE:FAIL
./test_example.sh:48:TEST_ASSERT_FALSE:FAIL
./test_example.sh:49:TEST_ASSERT_EQUAL_STRING:FAIL

-----------------------
16 Tests 7 Failures 2 Ignored
FAIL
```