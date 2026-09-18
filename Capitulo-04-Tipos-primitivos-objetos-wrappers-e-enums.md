# 🧱 Capítulo 04 - Tipos primitivos, objetos, wrappers e enums

## 🎯 Objetivo

Estudar os tipos fundamentais da linguagem, literais, wrappers, `Object`, enums e diferencas entre valores primitivos e referencias.

## 📚 Topicos estudados

- Tipos primitivos: `byte`, `short`, `int`, `long`, `float`, `double`, `char` e `boolean`.
- Literais numericos e limites de cada tipo.
- Caracteres e valores Unicode com `char`.
- Tipo `boolean` e restricao a `true`/`false`.
- `Object` como raiz da hierarquia de classes.
- Wrappers, com destaque para `Integer`.
- Enums e constantes nomeadas.
- Exercicio `ERACalculator`.

## 🧪 Exemplos no repositório

- `ExampleByte`, `ExampleShort`, `ExampleInt`, `ExampleLong`: inteiros e limites.
- `ExampleFloat`, `ExampleDouble`: ponto flutuante.
- `ExampleChar`: caracteres.
- `ExampleBoolean`: booleanos.
- `ExampleObject`: uso de `Object`.
- `ExampleWrapperInteger`: wrapper `Integer`.
- `ExampleEnum`: declaracao e uso de enum.
- `ERACalculator`: exercicio do capitulo.

## ⚠️ Pontos de atenção para OCA

- Primitivos armazenam valores; variaveis de objeto armazenam referencias.
- `boolean` nao aceita `0`, `1` ou strings como substitutos.
- Literais `long` usam sufixo `L`; literais `float` usam `F`.
- Conversoes implicitas so ocorrem quando nao ha risco de perda fora das regras da linguagem; caso contrario, e necessario cast.
- Wrappers podem usar autoboxing e unboxing, mas `null` em unboxing gera `NullPointerException`.
- Enums sao tipos seguros para constantes conhecidas.

## ✅ Testes relacionados

- `src/test/java/oca/chapter04/ExamplesTest.java`
- `src/test/java/oca/chapter04/ExercisesTest.java`

[⬅️ Voltar para Home](Home.md)

