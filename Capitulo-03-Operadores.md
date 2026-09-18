# ➗ Capítulo 03 - Operadores

## 🎯 Objetivo

Consolidar o uso de operadores Java, com foco em precedencia, avaliacao de expressoes, operadores aritmeticos, relacionais, logicos, de atribuicao composta e comparacoes de igualdade.

## 📚 Topicos estudados

- Operadores aritmeticos: `+`, `-`, `*`, `/` e `%`.
- Incremento e decremento pre-fixado e pos-fixado.
- Operadores relacionais e igualdade.
- Operadores logicos booleanos: `&`, `|`, `^`, `!`.
- Operadores condicionais de curto-circuito: `&&` e `||`.
- Atribuicao simples e composta: `=`, `+=`, `-=`, `*=`, `/=`, `%=` e operadores de bit/deslocamento compostos.
- Diferenca entre comparacao de referencias e `equals`.
- Ordem de avaliacao e precedencia de operadores.

## 🧪 Exemplos no repositório

- `Order`: modelo simples para exercitar operadores em regras de negocio.
- `Operators`: agrupamento de exemplos com operacoes e expressoes.
- `PirateShip`: classe de apoio para cenarios praticos.
- `MainOperators`: execucao demonstrativa dos operadores.

## ⚠️ Pontos de atenção para OCA

- `i++` usa o valor atual e incrementa depois; `++i` incrementa antes de usar.
- `&&` e `||` fazem curto-circuito; `&` e `|`, quando usados com booleanos, avaliam os dois lados.
- `%` retorna o resto da divisao e sua avaliacao segue associatividade da esquerda para a direita.
- `==` em objetos compara referencias; `equals` compara conforme a implementacao da classe.
- Expressoes misturando boolean e numero, como `true + ","`, nao compilam.
- Atribuicoes compostas podem fazer conversao implicita que uma atribuicao simples equivalente nao faria sem cast.

## ✅ Testes relacionados

- `src/test/java/oca/chapter03/ExamplesTest.java`
- `src/test/java/oca/chapter03/ExerciseTest.java`

[⬅️ Voltar para Home](Home.md)

