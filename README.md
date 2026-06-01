# ProjetoPOAGrupo04

## Equipe

| Integrante            | Responsabilidade                              |
|-----------------------|-----------------------------------------------|
| Ruan Jesus Silva      | Modelo de dados e leitura do CSV              |
| Davi Amorim Araujo    | Padrão Singleton e relatório final            |
| João Henrique Souza   | Padrão Factory Method e processador de vendas |
| Felipe Ferreira       | Programação concorrente e threads             |
| Antonio Maia          | Integração geral, Main e testes               |

## Divisão de responsabilidades

**Ruan Jesus Silva** implementará a base do sistema: a classe `Venda.java`,
que representa cada registro do CSV, e o `CSVReader.java`, responsável pela
leitura e parse do arquivo de dados.

**Davi Amorim Araujo** desenvolverá o `RelatorioSingleton.java`, garantindo
uma instância única e thread-safe para acumulação dos resultados, e o
`RelatorioService.java`, que exibirá o relatório final no terminal.

**João Henrique Souza** criará a interface `VendaProcessor.java` e implementará
o padrão Factory Method por meio do `ProcessorFactory.java` e do
`VendaProcessorImpl.java`, responsável pelos cálculos de cada bloco de vendas.

**Felipe Ferreira** implementará a `VendaThread.java`, classe responsável pelo
processamento paralelo dos blocos do CSV utilizando a interface Runnable.

**Antonio Maia** realizará a integração de todos os módulos no `Main.java`,
coordenando a leitura, divisão dos dados, execução das threads e exibição
do relatório. Também ficará responsável pelos testes de integração e pela
revisão geral do código.
