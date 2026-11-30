Boa tarde, nós somos do grupo 4, e hoje a gente vai apresentar a etapa 3 do nosso projeto de escalada por automático, que é a etapa focada na implementação do algoritmo de árvores no nosso sistema superclínico. Vamos ver lá. O nosso A nossa planta se trata de uma planta industrial de auto-tecnologia voltada para a classificação de grãos em alta velocidade, continuamente utilizando visão computacional.

Nós vamos mostrar como as árvores, elas conectam tanto a infraestrutura física, quanto a infraestrutura lógica, a lógica que promove a esteira. A nossa planta, ela basicamente consiste de um funil que recebe os grãos, um dosador vibratório que é regula o fluxo de grãos que vão ser depositados na esteira e uma esteira de transporte, né? Os grãos são pesados e através dessa pesagem a gente consegue é o parâmetro de vazão máxima do nosso sistema.

Após essa pesagem, eles passam por uma câmara de inspeção que nos faz a classificação dos grãos em três categorias, tá? pelo A, B e C. Esses grãos são efetivamente separados através da atuação de dois atuadores pneumáticos, que atuam nos grãos de categoria B e de categoria C. Os grãos de categoria A, eles continuam na esteira e são depositados no silo A. E lá eles vão se eles vão esperar para serem recolhidos pelo nosso AGV.

Na Na terceira etapa, a gente dividiu ela em três principais pilares: infraestrutura e dados, decisão e logística e residência e troca. Nesses três pilares, a gente utiliza do algoritmo de algoritmos específicos para a otimização em cada um deles. Agora eu vou eu vou falar um pouco mais sobre o que nós utilizamos na no pilar de infraestrutura de dados.

Primeiro momento a gente tem que ver um jeito de interligar os 11 nós de automação da maneira da melhor maneira possível, sem sem ciclos fechados e com o menor comprimento possível. Para isso a gente aplicou o algoritmo de Kruskal e Prim. Aí a gente viu os dois convergiram para a mesma árvore mínima geradora, com 10 arestas e 37,8 m totais de cabo.

Tendo uma economia de 62% em relação ao comprimento total de eletrodutos que a gente tem na nossa no nosso sistema. Além disso também, a gente fez um sistema de tolerância falhas que através da segunda árvore mínima geradora, se ocorreu uma falha no sistema pneumático, ele consegue religar o sistema com apenas 0,4 m de cabo a mais. Além disso, outra característica do nosso sistema é a classificação assimétrica.

72% dos nossos dos nossos dados, eles são é proveniente da classificação dos grãos. No plano do horário escrito, representam menos de 1% da nossa planta.

Então, para isso, a gente utiliza o árvore de Huffman, que para eventos mais frequentes, a gente atribui menos bits, um bits só e para eventos menos frequentes, a gente atribui mais bits, fazendo assim uma economia de 48,93% dos bits. Sem utilizar a árvore de Huffman, a gente já tem um gasto médio de 3 bits por símbolo. Utilizando a árvore de Huffman, a gente diminui esse gasto para 1 bit e 1/2 por símbolo.

Na parte de decisão nossa, nós utilizamos duas árvores de DDTs. A árvore de DDT é a árvore de decisão binária. Então, a primeira árvore a gente implementou na questão de segurança, ela tem cinco níveis hierárquicos, onde três desses eles falou sobre uma parada de sistema, que é o tri. É, a primeira parte é a questão de emergência. A segunda parte seria uma questão da queda de pressão ou na a terceira parte é a queda a sobretensão do motor.

Depois se o silo tá cheio ou se tem falha na bomba de descarga câmera. Se não tá dentro de nenhum desses, tá seguro o sistema e ele segue normal.

A segunda ave de BDT é para classificação dos grãos que a gente pega as partes de de pra de beleza, dando no, na peça, dando no grão, ou ele está cumprimentando fora e também a gente classifica se ele está com uma cor muito diferente do esperado ou com um tamanho muito pequeno. Fora disso, ele também segue dentro do padrão normal.

É, na parte de historiador, a gente teve, a gente tem que registrar todos, tudo que vai passando pelo, pelo estado, todas as informações. A gente chegou a considerar uma árvore de SF, mas ela não consegue chegar nesse caso, porque ela acaba virando uma uma linha linear, né? Então a gente manda tomar para ver, porque ela tem o auto balanceamento e com isso a gente conseguiu ter Aqui não dá para enxergar, mas acho que são 200 em 250 informações que a gente guardou.

A gente teve uma altura de apenas 12 variáveis e isso ajuda bastante na velocidade de pesquisa quando a gente for fazer o relatório. Aí aqui foi quando a gente fez dois testes, a gente fez um teste analisando 2.500 amostras. Primeiro teste ele foi com uma parte de pressão, a gente simulou uma queda na pressão. E quando a gente fez esse teste, a gente conseguiu ver que pegaram 300 Amostras com ar de AVL.

E dessas 301 amostras a gente consegue ter as informações melhores para poder solucionar o problema. Também simulamos uma sobrecarga no motor. E uma parte boa que a gente pode fazer também que a gente tem uma síntese No slide que a gente tem uma síntese da engenharia. Que basicamente tanto a BDP de segurança quanto a BDP e visão, elas são são espátricas. Elas não ficam com variando de acordo com o sistema.

Ela só toma decisão na hora, enquanto a árvore AVL ela fica variando com a etapa do sistema. Para depois dessa que tem o a separação de grãos, nós utilizamos um sistema de com robôs autônomos AGV AGV para mandar o grão selecionado até o armazém.

