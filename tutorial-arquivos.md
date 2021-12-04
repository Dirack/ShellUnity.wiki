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