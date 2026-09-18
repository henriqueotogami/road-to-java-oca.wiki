# ☕ Capítulo 01 - Fundamentos, pacotes e compilação

## 🎯 Objetivo

Entender a base da plataforma Java, a organizacao de codigo em pacotes, o uso de imports, a estrutura de classes e o fluxo de compilacao e execucao com `javac`, `java`, bytecode e JVM.

## 📚 Topicos estudados

- Plataforma Java: Java SE, Java EE, Java ME e JVM.
- Filosofia de portabilidade: codigo `.java` compilado para bytecode `.class`.
- Pacotes com `package` e convencoes de nomenclatura.
- Imports simples, imports com curinga e imports estaticos.
- Pacote `java.lang` importado automaticamente.
- Estrutura de classes: campos, construtores, metodos e membros.
- Compilacao, interpretacao, classpath e propriedades de sistema com `-D`.
- APIs basicas citadas no estudo: `java.util`, `java.io`, `java.net`, AWT, Swing e JavaFX.

## 🧪 Exemplos no repositório

- `Example01PackageImport`: uso de pacote e importacao.
- `Example02SingleStaticImport`: import estatico de um unico membro.
- `Example03MultiStaticImport`: import estatico com multiplos membros.
- `Example04Spaceship`, `Example04Ship`, `Example04Dockable`: interfaces, classes e enum em um exemplo pequeno.
- `Example05GreetingsUniverse`: classe simples com retorno de mensagem.
- `Example06PropertiesManager`: leitura e consulta de propriedades do sistema.
- `Exercise01Import`: uso de imports para criar arquivos de log.
- `Exercise02Compile`, `Planet`, `Earth`, `Mars`, `Venus`: compilacao, subpacotes e classpath.
- `Study01StringTokenizer`: material complementar com `StringTokenizer`.

## ⚠️ Pontos de atenção para OCA

- `java.lang` e o unico pacote importado automaticamente.
- `import java.util.*` importa classes do pacote, mas nao importa subpacotes.
- Imports estaticos servem para membros estaticos, nao para membros de instancia.
- O comando `javac` compila fonte `.java`; o comando `java` executa a classe pelo nome qualificado.
- A opcao `-cp` ou `-classpath` define onde o compilador/JVM procura classes.
- Propriedades de sistema sao passadas com `-Dnome=valor`.

## ✅ Testes relacionados

- `src/test/java/oca/chapter01/ExamplesTest.java`
- `src/test/java/oca/chapter01/ImportAndCompileTest.java`

[⬅️ Voltar para Home](Home.md)

