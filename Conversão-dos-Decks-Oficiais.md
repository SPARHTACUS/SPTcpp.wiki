# Conversão dos Decks Oficiais

Caso o usuário utilize os DECKs oficiais, é necessário se realizar a conversão dos dados para que possam ser executados pelo modelo SPARHTACUS II. Os DECKs do NEWAVE, DECOMP e DESSEM podem ser baixados diretamente do [site da CCEE](https://www.ccee.org.br/acervo-ccee?periodo=365&fc=39789%2C39792) ou no [portal SINTEGRE](https://sintegre.ons.org.br) que também possui os decks dos modelos energéticos.

Os procedimentos realizados a seguir foram todos feitos no Windows, mas a mesma lógica se aplica ao se trabalhar no Linux.

O método para se realizar a conversão dos dados de qualquer etapa de planejamento é análogo. Na conversão dos dados de médio prazo serão mostradas algumas questões em detalhe, que são similares na conversão de dados de qualquer etapa.

É indicado ao usuário adicionar um diretório contendo o executável do SPARHTACUS II como um _path_ nas variáveis de ambiente, para facilitar na hora de chamá-lo.


## Médio Prazo
Para realizar a conversão do DECK do Newave, os seguintes passos devem ser seguidos:

1. Criar um diretório que contenha um diretório com os arquivos do DECK do NEWAVE e um script .bat que serve para chamar o modelo. Se preferir, o usuário pode chamar o modelo diretamente do _prompt_ de comando;
2. Renomear o diretório contendo o DECK para “DadosEntradaNEWAVE” (não é case sensitive);
3. Dentro do script, chamar o executável e o argumentos -nick **NOME** -deck NW -stop 1. Caso se opte por executar o deck em seguida, alterar para -stop 0.
4. Por fim, dar dois cliques no arquivo de script para executá-lo. 

> O **NOME** é o nome a ser adicionado à "DadosEntrada" para compor o diretório de referência. Por exemplo, ao se repassar “-nick MP” o modelo estará referenciado ao diretório de entrada “DadosEntradaMP”. Caso nenhum argumento seja repassado, o diretório de estrada a ser referenciado é “DadosEntrada”. Além de mudar a referência dos dados de entrada, uso de “-nick NOME” também implica que o diretório “DadosSaidaNOME” seja criado com os arquivos de saída do modelo. Caso o argumento não seja utilizado, o diretório padrão a ser criado para os dados de saída é “DadosSaida”.
 
A imagem abaixo mostra no detalhe o script .bat:

![script](https://user-images.githubusercontent.com/72265173/167718905-65457948-0bc0-41ec-85a2-34154acf58b5.PNG)

Se o método para execução do .bat foi o duplo clique, a janela de conversão fechará automaticamente ao se encerrar a execução do modelo e o status final da conversão pode ser visto no arquivo status.txt. Se for chamado via _prompt_, a janela de execução permanece aberta. De qualquer forma, ao se executar o modelo é mostrado o andamento da conversão, ao qual vai sendo atualizado atualizado. 

![prompt_conversao](https://user-images.githubusercontent.com/72265173/167722781-ef89c13a-5cf6-41ae-85fe-cc5ec3bc8563.PNG)

Na etapa de MP o modelo SPARHTACUS II gera uma árvore de cenários com 20 aberturas por estágio (por padrão). Entretanto um novo [processo estocástico](https://github.com/SPARHTACUS/SPTcpp/wiki/Execu%C3%A7%C3%B5es#gerando-novo-processo-estoc%C3%A1stico-mp), com diferentes parametrizações, pode ser instanciado na hora de executar um estudo. Caso o usuário não tenha interesse em gerar uma nova árvore de cenários, a janela de execução pode ser fechada no instante que aparecer a mensagem de instanciamento de novo processo estocástico.

Os dados de entrada do médio prazo no formato SPT são adicionados no mesmo diretório raíz em uma pasta chamada “DadosEntradaMP”. A imagem abaixo ilustra como fica o diretório ao final destes 4 passos.

![dados_pos_conv](https://user-images.githubusercontent.com/72265173/167721263-4474f57e-82ef-4070-94bd-bc70dbc6c776.PNG)


Como é visto na imagem acima, o arquivo SPTMP_STATUS.txt é criado. Ele pode apresentar três tipos de mensagem, informando o status da execução do modelo, neste caso, a conversão de dados. Caso o modelo finalizar com exceção, ele apresentará uma pilha de exceções permitindo uma maior clareza do motivo do erro.

![status](https://user-images.githubusercontent.com/72265173/167721414-6f57dc5b-4944-44ab-aa96-803e59382f00.png)

Dentro do diretório "DadosEntrada" estão dispostos todos os arquivos do tipo Operacional, que entram diretamente na formulação do modelo, além de dois diretórios, um contendo o processo estocástico (se foi gerado) e o outro com os arquivos do tipo Premissa utilizados para gerar os arquivos operacionais e o próprio processo estocástico.

## Curto Prazo
A conversão de dados do DECOMP possui um procedimento similar à conversão do NEWAVE, porém alguns pontos devem ser ressaltados. Assim, de maneira geral o procedimento a ser realizado é o seguinte: 
1. Criar um diretório que contenha uma pasta com o DECK do DECOMP referente à semana em estudo chamada de "DadosEntradaDECOMP" e um script .dat.
2. São necessários dois arquivos adicionais obrigatórios: patamar.dat (retirado de qualquer deck do NEWAVE do mesmo ano) e CadUsH.csv. Para obter este último, é necessário baixar o executável **hydroedit.exe**, disponibilizado pela [CCEE](https://www.ccee.org.br/portal/faces/pages_publico/o-que-fazemos/como_ccee_atua/precos/deck_de_precos?_afrLoop=47783447843288&_adf.ctrl-state=uv4skx8ns_96#!%40%40%3F_afrLoop%3D47783447843288%26_adf.ctrl-state%3Duv4skx8ns_100). Deste executável é possível gerar o arquivo mencionado ao se inserior o arquivo HIDR.dat como dado de entrada.
3. No script, chamar o executável junto com os argumentos -nick **NOME** -deck DC -stop 1.

No caso do curto prazo, a pasta ao final da conversão fica como mostrado abaixo. 

![pasta_cp](https://user-images.githubusercontent.com/72265173/167724939-04c58198-af6d-4510-a652-ef8c3ee887d9.PNG)

Nota-se que o diretório "DadosSaidaCP" é criado, ele contém as afluências naturais previstas para cada usina, além de sua realização na etapa mensal, que é estocástica. Neste diretório também estarão os resultados da otimização do modelo.

### Dados Adicionais
No âmbito do curto prazo o modelo pode receber dados adicionais que não constam no deck de entrada disponibilizado pelo CEPEL, como a função de produção das hidrelétricas (FPHs) modeladas por funções lineares por partes e o histórico de vazões passadas.

Em relação à FPH, o modelo pode converter o deck do DECOMP e calcular as FPHs com produtibilidade constante ou então considerar as mesmas funções lineares por partes geradas pelo modelo oficial. Esta informação por sua vez está presente apenas no deck de saída, sendo necessário rodar o modelo oficial para ser obtida. 

Em relação às afluências, em uma conversão “simples” no diretório DadosSaida é gerado um arquivo contendo as afluências de cada usina hidrelétrica, conforme presente no deck original. Dados adicionais de vazão podem ser lidos pelo modelo ao se realizar a conversão de um deck. Dessa forma, serão impressos um arquivo com a tendência hidrológica e previsão de vazão e outro com o registro do histórico de vazões passadas. 

> Esse procedimento é **primordial** para estudos com acoplamento entre o CP e MP, através da pré-configuração. No modelo SPTcpp, o Médio Prazo pode utilizar o parque hidrelétrico do Curto Prazo (ou da Programação Diária), mas para isso precisa do histórico de afluência de todas as usinas, para que o processo estocástico seja gerado.

Os arquivos utilizados para fazer os procedimentos descritos são:
* avl_cortespha_dec.rvX - considerar FPH do DECOMP
* vazoes.dat e prevs.RVx - gerar arquivos com a tendência hidrológica e histórico de afluências

Para entrar com estes dados adicionais, é necessário ter o respectivo arquivo em um diretório chamado DadosAdicionais, dentro do diretório raíz (DadosEntradaDECOMP).

![dados_adicionais_ pasta](https://user-images.githubusercontent.com/72265173/168077527-793947c1-85ae-4395-97e9-3cb90298bca8.PNG)



# Pré-configuração
Através da pré-configuração o usuário consegue definir alguns escopos do modelo antes de realizar a conversão de dados. Informações à respeito da decomposição do problema e parametrizações do processo estocástico podem ser alterados. Na verdade, qualquer atributo do arquivo 

## Defluência Viajante
## Pré-comando das GNL
## Parque Hidráulico Aprimorado
