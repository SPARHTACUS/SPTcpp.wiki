## Operacional e Premissa
Os dados do modelo podem ser de dois tipo: Operacional e Premissa.

**Operacional**: São dados que de fato estão presentes nas formulações utilizadas pelo modelo. Ao se olhar para o problema, estes são os dados de entrada. Caso o usuário deseja saber todas as informações que foram utilizadas como //input//, deve-se acessar estes arquivos.

**Premissa**: São dados de entrada que foram utilizados para calcular os dados do tipo Operacional. 

**Exemplo 1)**:

 O arquivo (premissa) contendo o valor da demanda média em cada submercado e o arquivo (premissa) que contém o valor percentual de quanto essa demanda média varia em cada patamar de carga formam o arquivo (operacional) de demanda média por submercado e por patamar. Caso o usuário queira alterar os valores de demanda (operacional), é mais adequado variar os valores dos arquivos de premissa. Uma vez modificados, o modelo recalcula o arquivo operacional.

{{ :produtos:sparhtacus:premissa_operacional.png?800 |}}

**Exemplo 2)**: 

Os arquivos premissa **TERMELETRICA_AttMatrizPremissa_PorPeriodoPorIdPatamarCarga** e **TERMELETRICA_AttVetorPremissa_PorPeriodo** contém respectivamente a potência mínima e disponibilidade de cada usina termelétrica. Eles formam o atributo **potencia_minima_disponivel** no arquivo **TERMELETRICA_AttMatrizOperacional_PorPeriodoPorIdPatamarCarga**. 
É interessante notar que o arquivo premissa do tipo matriz contém atributos patamarizados, pois entram desta forma no problema linear (PL) que o modelo resolve. Já o atributo disponibilidade não é dada por patamar, sendo um vetor.

-------------------------------------------------------------------------------------------------------------------

Os arquivos de entrada e saída são todos do tipo .csv, podendo ser abertos no //bloco de notas// ou no //Excel//. **O separador decimal é "." (ponto) e o separador de campo é ";" (ponto e vírgula)**. Para correta leitura dos dados no Excel, é necessário se alterar o separador decimal, que por padrão é "," (vírgula). Para isso, deve-se ir em: Arquivo>Opções>Avançado e em Separador decimal alterar para "." e Separador de milhar ",". 

Além disso, ao se modificar algum arquivo no Excel, o programa muda o formato da data. Por exemplo: o padrão do formato da data utilizado no SPARHTACUS é 01/2020, mas ao se fazer alguma alteração do arquivo no Excel, ele muda a data automaticamente para jan/2020, formato não suportado pelo modelo. **Sendo assim, é necessário se atentar neste ponto, pois ele não irá fazer a execução do modelo** com os dados neste formato.


## Tipos de Atributo
Para as diversas instâncias presentes no modelo, existem três tipos de atributos: comum, vetor e matriz.


====Atributo Comum====
Tem a característica de ser atribuído um atributo (ou mais) de tamanho 1//x//1 para cada instância. Caso o arquivo possua apenas uma instância, os atributos estarão dispostos na vertical (1). Caso o arquivo possua mais de uma instância, os atributos estarão na horizontal (2).

**Exemplo (1)**: O arquivo DADOS_AttComumOperacional. Neste caso, a instância é "dados". A imagem é de um estudo de médio prazo.

{{ :produtos:sparhtacus:attcomumdados.png?200 |}


**Exemplo (2)**: O arquivo HIDRELETRICA_AttComumOperacional. Existem 163 instâncias no arquivo, que imprime diversos atributos das usinas hidrelétricas consideradas pelo modelo no CP (REV0 01/2020). Em diferentes estudos, como de MP e PD, as usinas hidrelétricas que o modelo considera podem ser diferentes, pois o grau de detalhamento é diferente e simplificações podem acontocorrer.


{{ :produtos:sparhtacus:attcomum.png?450 |}}

Acesse **[[atributos|aqui]]** para mais detalhes sobre os atributos desta e outras instâncias do modelo.

**Exemplo (2)**: O arquivo HIDRELETRICA_AttComumOperacional. Existem 163 instâncias no arquivo, que imprime diversos atributos das usinas hidrelétricas consideradas pelo modelo no MP. Em diferentes estudos como de CP e PD, as usinas hidrelétricas consideradas são diferentes, então estes atributos em seus respectivos arquivos e diretórios serão diferentes.


{{ :produtos:sparhtacus:attcomum.png?450 |}}


====Atributo Vetor====
Para cada instância é atribuído um atributo (ou mais) do tipo vetor de tamanho 1//x//n. 
 
**Exemplo**: O arquivo **HIDRELETRICA_AFLUENCIA_AttVetorPremissa_PorPeriodo**, em que cada instância recebe o vetor **natural_histórico** contendo a série histórica de afluências com início em jan/31.

{{ :produtos:sparhtacus:attvetor.png?450 |}}

**Exemplo (2)**: O arquivo TERMELETRICA_AttVetorOperacional_PorPeriodo mostra os atributos **tipo_detalhamento_producao** e **disponibilidade** para cada usina considerada no estudo.

{{ :produtos:sparhtacus:attvetor_2.png?450 |}}


====Atributo Matriz====
 Cada instância recebe um atributo do tipo matriz de tamanho m//x//n. É caracterizado por considerar patamares de carga.


**Exemplo**: O arquivo **SUBMERCADO_AttMatrizOperacional_PorPeriodoPorIdPatamarCarga**. Cada submercado irá receber o atributo **demanda** que consiste de uma matriz com os valores de demanda em três patamares de carga para cada período de estudo.

{{ :produtos:sparhtacus:attmatriz.png?400 |}}

-------------------------------------------------------------------------------------------------------------------




