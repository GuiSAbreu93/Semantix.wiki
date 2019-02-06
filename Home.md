# **1. Qual o objetivo do comando cache em Spark?**
* O Spark vai armazenar os dados do RDD em memória deixando o acesso ao mesmo muito mais rápido sem precisar recarrega-lo novamente. 
# **2. O mesmo código mplementado em Spark é normalmente mais rápido que a implementação equivalente em MapReduce. Por quê?**
* O Código Map Reduce é mais lento por trabalhar com leitura dos dados em disco o que o torna mais lento. Diferente do Spark que trabalha o processamento dado em memória fazendo que ganhe mais velocidade no processamento de dados, desde que seja implementado dentro das boas práticas.
# 3.	Qual é a função do SparkContext?
* O SparkContext funciona como um client do ambiente de execução Spark. Através dele, passam-se as configurações que vão ser   utilizadas na alocação de recursos, como memória e processadores, pelos executors. Também usa-se o SparkContext para criar RDDs, colocar jobs em execução, criar variáveis de broadcast e acumuladores.
# 4.	Explique com suas palavras  o que é Resilient Distributed Datasets (RDD).
* 	O RDD é um objeto imutável ainda que se aplique uma transformação não é alterado o RDD que foi transformado e sim criado um novo RDD. Cada conjunto de dados no RDD é dividido em partições lógicas, que podem ser calculadas em diferentes nós dentro do Cluster. Abstraindo os conceitos de Spark podemos "considerar/comparar" o RDD como uma tabela de banco de dados que armazena qualquer tipo de dado.
# 5.	GroupByKey é menos eficiente que reduceByKey em grandes dataset. Por quê?
* 	O reduceByKey acaba se tornando mais eficiente por já conseguir agregar e calcular os valores dentro do nó. Diferente do groupByKey que precisa fazer mais de uma operação para agregar os dados e trazer o resultado final.
EX: 
reduceByKey 
     N1 -> Maria: 12 | Maria:2 (reduceByKey) Maria:14
     N2 -> Maria:1
     N3 -> Maria:14 | Maria:1 | (reduceByKey) Maria:15
 groupByKey 
     N1 -> Maria: 12 | Maria:2
     N2 -> Maria:1 
    N3 -> Maria:12 | Maria: 2 | Maria:1 (groubByKey)
    N4 -> Maria:15 
# 6.	Explique o que o código Scala abaixo faz. 
* val textFile = sc.textFile("hdfs://...") -> Leitura do Arquivo
* val counts = textFile.flatMap(line => line.split(" ")) -> Split de palavras por espaço
* map(word => (word, 1)) -> Mapeamento de Palavras e atribuição de uma chave
* reduceByKey(_ + _) -> Somatória das chaves agregadas por palavras, gerando um par de chave e valor.
* counts.saveAsTextFile("hdfs://...") -> Um arquivo texto é salvo contendo a combinação da palavra e quantas vezes ela se repetiu.
