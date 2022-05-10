# Sobre o SPARHTACUS

O modelo computacional SPARHTACUS II (**S**tochastic **P**rogramming **A**lgorithm fo**R** **H**ydro**T**ermal **A**llocation via **CU**ts and **S**ampling) foi concebido no âmbito do projeto de P&D ANEEL PD-07427-0318/2018. Foi desenvolvido pela Norus Energy e pelo LABPLAN/UFSC e financiado pela Norte Energia S.A. 

O SPARHTACUS II é um software compreendido como um sistema computacional que incorpora técnicas de programação matemática – algumas existentes e outras desenvolvidas no projeto – para a solução do problema do planejamento eletroenergético brasileiro. O SPARHTACUS II é um modelo de alto desempenho e grande porte de programação estocástica multiestágio linear inteira-mista, em que decisões eletro-energéticas são tomadas ao se tratar todas as etapas de planejamento, incluindo a programação diária de maneira integrada. Busca-se um maior alinhamento entre a representação computacional das etapas do SIN com a operação real do setor elétrico. Com a maior precisão na representação das etapas de planejamento, os resultados computacionais obtidos tendem a melhor sinalizar aos agentes e ao operador do sistema a realidade operativa a ser defrontada pelo setor.

Adicionalmente, desenvolveu-se um modelo de otimização não-linear, com a representação mais detalhada dos componentes, com o objetivo de fornecer um ponto de operação ainda mais refinado que aquele obtido na programação diária para ser usado nos estudos de pré-operação.


Este wiki serve como manual do usuário, onde será apresentado como utilizar modelo SPARHTACUS II.  


---------------------------------------------------------------------------------------------------------------------------------------------------------
## Visão Geral do Modelo
O modelo SPARHTACUS II é composto por dois módulos, ou submodelos, nomeados como SPTcpp e [SPTpy](https://github.com/SPARHTACUS/SPTpy). O módulo SPTcpp, implementado em C++ e compilado em Windows e Linux, pode ser instanciado (ou executado) para se resolver cada uma das etapas da cadeia de planejamento do ONS, desde o médio ao curtíssimo prazo. O módulo SPTcpp também permite uma ampla flexibilização nos horizontes das etapas de planejamento. Isto é, desde que sejam utilizados o algoritmo de solução e os dados apropriados para o problema, uma etapa de planejamento pode ser definida com os mais diversos horizontes de planejamento e períodos de tomada de decisão, podendo inclusive abranger todas as etapas de planejamento do setor em um único estudo. Isso torna possível que, por exemplo, um estudo de médio prazo seja configurado com decisões se-manais, diárias e/ou horárias e inclusão de toda a complexidade de restrições usualmente em-pregada no curto e curtíssimo prazo. 

O módulo SPTpy foi desenvolvido para a exploração de técnicas avançadas de programação matemática com foco na resolução de problemas com as características da etapa de curtíssimo prazo e inclusão do unit commitment hidráulico (o qual não é contemplado pelo modelo DESSEM). Nesse contexto, o módulo SPTpy foi implementado em Python devido à maior facilidade e dinamismo em prototipação computacional.

Na figura abaixo é ilustrado uma cadeia de etapas do módulo SPTcpp denominadas PD, CP e MP, com as respectivas modelagens, além do acoplamento com o módulo SPTpy.

<img src="https://user-images.githubusercontent.com/72265173/167628000-535b9734-5b84-4be2-9e2f-9f5605fa0ce1.png" width="700" height="500">

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Características e Inovações do Modelo

O modelo SPARHTACUS II (SPT) busca representar de forma mais realista as etapas de planejamento eletroenergético, assim como suas dinâmicas. Apesar de já existirem modelos comerciais e acadêmicos com este fim, muitos dos desenvolvimentos e abordagens utilizadas no modelo são originais e inovadoras. 

Além disso, todo ganho em eficiência computacional é revertido na melhora da modelagem dos componentes do problema. Assim, o modelo emprega métodos de eficiência computacional como a paralelização assíncrona e técnicas de redução de cenários baseada na distância aninhada.

A seguir são citadas algumas inovações do modelo:

* Todos os arquivos do modelo SPT tem a extensão .csv e podem ser **facilmente acessados e alterados**;
* Estrutura de dados simplificada e padronizada;
* O modelo é muito flexível na entrada de períodos, que também é feito de forma padronizada;
* Transparência e auditabilidade dos dados: O usuário tem acesso à todos os dados que estão sendo inseridos diretamente na formulação do problema. Além disso, é possível imprimir todas as equações utilizadas pelo modelo;
* Flexibilidade na hora de montar o problema. O usuário pode definir a decomposição do problema alterando os períodos de otimização, de tomada de decisão e do processo estocástico;
* Múltiplo instanciamento da etapas de planejamento;
* Diferentes estratégias para acoplar as etapas de planejamento, estaticamente e dinamicamente;
* Limite de tempo na etapa recursiva da PDDE;
* _Unit Commitment_ hidráulico e diferentes estratégias de decomposição no curtíssimo prazo;
* Confiabilidade: Na ocorrência de uma falha na hora da execução do modeo, uma pilha de exceções indicará todos os métodos e funções que foram chamadas durante o evento;
* Pode ser executado em Windows e Linux. Em relação aos _solvers_, podem ser utilizados o CLP (utilizado nos modelos oficiais) e o Gurobi;
* Representação individualizada das hidrelétricas já na etapa de médio prazo. Afluência por reservatório equivalente ou por usina e função de produção hidrelétrica modelada por funções lineares por partes ou produtibilidade constante;
---------------------------------------------------------------------------------------------------------------------------------------------------------



