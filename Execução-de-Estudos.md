# Execução de Estudos

Com os dados de entrada no formato do SPTcpp, a execução de um estudo é feita de maneira simples. 

O procedimento de execução de um estudo é realizado no Windows, mas os passos são análogos no Linux.

**1.** O diretório com os dados do estudo é _DadosEntrada_**Nick**.

**2.** A partir do diretório raíz, chamar o MPI apontando para o executável do SPTcpp e passar os seguintes argumentos:

  ```
    mpiexec.exe -n X SPTWIN.exe -nick NICK
  ```  
ou em Linux:
  ```
    mpirun -np X ./SPTLNX -nick NICK
  ```  


> O valor *X* que acompanha o argumento `-n` é o número de processos paralelos na resolução do problema. No caso de um problema determinístico, qualquer valor acima de 1 não surtirá efeito na resolução do problema.

> O valor **NICK** que acompanha o argumento `-nick` é o apelido do estudo.


***


## Otimização e Simulação
Em relação ao tipo de execução, o SPTcpp possibilita ao usuário escolher entre:
* Apenas otimização (otimizacao)
* Otimização e simulação (otimizacao_e_simulacao)
* Apenas simulação (simulacao)

**Otimização** implica na execução do método de resolução a fim de se obter as políticas de operação, ou cortes da função de custo futuro, para o horizonte em decomposição. Ao final do processo, haverá um conjunto de cortes para cada estágio.

**Simulação** é a operação ótima do sistema guiada por políticas de operação. A simulação é um processo mais rápido que a otimização e é onde se tende a extrair os resultados das decisões do modelo como: geração, preço, volumes, déficit.

A escolha é feita se alterando o atributo _tipo_estudo_ do arquivo **DADOS_AttComumOperacional.csv**, devendo ser passado o dado indicado acima entre parênteses.

> Na verdade, muitas parametrizações do estudo são feitas alterando-se atributos do arquivo **DADOS_AttComumOperacional.csv**.

No caso de simulação o usuário deve informar o diretório dos cortes no atributo _diretorio_importacao_cortes_ de **DADOS_AttComumOperacional.csv**. O usuário também pode importar cortes na otimização do problema, muito útil em caso de retomada do programa após um desligamento não programado, por exemplo.

Em uma execução em cadeia das etapas de planejamento, o usuário pode fazer o acoplamento entre elas apontando o diretório de cortes gerados pela etapa seguinte no atributo _diretorio_importacao_pos_estudo_ de **DADOS_AttComumOperacional.csv**.


***

## Parametrizações do Estudo
O usuário tem liberdade para alterar vários atributos relacionados à otimização/simulação do problema, todas elas no arquivo **DADOS_AttComumOperacional.csv**. Alguns atributos que o usuário pode escolher são:
* A escolha do _solver_, feita no atributo _tipo_solver_ (gurobi ou clp). Bem como suas tolerâncias de otimalidade e viabilidade (_tolerancia_otimalidade_ e _tolerancia_viabilidade_);
* Número máximo de iterações, feita no atributo _numero_maximo_iteracoes_;
* Diversas _flags_, como imprimir os problemas de otimização de cada iteração e estágio (_imprimir_solver_), imprimir os cortes de cada iteração (imprimir_corte_por_iteracao), remover cortes dominados (_remover_cortes_dominados_), entre outros.
 
O programa determina automaticamente os cenários a serem visitados por iteração do algoritmo de resolução com base no número total de cenários (atributo _numero_cenarios_) e número máximo de iterações (atributo _numero_maximo_iteracoes_). Ex.: Para _numero_cenarios_ = 9000 cenários a serem visitados pelo algoritmo ao longo do processo iterativo e _numero_maximo_iteracoes_ = 45 iterações, o programa visitará 200 dos 9000 cenários a cada etapa _forward_ (e _backward_) sendo: cenários 1 a 200 na iteração 1, 201 a 400 na iteração 2, ..., até 8801 a 9000 na iteração 45. Caso os 9000 cenários do processo estocástico sejam distintos (o que por padrão é verdade para a geração de cenários do SPARHTACUS), esse processamento de distintos cenários (distintas amostras) por iteração também é conhecido como "resampling". 

