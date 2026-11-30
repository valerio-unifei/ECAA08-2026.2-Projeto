Boa tarde, nós somos o grupo 3. Por favor, Mateus passa aí. Eh, esse era o processo até agora que a gente tinha atualizado. Próximo, por favor. O que são árvores? Árvores é um gráfico, é um grafo, um tipo de grafo que possui propriedades fundamentais, né? Primeiro, ela é conexa, então existe caminho entre seus vértices, e acíclica, ou seja, não tem uma ciclicidade, não tem uma realimentação. Próximo.

Primeiro eu vou passar a parte teórica, depois eu vou passar a aplicação que a gente fez. Tipo de árvore. A gente temos árvore binária, que ela vai se ramificando entre seus nós, e ela tem no máximo dois filhos, ou seja, geralmente ela toma uma decisão se verdadeiro ou não, e ela toma aquela ação. Próximo, por favor. Árvore binária de busca, que é a BST, ela vai meio que valores menores geralmente vai para a esquerda, e valores maiores sempre vai para a direita.

Então ela vai se ramificando nesse sentido. E a árvore AVL, que ela tem um balanceamento para que não fiquem muitos nós, ou muitos filhos de um lado só, e o outro e o balanceamento é feito através do número, altura de cada ramo. Próximo. E próximo aí. Que é o nosso, um dos exemplos que a gente utilizou no nosso sistema, que é identificando uma situação perigosa, a gente usou uma árvore binária de decisão.

Isso é, supondo que o sensor ele estaria numa numa sobre numa sobre pressão, aí ele fala, ah, está numa sobre pressão, ele vai para o negócio, se ele tem sobre pressão, ele já vê outra qualidade também, que era eh, da alta vazão, e ele vai fazendo meio que um end, e utilizando uma árvore binária de decisão. E o mais eu acho que é isso, é o problema da imagem aí, mas é isso. Pode passar mais uma parte.

Eh, falando um pouco sobre a árvore binária de um mínimo, eh, o objetivo dela é conectar todos os nós com o menor custo possível, e mesmo assim não perdendo a produtividade. Eh, os algoritmos usados são de de Kruskal e o Prim. Eh, o Kruskal ele é o se baseia em obter o menor custo possível, enquanto o Prim ele parte do nó do nó central, do nó raiz.

Eh, o cenário de cada um, do do Kruskal, ele vai pelo cenário de gráfico de gráfico mais esparso, então ele tem poucos conexões, enquanto o Prim ele vai com gráficos mais densos, então tem mais, tem muitas interconexões. Pode passar. Não, volta mais uma. Aí tá. O algoritmo de Huffman, ele segue a ideia de reduzir o volume de dados.

Então, enquanto o outro algoritmo era da camada física, o algoritmo de Huffman, ele é da camada de rede, então a camada de dados. Já o se baseia em obter, eh, diferentes níveis de frequência. Então tem uns que são mais frequentes, e eles são são carregados mais rápidos, os de os que são usados tem os códigos mais longos.

Aí é essa aí é a conexão para estruturar na na nossa no nosso processo, que é a camada física, camada de dados, e a junção dos dois tem um sistema mais barato em custos, sem e vai dar na na produtividade. Legal. Bom, aqui eu vou mostrar como que funciona no nosso no nosso projeto.

Então, para fazer a ligação da nossa do nosso sistema, que é a gente seria a parte de início, né, da entrada das garrafas, a dosagem, o nível, a aplicação da esteira, a gente usa um sistema, eh, com essas cinco ligações, em fibra ótica. Fibra ótica é um sistema cíclico, só que isso causa trava no sistema, porque como é que se efetua o sinal para não voltar infinito. Por isso que a gente aplica o protocolo STP e e RSTP.

O STP, ele, ambos os protocolos, ele faz com que se ocorre uma falha, ele tem um caminho auxiliar para continuar o sistema, e o que o nosso enfim, todas as nossas ligações ela não elas não param, o nosso sistema continua funcionando. O STP, ele tem um problema que ele é mais devagar, então ele demora em cerca de 50 segundos para fazer essa troca para o caminho auxiliar, e o RSTP é em torno de 1 segundo. Então, por isso que a gente a gente escolhe ele para continuar.

Aqui é quando a gente testa o nosso sistema antes do CLP. Então, a gente vai fazer o teste das ligações. Esse cenário A, a gente encontra a letra ômega, que ela diz que no nosso teve um problema, teve um erro detectado. Nosso erro é que a nossa esteira encalhou. Então, ou seja, tinha muitas garrafas no final, e isso acabava acabava travando o sistema. Então, a gente usa a BST para definir, eh, quais são as limitações.

A gente definiu duas limitações, que é a nossa garrafa só entra após o segundo estado do nosso sistema, que seria o teste de nível. Então, ela vai encher, vai testar o nível, a partir daí entra a próxima garrafa. Então, com isso a gente define dois estados físicos do nosso sistema. Aqui já é na parte da em árvore tree, só que a gente vai definir como vai funcionar a lógica do nosso sistema.

Então, a gente define que eh, da esquerda para direita é a ordem de prioridade. Então, o nosso sistema ele vai continuar funcionando. Eh, se o se a simulação estiver errada, e tudo depois dela estiver funcionando, eh, o sistema vai travar aqui. Então, ela faz uma leitura, eh, lógica, então, da esquerda para direita, o que tiver vamos dizer em emergência ou não funcionando, ela trava no sistema.

Então, a gente tem, se o bico tiver entupido, ou se a pressão se estiver errada, não vai continuar o processo. Ele testa isso duas vezes, se na segunda vez continuar não funcionando, acabou aí, trava e desliga. Aqui a gente tem, eh, o processo de leitura.

Eh, a CAD ela faz com que a nossa leitura do sistema da do sistema que eu apresentei no outro slide, ela diminui, eh, o tempo de de leitura, ou seja, eh, teve um problema, em vez de ele ler o problema inteiro, ele divide esse problema em partes, para a leitura ficar mais rápida.

Então, a gente pode ver que é uma busca linear ou por uma árvore CAD, ela tem uma queda muito grande na na velocidade de leitura desses dados, de identificar o problema.

Professor, vai falar mais um só mais um segundo. A gente preparou a gente preparou a simulação. Então, a simulação é com o Factory I/O, né, senão a gente vai falar muita coisa, então a gente segue aí

de iniciar, eh, ela começa a funcionar. Então, aqui ela vai passar pelo processo cada vez, tudo alternado. A gente consegue inserir mais garrafas. Então, a gente consegue fazer a demanda de passar as garrafas.

Aqui, como o Nicolas acabou de falar, a gente vai ser e fazendo a gente consegue simulando a parte de estoque, captação, eh, sobre pressão, obstrução e falha da esteira. Então, a gente fazendo vou reiniciar, reiniciando a linha.

Se a gente colocar lá, eh, sobre pressão na na na primeira parte, ela mostra a aonde está dando erro, e para completamente a linha. Assim ela faz com a parte da esteira também. Aqui embaixo a gente tem o indicador de produção, que é a área de estoque, e os alarmes. E aqui é a lógica que vai acontecendo, ela mostrando como é que funciona.

É, essa parte que ele explicou é aquela da de árvore tree, lá que ele testa da da esquerda para a direita, a lógica.
