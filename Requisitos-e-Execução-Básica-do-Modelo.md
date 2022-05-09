# Requisitos e Execução Básica do Modelo

Os requisitos para execução do modelo SPARHTACUS (SPT) são:

  * Sistema Operacional Windows x64
  * Win MPICH (Processamento Paralelo)
  * Licença Gurobi (Opcional)
  * Decks oficiais CCEE (NEWAVE, DECOMP e DESSEM)


O SPT usa como referência os DECKs dos modelos oficiais disponibilizados pela CCEE. No entanto, o modelo utiliza um conjunto de dados de entrada em **formato próprio**, sendo necessária a conversão dos DECKs.

O fluxograma de execução do modelo é mostrado a seguir: 

<img src="https://user-images.githubusercontent.com/72265173/167463120-a0354ab3-0a2e-4b4b-8260-99156f9f45f5.PNG" width="699" height="407">

De forma geral, o fluxograma funciona da seguinte maneira: primeiramente o usuário decide se usará arquivos de pré-configuração. A partir da pré-configuração é possível sobrescrever dados de entrada que seriam gerados através da conversão de um deck oficial.

Se não possuir os dados de entrada no formato do SPT, é necessário realizar a conversão do deck do CEPEL.

Além disso, no âmbito do Curto Prazo, dados adicionais podem ser incluídos. Após a conversão os dados são impressos, podendo já ser executado em sequência ou não. O deck convertido pode ser acessado e devidas parametrizações nos dados de entrada podem ser feitas.

Com os dados prontos, é possível executar o modelo.  Sendo assim, existem basicamente três possíveis escolhas a se fazer dentro do escopo do modelo.

* Apenas a conversão dos DECKs oficiais para o formato utilizado pelo SPT

* Apenas executar o estudo, no caso de já possuir os dados de entrada no formato SPT.

* Conversão do DECK oficial para o formato SPT e execução do modelo em seguida.

***