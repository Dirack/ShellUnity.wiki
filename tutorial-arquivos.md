# Tutorial - Asserções de arquivos

## TEST_FILE_FIND

Esta asserção é utilizada para verificar se um arquivo existe. Basta passar o caminho absoluto do arquivo como
no exemplo a seguir:

```sh
source shellunity

TEST_FILE_FIND "test_file.sh"
```

Neste exemplo, a asserção verifica se o arquivo "test_file.sh" existe no diretório atual.

## TEST_DIR_FIND

Esta asserção é utilizada para verificar se um diretório existe. Basta passar o caminho absoluto do diretório como
no exemplo a seguir:

```sh
source shellunity

TEST_DIR_FIND "dir"
```

Neste exemplo, a asserção verifica se o diretório "dir" existe no diretório atual.

## TEST_FILE_X

Esta asserção verifica se o arquivo tem permissão de execução. Basta utilizar como no exemplo a seguir:

```sh
source shellunity

TEST_FILE_X "test_file.sh"
```

## TEST_FILE_R

Esta asserção verifica se o arquivo tem permissão de leitura. Basta utilizar como no exemplo a seguir:

```sh
source shellunity

TEST_FILE_R "test_file.sh"
```

## TEST_FILE_W

Esta asserção verifica se o arquivo tem permissão de escrita. Basta utilizar como no exemplo a seguir:

```sh
source shellunity

TEST_FILE_W "test_file.sh"
```