> Caso o atributo _visitar_todos_cenarios_por_iteracao_ = sim, todos os 9000 cenários do exemplo acima seriam visitados a cada iteração.

***

## Janela de Execução
Ao se executar o modelo SPTcpp, o andamento da execução é mostrado na tela.

* Ao se realizar a otimização de um estudo, o primeiro procedimento que o modelo faz é montar o modelo de otimização;
* Se o usuário atribuiu a iteração inicial como 0, o modelo faz uma simulação inicial (apenas etapa _forward_) com todos os cenários. A partir da iteração 1 o programa realiza as iterações com _forward_ e _backward_;
* Ao final de cada iteração, é impresso na tela o tempo médio do solver no forward e backward, o custo superior e inferior, brecha de otimalidade, o tempo da iteração, o tempo total de otimização e os tempos médios do solver nas etapas _forward_ e _backward_;
* Se o tipo de estudo for otimização e simulação, ao terminar as iterações no processo de otimização, o modelo importa os cortes automaticamente e faz a simulação do modelo. Resultados de tempo e custos são exibidos;
* Ao final da execução, o tempo total de otimização e de execução é mostrado e o modelo é encerrado.

Abaixo é mostrado um exemplo de execução completa do modelo, com otimização e simulação.

<img width="1368" height="1381" alt="exec_1" src="https://github.com/user-attachments/assets/4b21508d-c0e3-4675-9b39-5e02d6ad0191" />
Formulação do modelo e simulação inicial (iteração 0).


<img width="951" height="1215" alt="exec_2" src="https://github.com/user-attachments/assets/e2bd5e03-96f7-4eeb-b17b-b57e27f8a893" />
Iterações 1 e 2.


<img width="948" height="793" alt="exec_3" src="https://github.com/user-attachments/assets/cfd2c308-72ec-446c-a8c9-5777470eb8db" />
Iteração final com impressão de resultados.


***

# Gerando Novo Processo Estocástico

O modelo SPTcpp permite ao usuário uma alta flexibilidade na criação processos estocásticos hidrológicos no âmbito do médio prazo. Alguns pontos interessantes são:
* Realização por bacia ou por usina hidrelétrica;
* O tamanho do espaço amostral é definido pelo número de aberturas por estágio, o qual é customizável;
* Escolha de diferentes sementes tanto no sorteio da realização quanto nos cenários de afluências sorteados;
* Escolha da ordem máxima de correlação; entre outros.

É interessante notar que o processo estocástico hidrológico é um dado de entrada do programa. Isso possibilita que processos estocásticos gerados a partir de outros ambientes (Matlab, R, Python e etc.) venham a funcionar no SPT, desde que os dados sejam dispostos conforme os arquivos do diretório ProcessoEstocasticoHidrologico\. Metodologicamente falando, um processo estocástico para geração de série temporal é compatível com o SPTcpp quando possui **dependência temporal linear** (coeficiente linear de autocorrelação) e **resíduos aleatórios de amostra comum** (propriedade da árvore de cenário) **gerados de maneira independente no tempo** (o sorteio do presente não possui relação com o passado).

> Importante: Em caso de um estudo do tipo _otimizacao_e_simulacao_ ou _simulacao_, a simulação da operação ocorrerá nos cenários do processo estocástico informado. Caso se deseje realizar uma simulação em cenários out-of-sample (que basicamente podem ser diferentes dos cenários da otimização, geralmente providos de uma amostra maior do espaço amostral) uma nova chamada do programa deverá ser feita com o processo estocástico desejado.

A seguir é apresentado um exemplo prático de como se parametrizar um novo processo estocástico.

