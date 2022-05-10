# Requisitos e Execução Básica do Modelo

Os requisitos para execução do modelo SPARHTACUS (SPT) são:

  * Sistema Operacional (x64) Windows ou Linux;
  * Para processamento paralelo: MPIEXEC (Windows) ou OpenMPI (Linux);
  * Licença Gurobi (Opcional);
  * Decks oficiais do CEPEL (NEWAVE, DECOMP e DESSEM);


O SPT usa como referência os DECKs dos modelos oficiais disponibilizados pela [CCEE](https://www.ccee.org.br/acervo-ccee?periodo=365&fc=39789%2C39792). 

No entanto, o modelo utiliza um conjunto de dados de entrada em **formato próprio**, sendo necessária a conversão dos DECKs oficiais.

O fluxograma de execução do modelo é mostrado a seguir: 

<img src="https://user-images.githubusercontent.com/72265173/167463120-a0354ab3-0a2e-4b4b-8260-99156f9f45f5.PNG" width="699" height="407">

De forma geral, o fluxograma funciona da seguinte maneira: 

Se não possuir os dados de entrada no formato do SPT, é necessário realizar a **conversão** do deck da CCEE.

No momento da conversão dos dados, é possível alterar e adicionar dados extras a partir de um diretório de pré-configuração. Através dele é possível sobrescrever arquivos e até mesmo inserir o parque hidrelétrico de etapas de menor horizonte de planejamento. Na **pré-configuração**, o usuário pode alterar a decomposição do problema, alterar o número de estágios, data inicial, entre outros atributos. No entando, estes dados também podem ser alterados nos arquivos gerados após a conversão do deck oficial. 

Além disso, no âmbito do Curto Prazo, **dados adicionais** podem ser incluídos. Após a conversão os dados são impressos, podendo já ser **executado** em sequência ou não. O deck convertido pode ser acessado e devidas parametrizações nos dados de entrada podem ser feitas.

Com os dados prontos, o usuário pode **executar o modelo**, sendo possível paralelizar a resolução do problema.

Sendo assim, existem basicamente três possíveis escolhas a se fazer dentro do escopo de execução do modelo.

* Apenas a conversão dos DECKs oficiais para o formato utilizado pelo SPT;

* Apenas executar o estudo, no caso de já possuir os dados de entrada no formato SPT;

* Conversão do DECK oficial para o formato SPT e execução do modelo em seguida;

***