Porém, para fazer esse esse daí o AVG ele precisa ele precisa de uma um caminho seguro e rápido para que ele evite, é, evite muito tempo mandando do os os grãos daqui até lá. Então, por isso a gente tá utilizando a RTT, onde a gente, é, mapeou todos os caminhos e selecionou um caminho mais rápido até ele, que seria essa esses continentes azuis.

Porém, nós precisamos também de um, de uma forma que ele não bata em uma coisa fácil, uma curva muito fechada, ele derrube os grãos. Então, para isso, nós otimizamos Usamos o a o RTT e aplicamos essa essa linha em branco que é basicamente a o nosso melhor caminho de forma utilizável. Então aqui tem na RS ele não tem mais uma RS para estar fechado. Ele faz uma curva mais mais limpa na nesse caminho aqui e nesse caminho aqui também que ele tem uma curva mais fechada.

Então por isso a gente conseguiu diminuir as rotas, por exemplo, do 8 m do Japão para a MR 12 e também a rota ficou de 43.8 m. Fácil. E agora também para fazer a conexão do dos MST do MST para todos os todas as partes do sistema, nós utilizamos uma RST RSTP. Por quê?

O STP padrão, que nem os outros falaram, ele ele demora muito, ele tem um tempo de atuação muito lento. Então, por isso nós utilizamos o RSTP para fazer essa conexão de internet para todos os nossos caminhos da nossa fábrica. E nós utilizamos também o E1, que é basicamente uma internet de 1 GB por segundo, que manda os dados principalmente, nós utilizamos um Cadê aqui, ó?

Ah, um root bridge, que é esse SW4, que que utiliza como se fosse um mestre. Ele quando os dados os dados tem que ser mandados para esse endereço de corpo e se não conseguir ele mandar, ele faz pode passar de site. Quando o E1 tá corrido, ele passa o o RS STP para o E7 que manda os dados direto para o SW Core.

Aqui é o nosso é o a tabela de dados do critério dos critérios nossos de acordo com o STP e o RSTP. Vocês estão vendo a gente que dá uma melhoria muito muito macia entre o STP e o RSTP no nos tempos e também no time out. Ele o time out dele é de 500 segundos.

Agora vamos da lei de Pet, que é a lógica formal que comprova que o nosso projeto independente ou não do CLP não vai ter travamento na superposição e a gente consegue provar isso como? Pela árvore de ativibilidade, que prova que não tem superposição, não tem deadlock e ele tem redundâncias falsas, né? Uma coisa também que a gente percebeu é que o celular, que é o 701, ele, dependendo do caso, há via superposição. Para isso, a gente usou correção por lugar complementar.

Lugar complementar, de grosso modo, é caso que o o seu chegasse a certo nível, abrindo o fundo embaixo dele, esvaziando ele, ele ficava literalmente novo para receber novos cromossomos. Com isso, a gente percebe que o impacto na nossa planta foi uma redução, uma economia no caso de 62% para aviamento, uma uma compressão de quase pela metade do low less, do low é low less, que na teoria é o quê?

É, em vez de a gente usar isso de memória, a gente usa literalmente a metade para analisar as mesmas informações. uma redução de 32% da rota do AGV, né? E um tempo menor de um Cara, a gente botou menor que um segundo, mas na teoria tava dando 30 mil segundos, tá entendendo? De tempo de irreversível. Reconversência também. Agora eu vou falar um pouco da simulação, vamos falar da simulação. Né?

Não, isso aqui não chegou. Sentido pelo menos É entendi. É Aqui você consegue todos os trechos possíveis no sistema. Você usando a metodologia Kruskal, você encontra o trecho mais curto. Ele vai fazer uma alta das obras aí. Aí você consegue ver a quantidade de cabo usado e os três foram aceitos ou não, né? Usando a outra metodologia que é a você vai no menor.

Você vai Na verdade você vai seguindo uma linha reta, né? Deixa eu procurar o que mais perto. Né? E aqui ele me simulou isso o cabo da água romper, tá entendendo? Aí esse cabo aqui ele vai romper e ele recalcula qual vai ser o tempo que vai ser utilizado. Se você perceber aqui, aqui estava dando 37.8, agora está dando 18.2.

Ele me diz: "Para resolver o problema do cabo enrolado, ele adicionou mais em 1/2 m de cabo utilizado, mas que o projeto ainda está funcionando, esperando mais". As datas finais aqui, você consegue testar caso o controle de energia está funcionando. Funcionando em emergência, o motor sobrecarregado está funcionando, né? Está funcionando o motor sobrecarregado, ele dá esse tipo de problema, né? E aqui você consegue comparar uma árvore comum a uma árvore de ABF. O que você percebe?

Que a árvore que cresce 1, é uma linha reta, enquanto uma TL é um nó que vai descendo para baixo e se ficar na luz, né? A rede STP. Aqui você consegue simular como é que vai acontecer as ligações, caso tenha um problema na ligação. Então, você tem um parâmetro que você vê que vai rompendo as ligações e vai se simulando. Aqui também tem várias simulações que a gente já tem tudo pré-definido, mas é a mesma coisa. Né?

Que sem protocolo acontece travamento e e por que não usar a a a árvore da aula de matemática. É porque usando essa árvore aqui, além da gente dar redundância à planta, a gente economiza muito a o cabeamento, né? E agora para finalizar, vamos ser espertos, né?

Se você for ver, é, de grosso modo, é uma árvore, é uma máquina de estado, se você der esse outro processo, cada ciclo é um estado, cada barramento é um evento e se tá o estado anterior, o barramento é verdadeiro, ele passa com o estado, né? E aqui você vê esse mesmo processo, só que com em vez de com a capacidade de um branco de petróleo.

E gente, é isso.
