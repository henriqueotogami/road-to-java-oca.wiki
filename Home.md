# 📘 Road to Java OCA - Wiki

<div align="center">
<img width="300" src="https://github.com/henriqueotogami/road-to-java-oca/blob/main/src/main/resources/images/rounded-header-otogami.png?raw=true">
<br>
</div>

Bem-vindo a Wiki oficial do repositório `road-to-java-oca`.

Este projeto documenta, de forma estruturada e rastreavel, a jornada de preparação para a certificação Oracle Certified Associate Java SE 8 Programmer I. A wiki organiza os resumos conceituais dos capítulos estudados e aponta onde encontrar os exemplos e testes no repositório principal.

## 📚 Capítulos

- [Capítulo 01 - Fundamentos, pacotes e compilação](Capitulo-01-Fundamentos-pacotes-e-compilacao.md)
- [Capítulo 02 - Instruções, variáveis e controle de fluxo](Capitulo-02-Instrucoes-variaveis-e-controle-de-fluxo.md)
- [Capítulo 03 - Operadores](Capitulo-03-Operadores.md)
- [Capítulo 04 - Tipos primitivos, objetos, wrappers e enums](Capitulo-04-Tipos-primitivos-objetos-wrappers-e-enums.md)
- [Capítulo 05 - Métodos, construtores, escopo e membros estáticos](Capitulo-05-Metodos-construtores-escopo-e-membros-estaticos.md)
- [Capítulo 06 - Arrays](Capitulo-06-Arrays.md)
- [Capítulo 07 - Herança, interfaces e encapsulamento](Capitulo-07-Heranca-interfaces-e-encapsulamento.md)

## 🧭 Como estudar pelo repositório

1. Leia o resumo do capítulo nesta wiki.
2. Abra os exemplos em `src/main/java/oca/chapterXX`.
3. Leia os testes em `src/test/java/oca/chapterXX`, porque eles mostram o comportamento esperado.
4. Rode a task Gradle do capítulo quando existir.

```bash
./gradlew chapter01
./gradlew chapter02
./gradlew chapter03
./gradlew chapter04
./gradlew chapter05
./gradlew chapter06
```

O Capítulo 07 possui exemplos e testes em `src/`, mas a task `chapter07` ainda nao esta registrada no `build.gradle` da raiz nesta versao lida.

## 🧱 Estrutura do projeto

O projeto usa Java com alvo de compilação Java 8, Gradle, JUnit 5, JaCoCo e SonarCloud.

- `src/main/java/oca/chapterXX`: exemplos práticos por capítulo.
- `src/test/java/oca/chapterXX`: testes automatizados dos exemplos.
- `docs/chapter01`: anotacoes e artigo do primeiro capítulo.
- `docs/chapter02`: anotacoes sobre instrucoes Java.
- `src/main/java/oca/chapter*/chapter*Exam*.txt`: simulados e anotacoes de acertos/erros por capítulo.

## 🔄 Fluxo de trabalho

O estudo segue um fluxo disciplinado:

- Criar uma Issue definindo o escopo do tópico.
- Criar uma branch baseada em `main`.
- Implementar exemplos e documentação.
- Abrir um Pull Request.
- Após validação do CI, realizar o merge.
- Fechar a Issue e registrar progresso.

Esse fluxo transforma o estudo para certificação em um processo de engenharia com rastreabilidade, validação automática e histórico técnico auditável.

## 💛 Apoie e acompanhe

<div align="center">
<br>
<h3>☕ Apoie o projeto</h3>
<a href="https://ko-fi.com/henriqueotogami/tip" target="_blank"><img width="500" src="https://github.com/henriqueotogami/road-to-java-oca/blob/main/src/main/resources/images/kofi-henrique-otogami.jpg?raw=true" alt="Apoie no Ko-fi"></a>
<br><br>
<a href="https://ko-fi.com/henriqueotogami" target="_blank"><img width="200" src="https://cdn.ko-fi.com/cdn/kofi3.png?v=3" alt="Apoie o Projeto"></a>
<br><br>
<a href="https://dev.to/henriqueotogami" target="_blank"><img src="https://img.shields.io/badge/Dev.to-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white" alt="Dev.to"></a>
<a href="https://medium.com/@henriqueotogami" target="_blank"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
<a href="https://ko-fi.com/henriqueotogami/tip" target="_blank"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
<a href="https://www.linkedin.com/in/henrique-matheus-alves-pereira" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://instagram.com/henriqueotogami.dev" target="_blank"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
<br>
</div>
