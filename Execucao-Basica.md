# Execução Básica do SPTcpp

O modelo SPTcpp usa como referência os Decks dos modelos oficiais disponibilizados pela [CCEE](https://www.ccee.org.br/acervo-ccee?periodo=365&fc=39789%2C39792) ou pelo ONS através do [portal SINTEGRE](https://sintegre.ons.org.br). No entanto, o modelo utiliza uma estrutura de dados de entrada em [formato próprio](https://github.com/SPARHTACUS/SPTcpp/wiki/Tipos-de-Arquivos-e-Dados#tipos-de-arquivos-e-dados), sendo necessária a conversão dos Decks oficiais.

Para uma execução do modelo, o fluxograma abaixo ilustra as opções do usuário:
 
![fluxograma](https://user-images.githubusercontent.com/11076274/171036152-8b14e0a5-e6eb-4bdf-86e1-336c9ea79329.png)

De maneira geral, o fluxograma segue da seguinte maneira: 

> Se não possuir os dados de entrada no formato do SPT, é necessário realizar a [conversão](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#convers%C3%A3o-dos-decks-oficiais) do deck oficial.

> No momento da conversão dos dados, é possível alterar e adicionar dados extras a partir de um diretório de pré-configuração. Através dele é possível sobrescrever arquivos e até mesmo inserir o parque hidrelétrico de etapas de menor horizonte de planejamento. 
> Na [pré-configuração](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#pr%C3%A9-configura%C3%A7%C3%A3o), o usuário pode alterar a decomposição do problema, os períodos de decisão do horizonte de estudo, alterar o número de estágios, entre outros atributos. Estes dados também podem manualmente ser alterados nos arquivos formato SPT gerados após conversão do deck. 

> [dados adicionais](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#dados-adicionais) resultantes do processamento dos modelos oficiais também podem ser incluídos, como as funções de custo futuro. 

> Ao longo da conversão os dados são impressos em um diretório específico. Após a conversão, o modelo pode ser executado em sequência ou não. O deck convertido pode ser facilmente acessado e devidas parametrizações nos dados de entrada podem ser feitas antes da execução de um estudo.

Uma vez estabelecidos os dados oficiais e de pré-configuração, na pratica, ao chamar o SPT, o usuário pode optar por uma das seguintes opções:

* Conversão do Deck oficial para o formato SPT e execução do modelo em seguida. Os arquivos oficiais devem estar no diretório _DadosEntrada_**DECK** e o seguinte argumento repassado na chamada do programa `-deck DECK` (sendo **DECK = NEWAVE**, **DECOMP** ou **DESSEM**).
* Apenas a conversão dos Decks oficiais para o formato utilizado pelo SPT. Nesse caso os arquivos oficiais devem estar no diretório _DadosEntrada_**DECK** e os seguintes argumentos repassados na chamada do programa `-deck DECK` (sendo **DECK = NEWAVE**, **DECOMP** ou **DESSEM**) e `-stop 1` para a parada do programa após a conversão.  
* Executar o estudo, no caso de já possuir os dados de entrada no formato SPT. Para isso, basta chamar o executável do programa que os dados no formato SPT serão lidos do diretório _DadosEntrada_.

> O nome do diretório _DadosEntrada_ dos arquivos no formato SPT pode ser incrementado com um apelido, conforme apresentado na seção seguinte. 

Com os dados prontos, o usuário pode [executar o modelo](https://github.com/SPARHTACUS/SPTcpp/wiki/Execu%C3%A7%C3%A3o-de-Estudos), sendo possível paralelizar a resolução do problema via _Message Passing Interface_ (MPI) conforme:

**Exemplo chamada MPIEXEC para paralelização em 10 processadores:**
* Windows: `mpiexec -n 10 SPTWIN.exe`
* Linux: `mpirun -np 10 ./SPTLNX`


# Organização dos Diretórios

## DadosEntrada

O diretório _DadosEntrada_**DECK** (sendo **DECK = NEWAVE**, **DECOMP** ou **DESSEM**) é o diretório em que o programa buscará os dados dos Decks oficiais para a conversão no formato SPT. Para isso, argumento `-deck DECK` deve ser repassado na chamada do programa, em que `DECK` deve ser substituído pelo nome do modelo oficial compatível com os dados: `NEWAVE` ou `NW`, `DECOMP` ou `DC`.

O diretório _DadosEntrada_**NICK** é o local em que o programa irá ler os arquivos de dados no formato SPT (atributos comum, vetores e matrizes, operacionais ou premissas), sejam fornecidos pelo usuário ou resultantes de uma conversão de deck. Vale mencionar que todos os atributos operacionais entrarão diretamente no modelo matemático de otimização e poderão ser consultados com a impressão da formulação dos subproblemas de otimização. O termo **NICK** (opcional) é um apelido a ser atribuído ao estudo, sendo repassado à chamada do programa via argumento `-nick NICK`.  

Em _DadosEntrada_**NICK** podem estar contidos os subdiretórios: _Otimizaçao_ e/ou _Simulacao_ (a depender do tipo de estudo) e _ProcessoEstocasticoHidrologico_. Nos diretórios _Otimizacao_ e/ou _Simulacao_ podem estar compreendidos os diretórios: _AtributosOperacionaisSPT_ e _AtributosPremissas_**Origem**. Em _AtributosOperacionaisSPT_ constam os atributos operacionais calculados pelo programa, seja por: pré-processamento a partir dos atributos premissa em _DadosEntrada_**NICK**, ou para complementar os dados fornecidos pelo usuário. Em _AtributosPremissas_**Origem** constam os arquivos premissa fornecidos pelo programa (quando ausentes em _DadosEntrada_**NICK**) para o calculo de algum atributo operacional. A **Origem** pode ser **SPT**, quando as premissas foram automaticamente geradas pelo programa, ou **NEWAVE**, **DECOMP** e **DESSEM** quando obtidas na conversão dos decks dos respectivos modelos.

**Exemplo:**

Em apenas uma **conversão de dados**, chamada com `-nick MP`, `-deck NEWAVE` e `-stop 1`, os seguintes diretórios serão criados:
* _DadosEntrada_**MP**, contendo os arquivos de atributos operacionais oriundos de _DadosEntrada_**NEWAVE**.
* _DadosEntrada_**MP**_/Otimizacao\AtributosPremissas_**NEWAVE** com os arquivos de atributos premissa utilizados no cálculo dos atributos operacionais de _DadosEntrada_**MP**.
* _DadosEntrada_**MP**_/ProcessoEstocasticoHidrologico_, contendo os atributos operacionais do processo estocástico hidrológico. Além disso, os dados utilizados como premissa para sua geração estarão em _DadosEntrada_**MP**_/Otimizacao/AtributosPremissas_**NEWAVE**_/ProcessoEstocasticoHidrologico_

Com o deck _DadosEntrada_**MP** pronto, os seguintes diretórios serão criados na execução de um estudo do tipo **otimização** chamado apenas com `-nick MP`:
* _DadosEntrada_**MP**_/Otimizacao/AtributosOperacionaisSPT_. Diretório criado caso o programa necessite calcular algum atributo operacional que não esteja no diretório _DadosEntrada_**MP**. Nesse caso, os valores dos atributos são calculados, escritos em arquivos, apagados da memória do programa e relidos a partir dos arquivos previamente escritos.
* _DadosEntrada_**MP**_/Otimizacao/AtributosPremissasSPT_. Diretório criado com as premissas utilizadas no cálculo de atributos operacionais em _DadosEntrada_**MP**_/Otimizacao/AtributosOperacionaisSPT_. Além disso, o diretório também é criado para exibir ao usuário informações (arquivos com inicial **_info_**) de pré-processamento de atributos operacionais. Os arquivos **_info_** não são lidos pelo programa.
* Em caso de:
  * 1. ausência do diretório _DadosEntrada_**MP**_/ProcessoEstocasticoHidrologico_;
  * 2. ausência de dados e/ou arquivos em _DadosEntrada_**MP**_/ProcessoEstocasticoHidrologico_ e;
  * 3. incompatibilidade dos parâmetros do estudo com o processo estocástico informado em _DadosEntrada_**MP**_/ProcessoEstocasticoHidrologico_;
  
  Um novo processo estocástico será instanciado em _DadosEntrada_**MP**_/Otimizacao/AtributosOperacionaisSPT/ProcessoEstocasticoHidrologico_ e _DadosEntrada_**MP**_/Otimizacao/AtributosPremissasSPT/ProcessoEstocasticoHidrologico_.

## DadosSaida
No diretório _DadosSaida_**NICK** estão presentes arquivos de saída gerados pelo modelo. A depender do tipo de estudo (otimização e/ou simulação), são criados os diretórios _Otimizacao_ e/ou _Simulacao_. 

Ao se executar o modelo, nestes subdiretórios são impressos primeiramente arquivos com as variáveis de estado de todos os estágios contemplados no estudo. Ao longo da execução, são atualizados os arquivos_resultado_por_iteracao.csv_ e _custos_inferior_e_superior.csv_. Além disso, ao fim de cada iteração é criado o diretório (_/IdIteracao_**X**), ao qual contém informações relacionadas às etapas _forward_ e _backward_. As informações impressas aqui dependem de _flags_ setadas nos dados de entrada.


![dados_saida](https://user-images.githubusercontent.com/72265173/170063311-640cdb2c-50d3-40f8-8e33-7e6fc53c2e16.png)


Se o tipo de execução for **otimização e simulação**, no diretório /_Otimização_/_IdIteracao_**N** (última iteração) estarão os cortes gerados na etapa de otimização e no diretório /_Otimização_/_Simulacao_ estarão os resultados da simulação.

No caso de uma **simulação**, os resultados estarão no diretório /_Simulacao_.


