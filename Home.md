=======Sobre o SPARHTACUS=======

O SPARHTACUS II (**S**tochastic **P**rogramming **A**lgorithm fo**R** **H**ydro**T**ermal **A**llocation via **CU**ts and **S**ampling) é um projeto de P&D ANEEL (PD-07427-0318/2018) desenvolvido pela Norus Energy e pelo LABPLAN/UFSC, sendo financiado pela Norte Energia S.A. Este  projeto é a continuação do SPARHTACUS I desenvolvido anteriormente pelo LABPLAN e Plan4 Engenharia.

O SPARHTACUS II tem como objetivo desenvolver um modelo estocástico de políticas semanais que calcula o despacho horário do Sistema Interligado Nacional. O SPARHTACUS (SPT) será um modelo computacional de alto desempenho e grande porte de programação estocástica multiestágio linear inteira-mista, em que decisões eletro-energéticas são tomadas ao se tratar todas as etapas de planejamento, incluindo a programação diária de maneira integrada. O projeto é focado em buscar um maior alinhamento entre os resultados computacionais e a operação real do sistema elétrico. Para isso, a representação do sistema e suas dinâmicas como um todo são mais realistas. A operação das hidrelétricas, por exemplo, é representadaa de maneira individualizada.


Adicionalmente, propõe-se implementar um simulador não-linear que avalie as decisões obtidas na etapa da programação diária da operação, com o objetivo de observar as consequências operativas de tais decisões em função da realidade das usinas do SIN.

Este documento serve como manual do usuário, onde será apresentado como utilizar modelo SPARHTACUS.  
-------------------------------------------------------------------------------------------------------------------

=====Visão Geral do Modelo=====

O SPARHTACUS emprega técnicas avançadas de otimização para encontrar o despacho hidrotérmico que minimiza o valor esperado do custo de operação ao longo do período de planejamento. O custo de marginal de operação (CMO) é uma informação do resultado e serve como base para o cálculo do preço líquido de diferenças (PLD). Atualmente no Brasil quem calcula o despacho hidrotérmico é o Operador Nacional do Sistema (ONS), que para isso usa os programas NEWAVE, DECOMP e DESSEM. 


O SPARHTACUS engloba o médio prazo, curto prazo e programação diária sendo composto por quatro módulos (submodelos). Cada submodelo é responsável por uma etapa da cadeia de planejamento, com exceção do modelo 1b que é uma versão não linear da programação diária. O modelo 1b tem como objetivo verificar se as decisões tomadas pelo modelo linear são viáveis operacionalmente. 

Os submodelos podem ser executados em cadeia, como fazer o Operador Nacional do Sistema (ONS) ou de maneira integrada. 

{{ :produtos:sparhtacus:modelos.png?600 |}}