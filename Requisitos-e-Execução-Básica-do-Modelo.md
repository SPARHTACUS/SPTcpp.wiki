# Requisitos e Execução Básica do Modelo

Os requisitos para execução do modelo SPARHTACUS II podem ser encontradas no [README](https://github.com/SPARHTACUS/SPTcpp/blob/main/README.md) deste repositório.

Será disponibilizado no [site do projeto](https://sparhtacus.com/) decks prontos para o usuário realizar a execução de estudos. 

O SPT usa como referência os DECKs dos modelos oficiais disponibilizados pela [CCEE](https://www.ccee.org.br/acervo-ccee?periodo=365&fc=39789%2C39792) ou pelo ONS através do [portal SINTEGRE](https://sintegre.ons.org.br). 

No entanto, o modelo utiliza um conjunto de dados de entrada em [formato próprio](https://github.com/SPARHTACUS/SPTcpp/wiki/Tipos-de-Arquivos-e-Dados#tipos-de-arquivos-e-dados), sendo necessária a conversão dos DECKs oficiais.

O fluxograma de execução básica do modelo é mostrado a seguir: 

<img src="https://user-images.githubusercontent.com/72265173/167463120-a0354ab3-0a2e-4b4b-8260-99156f9f45f5.PNG" width="699" height="407">

De maneira geral, o fluxograma segue da seguinte maneira: 

Se não possuir os dados de entrada no formato do SPT, é necessário realizar a [conversão](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#convers%C3%A3o-dos-decks-oficiais) do deck oficial.

No momento da conversão dos dados, é possível alterar e adicionar dados extras a partir de um diretório de pré-configuração. Através dele é possível sobrescrever arquivos e até mesmo inserir o parque hidrelétrico de etapas de menor horizonte de planejamento. Na [pré-configuração](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#pr%C3%A9-configura%C3%A7%C3%A3o), o usuário pode alterar a decomposição do problema, alterar o número de estágios, data inicial, entre outros atributos. No entando, estes dados também podem ser alterados nos arquivos gerados após a conversão do deck oficial. 

Além disso, no âmbito do Curto Prazo, [dados adicionais](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#dados-adicionais) podem ser incluídos. Após a conversão os dados são impressos, podendo já ser executado em sequência ou não. O deck convertido pode ser acessado e devidas parametrizações nos dados de entrada podem ser feitas.

Com os dados prontos, o usuário pode [executar o modelo](https://github.com/SPARHTACUS/SPTcpp/wiki/Execu%C3%A7%C3%B5es#execu%C3%A7%C3%A3o-de-casos), sendo possível paralelizar a resolução do problema.

Sendo assim, existem basicamente três possíveis escolhas a se fazer dentro do escopo de execução do modelo.

* Apenas a conversão dos DECKs oficiais para o formato utilizado pelo SPT;

* Apenas executar o estudo, no caso de já possuir os dados de entrada no formato SPT;

* Conversão do DECK oficial para o formato SPT e execução do modelo em seguida;

Para maiores detalhes das etapas, pode-se seguir os hiperlinks ou acessar o menu na barra lateral deste documento
***



