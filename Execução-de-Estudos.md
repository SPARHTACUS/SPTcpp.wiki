# Execução de Estudos

Com os dados de entrada no formato do SPTcpp, a execução de um estudo é feita de maneira simples. Lembrando que o diretório com os dados deve ser nomeado DadosEntrada**NOME**. 

O procedimento é realizado no Windows, mas os passos são semelhantes no Linux.

**1.** A partir do diretório raíz, chamar o MPIEXEC, o executável do SPTcpp e passar os seguintes argumentos:

  ```
    $ mpiexec.exe -n X SPTWIN_app.exe -nick NOME
  ```  
> O argumento que acompanha -n **X** é o número de processos que o usuário deseja utilizar para realizar a otimização do problema.

> O argumento que acompanha -nick **NOME** é o nome do estudo em questão.


## Otimização e Simulação
Em relação à execução do estudo, o SPTcpp possibilita ao usuário escolher entre as opções:
* Apenas otimização (otimizacao)
* Otimização e simulação (otimizacao_e_simulacao)
* Apenas simulação (simulacao)

A escolha é feita se alterando o atributo _tipo_estudo_ do arquivo **DADOS_AttComumOperacional.csv**, devendo passar o dado indicado acima entre parênteses.

> Na verdade, muitas parametrizações do estudo são feitas alterando-se atributos do arquivo **DADOS_AttComumOperacional.csv**.

No caso de Simulação o usuário deve informar o diretório com o arquivo de cortes no atributo _diretorio_importacao_cortes_


## Parametrizações do Estudo
O usuário tem liberdade para alterar vários atributos relacionados à otimização do problema, por exemplo:
* A escolha do _solver_; 
* Número de iterações; 
*tolerância de otimalidade e viabilidades

  

## Gerando Novo Processo Estocástico MP