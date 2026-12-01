# Laboratórios de Programação · Grupo 9 · 329AF1

Programa de consola em C para operações sobre vetores e matrizes. Recebe doze inteiros entre 2 e 26.

## Compilar e executar a versão revista

A versão atual do programa está em `trabalho.c`, `trabalhoGP.c` e `trabalhoGP.h`. O `makefile` existente aponta para o protótipo, pelo que a compilação manual da versão atual é:

```sh
gcc -std=c17 -Wall -Wextra -Wpedantic trabalho.c trabalhoGP.c -lm -o trabalho
./trabalho --help
./trabalho
```

No Windows com GCC, use `-o trabalho.exe` e execute `.\trabalho.exe` no PowerShell. No menu básico, a opção 7 abre a ajuda e a opção 10 abre o menu avançado.

## Preparação da entrega

- [ ] Arquivar o protótipo e aplicar os nomes oficiais à versão final: `main-team-9.c`, `functions-team-9.c` e `functions-team-9.h`.
- [ ] Atualizar o `makefile` para compilar a versão final, ligar `-lm` e permitir `make clean` seguido de `make`.
- [ ] Rever validação de entrada, matriz de permutações e cálculo do valor mais próximo de 25.
- [ ] Documentar as funções da versão final e gerar o HTML a partir dos comentários.
- [ ] Atualizar o PDF do relatório LaTeX com o código final, os comandos e os resultados verificados.
- [ ] Testar a partir do ZIP extraído e submeter um único ZIP por grupo no Moodle.

[Instruções do docente](https://di.ubi.pt/~tsimoes/resources/14361/tw/) · [Ponto de entrega](https://moodle.ubi.pt/mod/assign/view.php?id=440242)
