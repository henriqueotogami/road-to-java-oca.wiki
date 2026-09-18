# 🛠️ Capítulo 05 - Métodos, construtores, escopo e membros estáticos

## 🎯 Objetivo

Estudar como declarar e usar metodos, sobrecarga, passagem de parametros, escopo, variaveis de instancia, construtores, `this`, `super` e membros estaticos.

## 📚 Topicos estudados

- Declaracao de metodos e uso de `return`.
- Sobrecarga de metodos por assinatura.
- Parametros primitivos e referencias.
- Escopo de variaveis locais.
- Variaveis de instancia e estado por objeto.
- Construtores padrao e construtores sobrecarregados.
- Uso de `this` para referenciar o objeto atual.
- Uso de `super` em cenarios de heranca introdutoria.
- Metodos e variaveis estaticas.

## 🧪 Exemplos no repositório

- `MathTools`: metodo simples e sobrecarga.
- `LogManager`: sobrecarga aplicada a logging.
- `Number`: passagem de primitivos e objetos.
- `SampleMethod`: escopo local.
- `Television`: variaveis de instancia.
- `LoanDetails`: construtores e calculo de parcela.
- `ParentClass` e `ChildClass`: uso inicial de heranca e `super`.
- `Tools`: metodo estatico para formatacao de data.
- `ShippingPackage`: variavel estatica compartilhada para numero de rastreamento.

## ⚠️ Pontos de atenção para OCA

- A assinatura de metodo considera nome e tipos/ordem dos parametros, nao o tipo de retorno isoladamente.
- Java passa argumentos por valor. Para objetos, o valor passado e uma copia da referencia.
- Variaveis locais precisam ser inicializadas antes do uso.
- Variaveis de instancia recebem valor padrao.
- Construtores nao possuem tipo de retorno.
- `this` acessa membros do objeto atual; `super` acessa membros da superclasse.
- Membros `static` pertencem a classe, nao a uma instancia especifica.

## ✅ Testes relacionados

- `src/test/java/oca/chapter05/ExamplesTest.java`

[⬅️ Voltar para Home](Home.md)

