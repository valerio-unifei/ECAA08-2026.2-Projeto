Boa tarde, professor. A gente veio apresentar nossa nossa etapa 3, que é a de armas. É, só recordando então, a primeira etapa a gente fez a parte da lógica, é, a segunda etapa foi a parte dos gráficos e agora a gente tá na parte das armas, né, para fazer as decisões. Pode passar, por favor. Então, só explicando um pouco como que foi dividido as as camadas, né, da nossa arquitetura.

Primeiro a gente tem o campo e a aquisição, então foram são leituras leituras simuladas de sensores e qualidade os dados, enfim. E, depois a gente tem a parte do setor, que são os mapas, os alarmes, o histórico e os módulos da árvore. E e o operador, que é quem acompanha as as propostas, faz as as operações e as aprovações, enfim. Então, aqui a gente tem também aqui o caminho que é calculado, ele eh não dá para ver direito aqui, mas ele não significa que vai ter autorização de poder fazer.

Quem vai fazer essa autorização vai ser de fato alguém que tá operando o nosso sistema. Pode passar, por favor. Eh, bom, Aqui a gente tem, como que a gente pode, como que a gente pode fazer essas ligações, né? Então, essas ligações elas bastam para conectar a base dos talhões. Então aqui a gente tem, não vai dar para ver direito também, mas tem a base e talhões de T1 a T5 e eles são os vértices, né?

E esses retângulos, também não dá para ver direito, mas da lente hora que que eu abri o site dá para ver melhor, que ele tem uma bordinha a mais aqui, que ele está feito com é tipo uma cordurinha para realmente, é, não passar por cima desses obstáculos, né, que a gente colocou aqui. E aí os o algoritmo que a gente usou foi esse Kruskal e o Prim. O Kruskal ele ordena e faz é do menor para o maior, né?

E e o Prim ele faz de baixo para cima, então a gente usou dois algoritmos para fazer a decisão ali e os dois chegaram nessa nessa, é e ligação mais barata, isso. Que é o mesmo custo mínimo. Então o resultado que a gente tem foi uma árvore com 5 ares e 6 metros e 376 metros a 15. É isso, eu vou passar para o artigo do Potimar.

E bom, é, aqui a gente fez uma árvore de decisão a partir de de todos os alarmes, eventos e tudo mais, porque cada um tem um código específico para quando ele é acionado. Então, por exemplo, lá tá com um código vai ser um código. Se tiver um alarme de de outra coisa, vai ser outro código.

Inclusive aqui a legislação parou mais ou menos em prioridades, então o os eventos que ocorrem com mais mais frequência assim, eles possuem menos dígitos para ficar com uma com uma lógica mais rápida, enquanto os mais raros ficam com números maiores. E com isso daqui, é, ele passa pelos pelas arestas de zeros e uns, assim definindo o código. Por exemplo, se passar aqui para a esquerda, ele vai para o zero o código zero. E no caso, ele vai seguindo cada caminho.

Ó, 1, 0, 1 e assim vai chegando aos negócios. E com isso aqui, utilizando o o Hoffman, ali, é, o algoritmo de Hoffman, a gente consegue meio que subtrair o número de o tamanho do arquivo, digamos assim, é, com todos esses esses eventos acontecendo.

É, no caso, fazendo da forma base, a gente consegue 80 73 bytes, enquanto utilizando o Huffman, a gente consegue reduzir para 74 bytes é, de armazenamento utilizado. Então assim, a gente torna mais eficiente a transmissão de dados e a o armazenamento. Pode passar? E aqui, a gente fez uma árvore de também de decisão para, é, para histórico.

Que no caso esse histórico aqui é baseado naquele conceito lá que você nos falou. Por exemplo, tá? É, o quero chegar no número nove, por exemplo. Então, aqui é o sete, daí se for para a esquerda é o número menor, se for para a direita é o número maior. Então, a gente utilizou essa lógica aqui e a gente conseguiu alturas diferentes nessa árvore.

No caso, utilizando uma ordem totalmente aleatória, como que é essa daqui é mostrada, é, a gente conseguiu uma altura de 13, enquanto se a gente utilizar uma ordem ordem ordenada assim, digamos assim, a gente chega mais ou menos como se fosse uma e cultura de risco.

Assim, a gente, eh não tem tanta eficiência, assim, porque a gente é bem 193 eh de altura, considerando que a gente tem 194 eh elementos assim para abordar eventos. E eh a gente conseguiu reduzir para uma altura de sete utilizando o conceito de mediana.

Então, utilizando a mediana, a gente consegue eh reduzir essa altura, mas não necessariamente a gente consegue uma ordem eh uma ordem aleatória gerada automaticamente por isso. Pode passar. E bom, aqui a gente utiliza um ar para o percurso que o drone faria.

