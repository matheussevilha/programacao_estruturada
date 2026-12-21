<img src="assets/banner.png" alt="Programação Estruturada em C" width="100%">

<p align="center">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/GCC-333333?style=flat-square&logo=gnu&logoColor=white" alt="GCC">
  <img src="https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white" alt="Debian">
</p>

Estudos de programação estruturada em C, feitos inteiramente no terminal do Debian (editor, `gcc` e depuração pela linha de comando, sem interface gráfica).

## Conteúdo

| Pasta | O que tem |
|---|---|
| `book/` | Exercícios resolvidos, organizados por capítulo do livro de estudo |
| `test/` | Questões de prova resolvidas (ex.: conversão de maiúsculas e minúsculas em strings) |

## Como compilar e rodar

```bash
gcc -Wall -Wextra -o ex1 book/chapter_1/exercise_1.c
./ex1
```

## O que pratiquei

- Tipos, operadores e controle de fluxo
- Funções e passagem de parâmetros
- Vetores e strings (manipulação caractere a caractere)
- Compilação com avisos ativados e correção dos warnings do `gcc`
