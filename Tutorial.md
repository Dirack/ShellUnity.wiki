# Tutorial - Asserções da shellunity

## TEST_PASS

Esta é a asserção mais simples da shellunity. A chamada TEST_PASS faz o teste passar. Basta utilizar como no
exemplo a seguir, a primeira linha do script carrega a biblioteca a segunda linha faz um teste passar:

```sh
source shellunity

TEST_PASS
```

Experimente colocar o código anterior em um script chamado 'testeshellunity.sh', dar permissão de execução e rodar
com o seguinte comando do shell:

```sh
chmod +x testeshellunity.sh
./testeshellunity.sh
```

## TEST_ASSERT_EQUAL