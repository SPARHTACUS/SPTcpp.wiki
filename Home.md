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

## Objetivos

O modelo SPARHTACUS busca representar de forma mais realista o sistema energético e elétrico, assim como suas dinâmicas. 

O modelo utiliza métodos de eficiência computacional como a paralelização assíncrona, técnicas de redução de cenários baseada na distância aninhada e outras abordagens para reduzir o número de variáveis de estado. Todo ganho em eficiência computacional é revertido na melhora da modelagem dos componentes do problema. Estratégias alternativas de solução também são consideradas.

Um grande ganho do modelo é na representação das hidrelétricas, que são individualizadas já na etapa de médio prazo.

Todos os arquivos do modelo SPT tem a extensão .csv e podem ser **facilmente acessados e alterados**.

Com base nos modelos oficiais, são mostradas as contribuições de cada submodelo do SPT:

**Médio Prazo**
  * Representar a operação usinas hidrelétricas de forma individualizada, assim como sua afluência, função de produção hidrelétrica como linear por partes ou produtibilidade constante.

  * Propostas para evitar afluências negativas.


**Curto Prazo**
  * Melhorar a discretização do modelo na primeira semana, tornando-a horária. Além disso, utilizar patamares de carga sequencias e detalhar as restrições hidráulicas e termelétricas.
  * Incluir a incerteza das afluências à partir da segunda semana. O modelo não possui etapa mensal.


**Programação Diária**

**Programação Diária - não linear**
  * Analisar o impacto das não linearidades no problema diário, como a modelagem da rede AC //x// DC e a função de produção não linear //x// linear por partes. 




---------------------------------------------------------------------------------------------------------------------------------------------------------

## Pilares de Desenvolvimento 

**Transparência** - O usuário tem acesso à todos os dados que estão sendo inseridos na formulação do problema. Além disso, é possível imprimir todas as equações utilizadas pelo modelo.


**Confiabilidade** - O modelo foi desenvolvido de maneira a minimizar paradas sem explicações. Na ocorrência de uma falha, uma pilha de exceções indicará todos os métodos e funções que foram chamadas durante o evento. 


**Escalabilidade Metodológica** - A ideia é que o SPARHTACUS possa utilizar diferentes //solvers// para resolução do problema. Atualmente, pode ser utilizado o //solver// gratuito CLP, que é o utilizado nos modelos oficiais, e o Gurobi. (Simplex na programação diária - futuramente)


**Eficiência** - O modelo utiliza o processamento paralelo, que é basicamente a utilização de várias unidades de processamento (CPUs) para realizar trabalhos computacionais. Além disso, pode ser executado tanto em Windows quanto em Linux, dando liberdade de escolha ao usuário




