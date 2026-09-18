# 🔀 Capítulo 02 - Instruções, variáveis e controle de fluxo

## 🎯 Objetivo

Praticar os principais tipos de instrucoes Java cobrados no OCA: atribuicao, expressoes, condicionais, lacos, transferencia de controle, `switch`, `assert` e manipulacao inicial de arrays e colecoes.

## 📚 Topicos estudados

- Declaracao e atribuicao de variaveis.
- Tipos primitivos, wrappers e conversoes basicas.
- Operadores de atribuicao, incremento e decremento.
- Condicionais com `if`, `else if`, `else` e operador ternario.
- `switch` com `String`, enum e tipos compativeis.
- Iteracao com `for`, enhanced `for`, `while` e `do-while`.
- Palavras-chave `break`, `continue` e `return`.
- Assercoes com `assert`.
- Introducao a arrays e `ArrayList`.
- Logging com Log4j2 em exemplos didaticos.

## 🧪 Exemplos no repositório

- `Attribution`: atribuicoes, soma, conversao e incremento/decremento.
- `Conditionals`: enum, `switch`, ternario e mapeamento de valores.
- `FishingSession`, `FishingTrip`, `Fish`: fluxo de controle aplicado a um dominio simples.
- `IfThenElse`: condicoes encadeadas.
- `Bat`: exemplos com tipos e condicoes.
- `LoopFor`, `LoopWhile`, `LoopDoWhile`: estruturas de repeticao.
- `ControlKeywords`: `break`, `continue` e `return`.
- `ValidString`: exercicio com validacao de texto.
- `ValidBigFishes`: exercicio com lista e validacao.

## ⚠️ Pontos de atenção para OCA

- Em Java, `if` exige uma expressao booleana; numeros nao substituem booleanos.
- `=` atribui valor; `==` compara. Em expressoes booleanas, `if (flag = true)` compila e altera a variavel.
- `do-while` executa o corpo pelo menos uma vez.
- `break` encerra o laco ou `switch`; `continue` pula para a proxima iteracao.
- `switch` nao aceita todos os tipos. No Java 8, os casos comuns incluem `byte`, `short`, `char`, `int`, seus wrappers correspondentes, `String` e enum.
- O operador ternario precisa produzir valores compativeis nos dois ramos.

## ✅ Testes relacionados

- `src/test/java/oca/chapter02/AttributionTest.java`
- `src/test/java/oca/chapter02/ConditionalsTest.java`
- `src/test/java/oca/chapter02/ExamplesTest.java`

[⬅️ Voltar para Home](Home.md)

