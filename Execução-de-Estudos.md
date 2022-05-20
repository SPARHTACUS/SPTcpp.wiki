# Execução de Estudos

Com os dados de entrada no formato do SPTcpp, a execução de um estudo é feita de maneira simples. O diretório com os dados do estudo deve ser nomeado como DadosEntrada**NOME**. 

> É indicado ao usuário adicionar um diretório contendo o executável do SPTcpp como um path nas variáveis de ambiente, para facilitar na hora de chamá-lo.

O procedimento de execução de um estudo é realizado no Windows, mas os passos são semelhantes no Linux.

**1.** A partir do diretório raíz, chamar o MPIEXEC, o executável do SPTcpp e passar os seguintes argumentos:

  ```
    $ mpiexec.exe -n X SPTWIN_app.exe -nick NOME
  ```  
> O argumento que acompanha -n **X** é o número de processos que o usuário deseja utilizar para realizar a execução do problema. No caso de um problema determinístico, esse número deve ser 1.

> O argumento que acompanha -nick **NOME** é o nome do estudo em questão.


***


## Otimização, Simulação e Cortes
Em relação à execução do estudo, o SPTcpp possibilita ao usuário escolher entre as opções:
* Apenas otimização (otimizacao)
* Otimização e simulação (otimizacao_e_simulacao)
* Apenas simulação (simulacao)

A escolha é feita se alterando o atributo _tipo_estudo_ do arquivo **DADOS_AttComumOperacional.csv**, devendo passar o dado indicado acima entre parênteses.

> Na verdade, muitas parametrizações do estudo são feitas alterando-se atributos do arquivo **DADOS_AttComumOperacional.csv**.

No caso de simulação o usuário deve informar o diretório dos cortes no atributo _diretorio_importacao_cortes_. O usuário também pode importar cortes quando fazer a otimização do problema.

Em uma execução em cadeia de cada um dos modelos, o usuário pode fazer o acoplamento entre eles acoplando os cortes gerados e inserir o diretório no atributo _diretorio_importacao_pos_estudo_


***

## Parametrizações do Estudo
O usuário tem liberdade para alterar vários atributos relacionados à otimização/simulação do problema, todas elas no arquivo **DADOS_AttComumOperacional.csv**. Alguns atributos que o usuário pode escolher são:
* A escolha do _solver_, feita no atributo _tipo_solver_ (gurobi ou clp). Bem como suas tolerâncias de otimalidade e viabilidade (_tolerancia_otimalidade_ e _tolerancia_viabilidade_);
* Número máximo de iterações, feita no atributo _numero_maximo_iteracoes_;
* Diversas _flags_, como imprimir os problemas de otimização de cada iteração e estágio (_imprimir_solver_), imprimir os cortes de cada iteração (imprimir_corte_por_iteracao), remover cortes dominados (_remover_cortes_dominados_), entre outros.
 

***

## Janela de Execução
Ao se executar o modelo SPTcpp, o andamento da execução é mostrado na tela.

* Ao se realizar a otimização de um estudo, o primeiro procedimento que o modelo faz é montar o modelo de otimização;
* Se o usuário setou a iteração inicial como 0, o modelo faz uma simulação inicial e posteriormente começa as iterações;
* Ao final de cada iteração, é impresso na tela o tempo médio do solver no forward e backward, o custo superior e inferior, brecha de otimalidade e o tempo da iteração e o tempo total de otimização;
* Se o tipo de estudo for otimização e simulação, ao terminar as iterações no processo de otimização, o modelo importa os cortes automaticamente e faz a simulação do modelo. Resultados de tempo e custos são exibidos;
* Ao final da execução, o tempo total de otimização e de execução é mostrado e o modelo é encerrado.

Abaixo é mostrado um exemplo de execução completa do modelo, com otimização e simulação.
![janela_execucao](https://user-images.githubusercontent.com/72265173/168292822-3d3c466d-5962-4e52-82b6-8c0c7bca214f.png)


***

## Gerando Novo Processo Estocástico MP

O modelo SPTcpp permite ao usuário uma alta flexibilidade na criação de árvores de cenários no âmbito do médio prazo. Alguns pontos interessantes são:
* Realização por bacia ou por usina hidrelétrica;
* O número de aberturas por estágio é customizável;
* Escolha de diferentes sementes tanto no sorteio da realização quanto nos cenários de afluências sorteados;
* Escolha da ordem máxima de correlação; entre outros.


A seguir é apresentado um exemplo prático de como se parametrizar um novo processo estocástico.

### Exemplo
Com os dados de entrada no padrão SPT, o usuário deve adicionar dois arquivos extras no diretório DadosEntrada, 
*  HIDRELETRICA_AFLUENCIA_AttMatrizPremissa_PorCenarioPorPeriodo
*  HIDRELETRICA_AFLUENCIA_AttVetorPremissa_PorPeriodo 

> Esses arquivos são criados ao se converter um deck do Newave ou do Decomp. 
> Ao se converter um deck do NW, os arquivos estarão no diretório DadosEntrada\Otimizacao\AtributosPremissasNEWAVE juntamente com os outros arquivos Premissa. No caso do DC, esses dados estarão no diretório DadosSaida\Otimizacao\AcoplamentoPosEstudo. Entretanto, dados adicionais de vazão devem ter sido utilizados no momento da conversão do deck oficial através do diretório de [DadosAdicionais](https://github.com/SPARHTACUS/SPTcpp/wiki/Convers%C3%A3o-dos-Decks-Oficiais#dados-adicionais).