## Exemplo de Médio Prazo (MP)
Com os dados de entrada no padrão SPT, o usuário deve adicionar dois arquivos extras no diretório DadosEntradaNICK:
*  HIDRELETRICA_AFLUENCIA_NATURAL_HISTORICO_AttVetorPremissa_PorPeriodo
*  HIDRELETRICA_AFLUENCIA_NATURAL_TENDENCIA_AttVetorPremissa_PorPeriodo

> Esses arquivos podem ser obtidos na conversão de um deck do Newave ou do Decomp. 
> Ao se converter um deck do NW, os arquivos estarão no diretório DadosEntrada/Otimizacao/AtributosPremissasNEWAVE juntamente com os outros arquivos Premissa. No caso do DC, esses dados estarão no diretório DadosSaida/Otimizacao/AcoplamentoPosEstudo. Entretanto, as mesmas usinas devem ser instanciadas no MP e no CP, através da [Pré-configuração](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#pr%C3%A9-configura%C3%A7%C3%A3o)  

Neste exemplo simples, deseja-se criar um processo estocástico com 5 períodos e 5 aberturas por período, sendo cada período do processo estocástico idêntico ao período estágio. Dessa estrutura, serão sorteados **100 cenários** a serem percorridos pelo algoritmo **ao longo de 5 iterações** (nesse caso, 20 cenários _forward_ por iteração). Além disso, a vazão afluente do processo estocástico será gerada por bacia hidrográfica (Variável Aleatória) e decomposta em afluência incremental (Variável Aleatória Interna) para cada hidrelétrica do sistema. Para parametrizar este processo estocástico, o usuário deve:
* No arquivo **DADOS_AttComumOperacional**:
  * Alterar o _estagio_final_ para _5_
  * Alterar o _numero_cenarios_ para _100_
  * Alterar os atributos relacionados às sementes dos sorteios (opcional)
  * Definir o atributo _tipo_processo_estocastico_geracao_cenario_hidrologico_ como _hidrologico_bacia_. Como pode-se observar nos arquivos _HIDRELETRICA_AttComumOperacional_ (atributo _bacia_) e _BACIA_HIDROGRAFICA_AttComumOperacional_ são pré-definidas algumas bacias hidrográficas;
  * Caso se deseje gerar um processo estocástico não autoregressivo (ou seja, sem autocorrelação temporal) o valor 0 deve ser atribuído ao atributo  _ordem_maxima_auto_correlacao_geracao_cenario_hidrologico_.
* No arquivo **DADOS_AttVetorOperacional_PorIdEstagio**:
  * Alterar o atributo _numero_aberturas_ para 5 em cada um dos estágios. O número de aberturas irá definir o tamanho da amostra do espaço amostral para aquele período. Por padrão, o modelo SPTcpp gera diferentes amostras por período. Caso o usuário prefira manter a mesma amostra para cada período, basta editar o arquivo de resíduos do processo estocástico. 


Por último o usuário deve executar o modelo SPTcpp no modo [_execução_](https://github.com/SPARHTACUS/SPTcpp/wiki/Execu%C3%A7%C3%A3o-de-Estudos#execu%C3%A7%C3%A3o-de-estudos). Ao se executar o modelo, ele irá gerar o processo estocástico e iniciar a otimização do problema. Os arquivos deste processo estocástico gerado estarão no diretório _DadosEntrada/Otimizacao/AtributosOperacionaisSPT/ProcessoEstocasticoHidrologico_. 

Devido à quantidade de informação associada aos cenários hidrológicos de estudos plurianuais, os arquivos a serem lidos pelo programa fornecem apenas as informações fundamentais para a construção dos cenários hidrológicos. Entretanto, existem algumas maneiras do usuário informar ao programa que compute e exiba a informação completa dos cenários hidrológicos. Para isso no arquivo **DADOS_AttComumOperacional**:
* Ao gerar um novo processo estocástico:
  * Definir/adicionar o atributo _imprimir_geracao_cenario_hidrologico_ como _1_. Desse modo, todas as informações (além das fundamentais) sobre a geração dos cenários do processo estocástico será exibida em DadosEntrada/Otimizacao/AtributosPremissasSPT/ProcessoEstocasticoHidrologico.
* Execução com processo estocástico já estabelecido:
  * Definir/adicionar o atributo _imprimir_exportacao_pos_estudo_ como _1_. Nesse caso, todos os cenários hidrológicos **(cuidado, arquivos gigantes!)** serão impressos no diretório definido em _diretorio_importacao_pos_estudo_.
  * Definir/adicionar o atributo _imprimir_cenario_hidrologico_pre_otimizacao_ como _1_. Com isso o programa irá imprimir, iterativamente, os cenários visitados pelo algoritmo. 


> Para utilizar este mesmo processo estocástico em um outro problema, basta inserir o diretório ProcessoEstocasticoHidrologico dentro do diretório _DadosEntrada_ do problema de interesse. Entretanto, os parâmetros de solução do problema, como o atributo _numero_cenarios_, devem ser compatíveis com o número de cenários da árvore de cenários, caso contrário o modelo irá gerar (instanciar) um novo processo estocástico.

***

# Acoplamento entre as Etapas de Planejamento

O SPTcpp possibilita dois tipos de acoplamento entre diferentes etapas de planejamento: estático e dinâmico. O primeiro deles segue o procedimento que atualmente é feito no setor: roda um problema de horizonte maior e acopla os cortes gerados com um problema de horizonte menor. O acoplamento dinâmico atualiza as funções de custo futuro e estados de maneira iterativa entre as diferentes etapas. 

A seguir é demonstrado como realizar o acoplamento estático entre as etapas de médio (horizonte do Newave) e curto prazo (horizonte do Decomp), sendo análogo para acoplamentos de outras etapas. Supondo decks de MP e CP com início em janeiro:

1. É necessário ter o acoplamento temporal entre as informações, portanto, os cortes do MP referentes ao período seguinte ao último período de otimização do CP devem ser utilizados, neste caso os cortes do mês de março;
2. O nome dos arquivos de corte deve ser alterado, suprimindo o prefixo "IdEstagio_X_". A imagem abaixo mostra como fica o diretório de cortes:

![image](https://user-images.githubusercontent.com/72265173/172939715-069dd2b1-4b1b-453d-aeb0-714204df0b86.png)

3. Em posse dos arquivos ajustados, inserir o endereço do diretório no atributo _diretorio_importacao_pos_estudo_ do arquivo **DADOS_AttComumOperacional**.

***
# Simulação de um Estudo

Após realizar a otimização de um estudo, as políticas operativas (cortes) obtidas estarão no diretório DadosSaida/Otimizacao/IdIteracao**X**/Backward (Onde **X** é a última iteração). Se a realização da variável aleatória (afluência) for por bacia, na última iteração o modelo irá fornecer políticas por bacia e também discretizadas por usina hidrelétrica. Desta forma, ao se realizar simulações com esta política operativa obtida, o usuário pode gerar afluências tanto por bacia quanto por UHE.

Em posse do diretório de cortes o usuário pode realizar diversas simulações em diferentes cenários de afluência.  Neste exemplo, deseja-se simular as políticas operativas obtidas em 2000 cenários de afluência _out-of-sample_. Estes cenários serão sorteados de uma árvore com 2000 aberturas por estágio. Para isso, os seguintes passos devem ser seguidos:

**DADOS_AttComumOperacional**
* Alterar o _tipo_estudo_ para _simulacao_;
* Colocar o diretório com os cortes no atributo _diretorio_importacao_cortes_;
* Alterar o _numero_cenarios_ para _2000_;
* Definir o atributo _tipo_processo_estocastico_hidrologico_ como desejado;
* Deve-se alterar as sementes de criação da árvore de cenários através dos atributos _semente_espaco_amostral_geracao_cenario_hidrologico_ e _semente_geracao_cenario_hidrologico_.

**DADOS_AttVetorOperacional_PorIdEstagio** 
* Alterar o atributo _numero_aberturas_ para 2000 em cada período.

Ao se executar o modelo, um novo processo estocástico será criado e a simulação será realizada em sequencia. Os arquivos resultantes da simulação estarão no diretório _DadosSaida/Simulacao/Resultados/geral_. Todas as variáveis de decisão são impressas, cada uma em seu respectivo diretório, conforme:

<img width="1842" height="1039" alt="saida" src="https://github.com/user-attachments/assets/00b568ce-2479-4e31-acd7-f000553d96f8" />

Cada diretório possui um arquivo do tipo '.csv'. Estes arquivos são facilmente lidos e podem ser plotados com pouco esforço. A seguir é mostrado o arquivo **VarDecisaoPHDISP_IdEstagio_Periodo_IdPatamarCarga_IdHidreletrica**, ao qual mostra o despacho das hidrelétricas por patamar de carga e por período.

<img width="1566" height="302" alt="phdisp" src="https://github.com/user-attachments/assets/ea83452d-6c8b-41ca-bf3d-506882fc756b" />


***

# Impressão de Resultados e Subproblemas de Programação Matemática

O SPTcpp foi concebido de maneira a ser completamente "auditável" em relação à formulação e resultados dos subproblemas de programação matemática. Inclusive, nesse contexto, pode-se dizer que há certo comprometimento de performance computacional do programa em detrimento à transparência dada ao processo de resolução. Isso porque os problemas de otimização são formulados de maneira extensa, com dois objetivos:
* A visualização direta dos valores dos atributos operacionais na formulação do problema (sem pré-processamento de informações após a leitura dos arquivos);
* A impressão com resultados oriundos diretamente dos resolvedores do problema (sem pós-processamento de informações após a obtenção dos resultados dos resolvedores). Conforme ilustrado na figura anterior, perceba que o nome dos diretórios e arquivos das variáveis é idêntico ao nome utilizado na formulação do problema.

Em uma execução de validação de resultados:
* Para imprimir a formulação geral dos resolvedores de programação matemática durante a execução do programa, no arquivo **DADOS_AttComumOperacional.csv** o atributo _imprimir_solver_ deve receber _sim_.
* Para imprimir as variáveis de decisão dos resolvedores de programação matemática durante a execução do programa, no arquivo **DADOS_AttComumOperacional.csv** o atributo _imprimir_variavel_decisao_por_estagio_por_cenario_ deve receber _sim_ para impressão dos resultados da etapa _forward_ e o atributo _imprimir_variavel_decisao_por_estagio_por_cenario_ deve receber _sim_ para impressão dos resultados da etapa _backward_.
* Para imprimir as restrições dos resolvedores de programação matemática durante a execução do programa, no arquivo **DADOS_AttComumOperacional.csv** o atributo _imprimir_restricao_por_estagio_por_cenario_ deve receber _sim_ para impressão dos resultados da etapa _forward_ e o atributo _imprimir_restricao_por_estagio_por_cenario_ deve receber _sim_ para impressão dos resultados da etapa _backward_.


> Dependendo do número de cenários, aberturas e estágios do problema, a impressão da formulação e de todos os resultados dos resolvedores de programação matemática pode consumir um gigantesco espaço em disco.

Outros atributos também podem ser ativados para um maior detalhamento da resolução do problema, como: _imprimir_estado_por_iteracao_, _imprimir_corte_por_iteracao_ e _imprimir_selecao_corte_por_iteracao_ (no caso da utilização de seleção de cortes).

Para auxiliar na identificação das variáveis e restrições do modelo, o seguinte glossário pode ser consultado:

[Glossario_SPTv2.5.docx](https://github.com/user-attachments/files/22804077/Glossario_SPTv2.5.docx)
