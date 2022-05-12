# Execução de Estudos

Com os dados de entrada no formato do SPTcpp, a execução de um estudo é feita de maneira simples. Lembrando que o diretório com os dados deve ser nomeado DadosEntrada**NOME**. 

O procedimento é realizado no Windows, mas os passos são semelhantes no Linux.

**1.** A partir do diretório raíz, chamar o MPIEXEC, o executável do SPTcpp e passar os seguintes argumentos:

  ```
    $ mpiexec.exe -n X SPTWIN_app.exe -nick NOME
  ```  
> O argumento que acompanha -n **X** é o número de processos que o usuário deseja utilizar para realizar a execução do problema. No caso de um problema determinístico, esse número deve ser 1.

> O argumento que acompanha -nick **NOME** é o nome do estudo em questão.


## Otimização e Simulação
Em relação à execução do estudo, o SPTcpp possibilita ao usuário escolher entre as opções:
* Apenas otimização (otimizacao)
* Otimização e simulação (otimizacao_e_simulacao)
* Apenas simulação (simulacao)

A escolha é feita se alterando o atributo _tipo_estudo_ do arquivo **DADOS_AttComumOperacional.csv**, devendo passar o dado indicado acima entre parênteses.

> Na verdade, muitas parametrizações do estudo são feitas alterando-se atributos do arquivo **DADOS_AttComumOperacional.csv**.

No caso de simulação o usuário deve informar o diretório dos cortes no atributo _diretorio_importacao_cortes_. Entretanto, o usuário também pode importar cortes quando fazer a otimização do problema.

Em uma execução em cadeia de cada um dos modelos, o usuário pode fazer o acoplamento entre eles acoplando os cortes gerados e inserir o diretório no atributo _diretorio_importacao_pos_estudo_


## Parametrizações do Estudo
O usuário tem liberdade para alterar vários atributos relacionados à otimização/simulação do problema, todas elas no arquivo **DADOS_AttComumOperacional.csv**. Alguns atributos que o usuário pode escolher são:
* A escolha do _solver_, feita no atributo _tipo_solver_ (gurobi ou clp). Bem como suas tolerâncias de otimalidade e viabilidade (_tolerancia_otimalidade_ e _tolerancia_viabilidade_);
* Número máximo de iterações, feita no atributo _numero_maximo_iteracoes_;
* Diversas _flags_, como imprimir os problemas de otimização de cada iteração e estágio (_imprimir_solver_), imprimir os cortes de cada iteração (imprimir_corte_por_iteracao), remover cortes dominados (_remover_cortes_dominados_), entre outros.
  
#Janela de Execução
Ao se 
A cade iteração feita na otimização de um problema, é exibido na janela de execução o Zinf, Zsup, 

## Gerando Novo Processo Estocástico MP