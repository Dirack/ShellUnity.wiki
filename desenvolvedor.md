# Documentação do desenvolvedor

## Principais funções

## Asserções básicas

A função TEST_IGNORE é utilizada para ignorar um bloco de testes. Esta funciona por meio de uma chave "on/off" que altera
a variável global TEST_IGNORE_UNITY. Quando esta variável é igual a 1 os testes são ignorados, quando esta variável é igual
a 0 os testes são realizados. O funcionamento da função ocorre como no exemplo abaixo: 

```sh
TEST_IGNORE on # Ligar a chave para ignorar testes
TEST_ASSERT_TRUE "2==2" #... testes ignorado
TEST_ASSERT_FALSE "2==3" #... teste ignorado
TEST_ASSERT_FALSE "3==3" #... teste ignorado
TEST_IGNORE off # Desligar a chave para ignorar testes
# Os testes a seguir serão realizados
TEST_ASSERT_TRUE "2==2" #... testes realizado
TEST_ASSERT_FALSE "3==3" #... teste realizado
```

TEST_MESSAGE(){

        echo "$0:$BASH_LINENO:INFO: $1"
}

TEST_FAIL(){
        TEST_UNITY 1 "$BASH_LINENO" "$FUNCNAME"
}

TEST_FAIL_MESSAGE(){

        echo "$0:$BASH_LINENO:FAIL: $1"
        TEST_UNITY 1 "$BASH_LINENO" "$FUNCNAME"
}

TEST_PASS(){

        TEST_UNITY 0 "$BASH_LINENO" "$FUNCNAME"
}

TEST_PASS_MESSAGE(){

        echo "$0:$BASH_LINENO:PASS: $1"
        TEST_UNITY 0 "$BASH_LINENO" "$FUNCNAME"

}
