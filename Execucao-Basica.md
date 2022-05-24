# Execução Básica do SPTcpp

O modelo SPTcpp usa como referência os DECKs dos modelos oficiais disponibilizados pela [CCEE](https://www.ccee.org.br/acervo-ccee?periodo=365&fc=39789%2C39792) ou pelo ONS através do [portal SINTEGRE](https://sintegre.ons.org.br). No entanto, o modelo utiliza uma estrutura de dados de entrada em [formato próprio](https://github.com/SPARHTACUS/SPTcpp/wiki/Tipos-de-Arquivos-e-Dados#tipos-de-arquivos-e-dados), sendo necessária a conversão dos DECKs oficiais.

Em [sparhtacus.com/decks](https://sparhtacus.com/decks) são disponibilizados decks (datasets, dados de entrada) no formato SPT para o usuário realizar a execução de estudos. 

Para uma execução do modelo, o fluxograma abaixo ilustra as opções do usuário: 

<img src="https://user-images.githubusercontent.com/72265173/167463120-a0354ab3-0a2e-4b4b-8260-99156f9f45f5.PNG" width="699" height="407">

De maneira geral, o fluxograma segue da seguinte maneira: 

> Se não possuir os dados de entrada no formato do SPT, é necessário realizar a [conversão](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#convers%C3%A3o-dos-decks-oficiais) do deck oficial.

> No momento da conversão dos dados, é possível alterar e adicionar dados extras a partir de um diretório de pré-configuração. Através dele é possível sobrescrever arquivos e até mesmo inserir o parque hidrelétrico de etapas de menor horizonte de planejamento. Na [pré-configuração](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#pr%C3%A9-configura%C3%A7%C3%A3o), o usuário pode alterar a decomposição do problema, alterar o número de estágios, data inicial, entre outros atributos. No entanto, estes dados também podem ser alterados nos arquivos gerados da conversão do deck. 

> Além disso, no âmbito do Curto Prazo, [dados adicionais](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#dados-adicionais) podem ser incluídos. 

> Ao longo da conversão os dados são impressos em um diretório específico. Após a conversão, o modelo pode ser executado em sequência ou não. O deck convertido pode ser facilmente acessado e devidas parametrizações nos dados de entrada podem ser feitas antes da execução de um estudo.

> Com os dados prontos, o usuário pode [executar o modelo](https://github.com/SPARHTACUS/SPTcpp/wiki/Execu%C3%A7%C3%B5es#execu%C3%A7%C3%A3o-de-casos), sendo possível paralelizar a resolução do problema.

Sendo assim, existem basicamente três possíveis escolhas a se fazer dentro do escopo de execução do modelo.

* Apenas a conversão dos DECKs oficiais para o formato utilizado pelo SPT;

* Apenas executar o estudo, no caso de já possuir os dados de entrada no formato SPT;

* Conversão do DECK oficial para o formato SPT e execução do modelo em seguida;

Para maiores detalhes das etapas, pode-se seguir os hiperlinks ou acessar o menu na barra lateral deste documento
***

# Organização dos Diretórios
A conversão de dados oficiais e execução de estudos são feitas de maneira semelhante, a partir de um diretório raíz. Nele, o diretório com os dados de entrada deve estar presente. A depender do tipo de execução, é gerado um diretório que contém os dados de saída do modelo. Assim, basicamente existem dois diretórios principais no contexto do modelo SPTcpp, que são alocados no diretório raíz: _DadosEntrada_ e _DadosSaida_. 

No caso de uma conversão de dados, o diretório com os dados de entrada deve ter um nome específico, que depende do modelo oficial do deck (Newave, Decomp ou Dessem). Esse diretório possui nomenclatura _DadosEntrada_**Tipo**  Ao se converter este deck, o usuário escolhe um **nome** específico para o estudo em questão, ao qual pode ser alterado posteriormente. Esse é o nome atribuído aos diretórios _DadosEntrada_**Nome** e _DadosSaida_**Nome**

A partir do diretório raíz é chamado o executável do modelo SPTcpp e são passados alguns argumentos, aos quais dependem do tipo de execução (conversão ou otimização) e da etapa de planejamento. Mais informações podem ser encontradas em [conversão](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#convers%C3%A3o-dos-decks-oficiais) e [otimização](https://github.com/SPARHTACUS/SPTcpp/wiki/Execu%C3%A7%C3%A3o-de-Estudos#execu%C3%A7%C3%A3o-de-estudos). 

> Além disso, é indicado ao usuário adicionar um diretório contendo o executável do SPTcpp como um _path_ nas variáveis de ambiente, para facilitar na hora de chamá-lo.

## DadosEntrada
No diretório _DadosEntrada_**Nome** estão presentes todos os arquivos do tipo Operacional, que possuem os dados que entram diretamente no modelo matemático de otimização. Além destes arquivos, outros diretórios podem estar contidos: Otimizaçao, Simulacao e ProcessoEstocasticoHidrologico. Nos diretórios Otimizacao/Simulacao (depende do tipo de execução) podem estar compreendidos outros diretórios: _AtributosPremissasSPT_, _AtributosOperacionaisSPT_ e _AtributosPremissasTipo_. Os arquivos contidos nestes diretórios também dependem se é uma conversão de dados ou otimização de um problema. 

Em uma **conversão de dados**, os seguintes diretórios são criados dentro de _DadosEntrada_**Nome** :
* O diretório _\Otimizacao\AtributosPremissas_**Tipo**. Neste diretório, estão todos os arquivos do tipo Premissa utilizados no cálculo dos arquivos do tipo Operacional contidos no diretório _DadosEntrada_.
* Se a geração do processo estocástico for finalizada, seus arquivos estarão no diretório _\ProcessoEstocasticoHidrologico_. Além disso, os dados utilizados como premissa para sua geração estarão em _\Otimizacao\AtributosPremissas_**Tipo**_\ProcessoEstocasticoHidrologico_

Em uma **otimização/simulação de estudos** (neste caso, otimização), os seguintes diretórios são criados:
* São gerados os diretórios _\Otimizacao\AtributosPremissasSPT_ e _\Otimizacao\AtributosOperacionaisSPT_. Estes diretórios terão arquivos do tipo premissa e do tipo operacional que não entram diretamente no modelo de otimização. 
* Se um novo processo estocástico for instanciado, ele será alocado em _\Otimizacao\AtributosOperacionaisSPT\ProcessoEstocasticoHidrologico_.

> Para a formulação do problema, o modelo lê apenas os dados do tipo operacional contidos no diretório _DadosEntrada_**Nome**, além do processo estocástico no diretório _\ProcessoEstocasticoHidrologico_. Qualquer informação dentro dos diretórios internos não é lida.

## DadosSaida
No diretório _DadosSaida_**Nome** estão presentes arquivos de saída gerados pelo modelo. A depender do tipo de execução (otimização ou simulação), são criados os diretórios _Otimizacao_ e _Simulacao_. 

Ao se executar o modelo, nestes subdiretórios são impressos primeiramente arquivos com as variáveis de estado de todos os estágios contemplados no estudo. Ao longo da execução, são atualizados os arquivos resultado_por_iteracao.csv e custos_inferior_e_superior.csv. Além disso, ao fim de cada iteração é impresso o diretório (_\IdIteracao_**X**), ao qual contém diversas informações relacionadas às etapas _forward_ e _backward_. As informações impressas aqui dependem de diversas _flags_ setadas nos dados de entrada.


![dados_saida](https://user-images.githubusercontent.com/72265173/170063311-640cdb2c-50d3-40f8-8e33-7e6fc53c2e16.png)


Se o tipo de execução for **otimização e simulação**, no diretório _\Otimização\IdIteracao_**N** (última iteração) estarão os cortes gerados na etapa de otimização e no diretório _\Otimização\IdIteracao_**N+1** estarão os resultados da simulação.

No caso de uma **simulação**, os resultados estarão no diretório _\Simulacao\IdIteracao_0_.


