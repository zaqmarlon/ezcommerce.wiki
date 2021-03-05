Sempre que um evento de push/pull request(pr) for identificado no repo, o Github vai rodar os testes do PHPUnit e vai informar se aquele push/pr passou ou não.


Adicionar `ci.yml` no dir de workflows.
```yml
name: CI

on: [push, pull request]

jobs:
  build-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - uses: php-actions/composer@v5

      - name: PHPUnit Tests
        uses: php-actions/phpunit@v2
        with:
          bootstrap: vendor/autoload.php
          configuration: test/phpunit.xml
          args: --coverage-text
```