# Documentação do desenvolvedor

## Principais funções

## Asserções básicas

A função TEST_IGNORE é utilizada para ignorar um bloco de testes. Esta funciona por meio de uma chave "on/off" que altera
a variável global TEST_IGNORE_UNITY. Quando esta variável é igual a 1 os testes são ignorados, quando esta variável é igual
a 0 os testes são realizados. O funcionamento da função ocorre como no exemplo abaixo: 

```sh
TEST_IGNORE on # Ligar a chave para ignorar testes
#... testes a seguir são ignorados
#... teste ignorado
#... teste ignorado
TEST_IGNORE off # Desligar a chave para ignorar testes
#... testes a seguir serão realizados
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
