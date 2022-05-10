# Escopos Temporais do Modelo SPARHTACUS

No contexto dos períodos de discretização das variáveis do modelo, o SPARHTACUS II aceita a entrada de um tipo especial de data, como mostrado nos exemplos abaixo. em um períod
O modelo aceita a entrada de
**Período** representa um intervalo de tempo que contempla data inicial e duração.

**Estrutura completa do período**: DD/MM/AAAA-hh:mm-**TIPO**

Exemplos:

      * 01/12/2020-13:55-semanal - representa um período do dia 01/12/2019 às 13:55 horas até 08/12/2019 e 13:55 horas.
      * 01/12/2020-13:55-2dias - representa um período do dia 01/12/2019 às 13:55 horas até 03/12/2019 e 13:55 horas.
      * 01/12/2020-13:55-meia_hora - representa um período do dia 01/12/2019 de 13:55 até 14:25 horas.


  * Abreviações
    * 01/12/2012-semanal - supõe-se hh = 00 e mm = 00
    * 01/2020-35dias - supõe-se DD = 01, hh = 00, mm = 00
    * 02/2020 - supõe-se um período de (24h*29) 696 horas

O SPT considera que o período mensal possui o número de horas referente à quantidade de dias. Sendo assim, meses como janeiro, fevereiro e abril têm horas de duração diferentes. Atualmente, no modelo Newave todos os meses tem duração de 730,5 horas.  

Acesse todas as [[formatos_periodo|representações de duração]] disponíveis no modelo.


***
## Escopos Temporais
 
No modelo SPT o usuário pode definir 3 diferentes escopos temporais:
  * Período de **otimização**: relacionado ao estágio e a decomposição do problema.

  * Período de **estudo**: é a base temporal da tomada de decisão operacional. 

  * Período do **processo estocástico**: base temporal de como realizam as variáveis aleatórias.

A seguir serão apresentados três exemplos de aplicação destes conceitos, para que fiquem claros. 

**1)** Considerando o esquemático abaixo:

{{ :produtos:sparhtacus:escopos.png?400 |}}

As barras pretas representam em como o problema é decomposto (2 estágios). As barras azuis representam os períodos de estudo. Sendo assim, no mesmo PL tem-se variáveis de diferentes períodos a serem definidas.
As barras verdes representam a base em que o processo estocástico é realizado. Portanto no primeiro estágio o problema é composto por 5 períodos de estudo em que os 2 primeiros recebem um processo estocástico, os 2 últimos recebem outro e 1 período é proporcional aos dois processos.  

**2)**A imagem abaixo mostra diferentes configurações de períodos de decomposição do problema: 

{{:produtos:sparhtacus:periodo_ex.png?direct&400|}}

Cada círculo representa um período de estudo e o quadrado por fora mostra o período de otimização do problema. No caso b) tem-se apenas um estágio, contendo 11 períodos de estudo no mesmo PL. No último caso, tem-se apenas um período de estudo por estágio.

A próxima imagem exemplifica o período do processo estocástico:

{{:produtos:sparhtacus:periodo_ex2.png?direct&400|}}

Os períodos com discretização diária tem apenas um processo estocástico, sendo assim, as respectivas equações de balanço hídrico receberão o mesmo valor de afluência.

**3)** O próximo exemplo aplica estes conceitos nos modelos oficiais de despacho.

Supõe-se o modelo de //Médio Prazo (Newave)//: seu período de **otimização** é mensal, com horizonte de 5 anos (60 estágios). No NEWAVE as decisões devem ser tomadas considerando três patamares de carga, leve, médio e pesado. Sendo assim, decisões devem ser tomadas se considerando cada um destes três patamares de carga. O período de cada patamar é uma fração do período de otimização, não-sequencial e varia mensalmente. O período do **processo estocástico** é mensal, visto que as realizações na árvore de cenários são tomadas em base mensal. 

Já no caso do modelo de //Curto Prazo (Decomp)//: o período de **otimização** é semanal para o primeiro mês e mensal para o mês seguinte, tendo um horizonte de 2 meses. A tomada de decisão também é dividida por três patamares de carga. O período do **processo estocástico** segue o período de otimização, visto que as afluências são previstas também nesta base.

Na //Programação Diária (Dessem)//: o período de **otimização** é semi horário no primeiro dia e diário para o restante do horizonte de 1 semana. A tomada de decisão tem a mesma base e o período do **processo estocástico** é diário.

-------------------------------------------------------------------------------------------------------------------