No caso, a gente utilizou é, o RRT para fazer essa parte aqui. E no caso, é a mesma coisa que a Marina falou, ele sai da base e quer chegar em T1 e tem todos os obstáculos e tudo mais. A gente tem uma gordurinha aqui de 2 m, mais ou menos, de cada obstáculo não para garantir que não vai acontecer nada. E basicamente ele vai meio que explorando assim o caminho.

Então, por exemplo, ah, ele gera uma ramificação aqui. Lembrando que a gente limitou essas ramificações para até 10 m, para ele não não Como é que eu posso dizer? Não extrapolar. Não gerar uma linha totalmente reta, um caminho totalmente reto. Daí, nisso aqui, ele vai seguindo várias linhas aqui e quando ele encontra o obstáculo, ele automaticamente já corta aquele caminho, porque não é possível atravessar até chegar no T1 aqui. por esse caminho.

É, e no caso, nessa simulação aqui a gente conseguiu utilizando a semente 22, tem várias sementes que a gente utilizou, vários caminhos, mas essa daqui a gente conseguiu 360 e 363 m, de perfuro. A gente utilizou 100 nós de 150 interações para chegar nesse resultado aqui, que o senhor tá dando. Pode passar?

E bom, a Aqui, a gente fez o, a parte STP, STP ou STP, perfeito. STP e RSTP. No caso, no nosso drone a gente precisa ter uma comunicação constante com ele.

Então, a gente utilizou três suites aqui para, para simular mais ou menos como seria a comunicação entre a interface, o homem máquina, o rádio e todo o sistema escala. E nisso daí, esses três suites, eles são de forma redundante, como você pode ver, todos eles estão ligados, porém, é, um dos caminhos fica cortado sempre, porque essa redundância aí pode gerar algum grupo infinito, algo que interfira assim na comunicação.

Então, o que a gente faz? Normalmente a gente vê os caminhos que são livres, no caso, se todos tiverem livres, automaticamente ele já corta um. Mas caso a comunicação entre, por exemplo, a interface e o sistema escada seja cortada, então ele pode seguir pelo outro caminho utilizando esse daqui. E agora eu passo a palavra.

Utilizando uma rede com token para estados e uma rede para filme de filmes, utilizando as contribuições de Carmille, definimos quais são as verificamos quais podem ser as transições possíveis do sistema.

Só. Já na área de comportamento, é, o nosso sistema ele redefina as prioridades a cada tipo, pelo estado de sucesso, falha e andamento com reações explícitas e reações explícitas, no caso. É, botar aqui, passar.

E já no, no, no, no próximo slide, né, definimos que encontrar estar próximo, não é estar no local. Então, a gente consulta para a posição com mediana de x e y, vizinhos e vai fazendo os cálculos até chegar na posição mais próxima possível, mas realmente nunca vai ser exata, sempre uma aproximação.

Cadê trípilo? Ah, você falou o o Não, sou. Passa isso. Ô, você tá bem aqui. Ah, tá, tinha pular no, pode falar no 11 e pulei o 10. Não, não, falei que tá. Tá, eu tinha perdido.

Bem, aqui definimos a Maria de a Maria de comando. É, então, sugestão aplicável e ajustável de comando da da nossa árvore. Bom, pegando o gancho como o Kreike falou, agora eu vou apresentar como essa árvore ela vai se juntar em diversos dessas várias etapas.

Vou mostrar mais um simulador que é mais fácil, mas ela é dividido em nove aplicações.

É nove simulações que foi falado Cruz Cal Pumpman RDC, STV, SBF e as outras. Aí aqui ela se eh juntou, né, na etapa final e mostra cada parte. A Aqui a gente pode ver a trajetória que o o Artur falou. E quando o avançamos nós e vai fazendo a ramificação e tudo mais, e ele vai mostrar o resultado do melhor caminho.

E vai ter o sinal, o sucesso e tudo mais. Aqui na na missão integrada, é, a gente cada etapa que passa, ele vai mostrando os alarmes, mostrando é é É, o que foi ligado, a vazão, tudo mais. E se ele tá, se é para deslocar, se é para pulverizar ou não.

E logicamente, aqui embaixo a gente mostra tanta a porcentagem de bateria, como dá só na etapa de 10 para 11. E a quando que a bomba foi solicitada para pulverizar ou não, então ela começa a ligar, liga, desliga, liga, desliga até a etapa 12. E a etapa 12 seria concluída. isso, que não tem aqui. E aqui a gente consegue ver a trilha, é, mostrando as emergências, a qualidade da bateria, se foi aprovado ou não.

É, como a gente pode ver aqui, ó, tá o pulverizador tá rodando, a supervisão retinha tá rodando. Isso aí a gente for mudando o é, as etapas, ele vai modificando lá embaixo também. E aqui embaixo também a gente consegue mostrar o histórico aprovado, então tipo ah No instante zero, ele está pausado, ele está aguacienso, depois no instante dois ele está pausado, mas já está já está pronto.

O dois ele está iniciando, o três ele dá um alerta do de alguns sensores e aí tem tudo mais. E é isso. Só isso aí. Vou colocar o slide aí mais fácil.
