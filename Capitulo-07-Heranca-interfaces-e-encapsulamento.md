# 🧬 Capítulo 07 - Herança, interfaces e encapsulamento

## 🎯 Objetivo

Estudar orientacao a objetos com heranca, classes abstratas, interfaces, sobrescrita de metodos, `super`, modificadores de acesso, encapsulamento, imutabilidade e polimorfismo basico.

## 📚 Topicos estudados

- Heranca com `extends`.
- Relacao IS-A entre superclasse e subclasse.
- Reutilizacao de codigo por heranca.
- Classes concretas e classes abstratas.
- Implementacao de interfaces com `implements`.
- Sobrescrita de metodos com `@Override`.
- Uso de `super` para acessar comportamento da superclasse.
- Modificadores de acesso: `private`, default, `protected` e `public`.
- Getters, setters e protecao do estado interno.
- Imutabilidade e boas praticas de modelagem.
- Polimorfismo basico.

## 🧪 Exemplos no repositório

- `Animal`, `NewDog`, `NewCat`, `NewFish`, `NewHorse`: relacao de heranca e comportamento compartilhado.
- `OldDog`, `OldCat`, `OldHorse`: contraste com modelos antes da heranca.
- `MusicPlayer`, `MP3Player`, `CDPlayer`: classe abstrata e subclasses concretas.
- `Phone`, `CellPhone`, `LandlinePhone`: interface e implementacoes.
- `ScoreBoard`: encapsulamento e controle de estado.
- `PhoneBookEntry`: getters, setters e protecao de dados.
- `Bicycle`, `TenSpeedBicycle`: heranca e extensao de comportamento.
- `Plant`, `MapleTree`, `Tulip`: especializacao por subclasse.
- `Printer`, `Fax`, `PrinterFaxCombo`: composicao de capacidades por interfaces/classes.
- `Callback`: estudo complementar em subpacote `study01`.

## ⚠️ Pontos de atenção para OCA

- Uma classe pode estender diretamente apenas uma classe.
- Uma classe pode implementar multiplas interfaces.
- Classes abstratas nao podem ser instanciadas diretamente.
- Uma classe concreta deve implementar metodos abstratos herdados.
- Metodos de interface sao publicos por contrato no contexto do Java 8.
- `private` restringe acesso a propria classe; `protected` permite acesso por pacote e subclasses.
- Encapsulamento protege detalhes internos e expoe uma API publica controlada.
- Polimorfismo permite tratar objetos de subclasses pelo tipo da superclasse ou interface.

## ✅ Testes relacionados

- `src/test/java/oca/chapter07/ExamplesTest.java`

## 📝 Observação sobre Gradle

Os arquivos de teste do capitulo existem, mas a task `chapter07` ainda nao aparece registrada no `build.gradle` da raiz lido nesta versao. Para executar tudo, use `./gradlew test`; para uma task dedicada, sera preciso adicionar um bloco semelhante aos capitulos anteriores.

[⬅️ Voltar para Home](Home.md)

