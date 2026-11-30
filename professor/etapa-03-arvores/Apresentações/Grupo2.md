Primeiramente, a gente vai introduzir o que seria o a que seria a árvore. A árvore é um tipo de gráfico que conecta todos os elementos sem forma cíclica, né? Então, garante um equipamento perfeito de desenho 3. Agora, falando um pouco da arquitetura contemporânea, a gente dividiu em três frentes diferentes de árvores, né? A primeira, é que não vai dar para ler aqui certinho, tá pequeno, mas é de infraestrutura de dados. A segunda, a de fronteira e concorrência e a terceira de controle e diagnóstico.

É importante também falar que elas não substituem os travamentos de segurança, como por exemplo um alerta de um alerta de segurança para para proteção. Pode passar para mim? Agora a gente vai falar um pouco do porte físico. É, o nosso desafio é conseguir conectar oito invasadoras com a menor quantidade de eletrocalhas possíveis.

É, dessas né nessas oito elas tem 14 rotas que somadas dão 25.8 m e pelos algoritmos da Cruzeiro e Pin, a gente chegou no na mesma árvore de sete trechos com 9.9 m, eh totalizando 9.9 m e também 61.4% de eh a menos que ele que esse algoritmo conseguiu fazer por dentro.

Eh, agora pode passar o favor? Falando dos nossos cinco sistemas, eh nossos cinco sinais de critério do sistema escada, eh através do o Rufman, o Rufman. A gente conseguiu que fazer com que as invasadoras, é, elas diminuíssem o tempo de operação delas, porque ficar mandando cinco bits, é, a todo momento, era um desperdício de largura de banda.

É, por isso a gente fez, a gente diminuiu cinco bits para um bit, a na grande em grande parte do tempo, é, em 1.23 bits mais ou menos. E só nos nos algoritmos mais raros de acontecer, que seriam os de alerta, aí sim usamos cinco bits você tiraria esse gapzinho, é, de você estar mandando esse vídeo toda hora que seria de pedido de largura de mão. Pode passar o papel, por favor? Ah, por fim, a gente a gente separou mais em mais duas áreas de decisão e de histórico.

É, à esquerda seria a BDP, que toma a decisão na hora, falando assim, a grosso modo, e e e na decisão AVL, que seria a parte do histórico que guarda, é, e busca, né, esse histórico que ele criou rapidamente para para já cada um dos acontecimentos que já ocorreu. Agora o professor vai falar um pouco mais dessa semana. Bom, dando sequência aos algoritmos, o primeiro deles é o RRT.

Esse algoritmo basicamente ele elabora rotas. Ele amostra diversos pontos em um espaço contínuo e define o menor caminho entre esses dois pontos. Só que quando você vai olhar para o nosso processo de invasora de pócus, não faz sentido nenhum aplicar, porque a nossa máquina ela é totalmente discretas e forçar isso tiraria a previsibilidade do processo.

Você poderia até forçar falando que tem um AGV que faz alguma coisa, ah, carrega o copo, carrega a água, mas seria forçar bastante a barra e então a gente optou por retirar desse processo. Esse algoritmo do nosso processo.

Mas diferente do próximo, esse sim ele tem uma utilidade, como o nosso sistema a gente contém uma escada CLP e remotas, a gente precisa conectar esses dispositivos numa rede internet, numa topologia de anel e aí por que orquestrar nessa comunicação em anel, nesses caminhos redundantes, quem faz isso é o RSTP.

Basicamente, ele evita congestionamento, né, um loop eterno, todo mundo se comunicar simultaneamente e ele também recalcula rota a partir do momento que um caminho é interceptado. Quando todo caminho ele já recalcula quais é o qual é o outro caminho disponível. Bom, e para finalizar os algoritmos, a gente tem a rede de pé que a gente conseguiu definir. É um intertravamento muito importante, que era a mesa ela não poderia girar enquanto o cabeçote estivesse ativo.

E a gente conseguiu definir também quantos copos ele iria conseguir fazer simultaneamente, sem causar problemas. A gente conseguiu definir no máximo três. E agora posso falar com a senhora? A V V RT, que é a área de departamento, é a ela organiza as tarefas de hierarquia e ordem de prioridade.

Ela é percorrida em ciclos, que são os tipos e as tarefas elas retornam uma resposta que seria se teve sucesso, falha ou se ainda tá em andamento. Isso permite ter um controle uma que permita acompanhar o processo, inclusive a parte do tempo de sei lá, de etc.

Eh, e a ordem de prioridade também é uma ordem de, por exemplo, que o estado de emergência, ele atue mesmo quando o Kinga tiver tarefas em uma A CAB Free, ela organiza o espaço de coordenadas e dimensões. Isso permite que ela escolha regiões que não precisam ser acessados durante a busca.

A busca pode ser feita pelo método do vizinho mais próximo e as características do processo, como temperatura, tempo, de ciclo, etc., podem ser as dimensões. As árvores de decisão induzidas, as técnicas elas são construídas a partir de exemplos. Entretanto, procura-se dividir o grupo de forma homogênea, ou seja, homogênea e heterogênea.

E no nosso projeto Isso relaciona características dos ciclos, a condições de qualidade e manutenção. E a diferença para BDT é a origem das regras. O travamento eles são definidos previamente e a classificação a princípio cancela só os conjuntos de dados. E agora vai para mostrar a partir da nossa Eu vou mostrar aqui a simulação. Simulador aqui, você tem uma vista geral. Você consegue ver o processo inteiro.

E ele dá uma A relação geral lhe dá uma, consegue fazer uma ligação, tem uma coisa a outra aqui, você consegue alterar como que está, faz algumas alterações aqui e já são pré-definidas. É, aí primeiro aqui a gente tem o coisa do caminhamento, né?

Então, é, você pode bloquear aqui os trechos, você consegue já botar e já faz o o o já recalcula fórmula é, de forma adaptada direta. E você consegue alterar aqui também o a o tipo de algoritmo que você vai tá usando.

Então, é, por conta do algoritmo, algum bloqueio de print pode dar uma um um comprimento diferente da de print. E se você bloquear ele desconecta, mas no print pode não acontecer isso.

Aí depois a gente tem A parte de grupo, que é, a ideia é você economizar dados, quando você tem mesmo alarme, é, para, você tem mesmo alarme, mas só que tem vários lugares diferentes.

Então, se, por exemplo, aqui o pix, ele tá mostrando, ele mostra aqui o big screen, que é esse número que tá ali, que é gigantesco, só que se, se você alterar aqui o, o teste, colocar todos para a mesma, para a mesma, é, categoria E o seu, o seu objetivo, o seu, o seu dado vai ficar menor, né?

E aí você consegue, ele não, ele não está atualizando aqui conforme você muda, mas se você colocar um filtro operacional aqui, ele já muda já consegue mudar aqui os dados dele de adição de banda, entropia, etc, etc.

Depois aqui a gente tem o BTT e a AVL, o BDT aqui, ele no simulador você consegue pegar aquela ideia aqui um alarme que não tem tanta prioridade, não não aparece no processo, então deixa eu achar aqui uma situação. Vamos dizer que você tem uma uma várias aquisições.

Se você tiver Eu coloquei várias aquisições aqui, são giro dose e pensa. Você tem vários sensores e eles todos estão com alguma falha, só que você é inclusive em emergência. Quando você vai ver aqui, ele já vai travar na primeira, na primeira coisa sem mostrar os outros alunos, porque eles não precisam estar ali, já que tem uma uma uma outra área de prioridade maior e já está ali. Então, você vê aqui que os alunos se encontram, você tem dois, mas você tem um suprimido na BDP.

E depois aqui a gente tem o o AVL, né? Eh, basicamente aqui a a o balanço que a gente fez, eh um lado você tem uma certa um certo período de tempo e outro você tem outro.

Então, Então, você consegue inserir diversos diversos pontos aqui e depois é por exemplo quando você tem valores no time stamp maior que é maior que 10 1070 em segundos eles vão para uma direção já quando você coloca um time stamp menor eles aparecem na outra e aí você consegue fazer a consulta, é, colocando um limite de de tempo.

Por exemplo, eu quero, é, alarmes que deram entre 1.000 e 1.500. 1.000 e 1.500 não, 1.050. Você consegue ver o o os alarmes marcados são assim vermelhos aqui. Depois você tem a parte do do RT, né, que é mais uma simulação do que supostamente seria isso. No que que como tinha falado, não tem como a gente aqui cá.

Eh, aí aí isso aqui é mais para você dar uma olhada numa suposta numa situação assim. Você consegue, por exemplo, mudar o gol Bayern dele, o gol lá as ele é a probabilidade dele pegar um caminho, ele vai para um ponto, é a probabilidade dele pegar um caminho aleatório ou um caminho em direção anormal, que é o o o o objetivo dele, né?

E aí você vê para cada nozinha aqui, ele tem um uma direção e aí ele você vê qual a qual foi a tomada dele. Depois aqui a gente tem a a o RSTP, né, que é é o lance dos dados lá no no madeira, então, você consegue bloquear um um comprimento eh e uma e um um back one e ele já vai recalcular para outro.

E se você, por exemplo, dá uma queda no switch, ele já coloca outro para para já para elas ver isso. Eu não vou mostrar mostrar mostrar perto aqui porque pouco, né?

Aí, depois a gente tem o ERP 3 aqui, você consegue mudar o eh eh direcionar para onde que ele tá indo, então Você, você, você pode, ele funciona aqui com um com um negócio de de tipo, então, em alguns casos, então, vamos dizer que você tem uma falha de vácuo aqui, você pode tentar duas vezes resolver isso. Se você se se funcionar, ele vai ele vai abrir, se não, ele fecha ou você não continua o processo.

Depois tem a card de aqui, que é o você consegue ver o vizinho mais próximo e o retângulo, você define os pontos de consulta pelo o vizinho mais próximo nessas duas abas aqui de consulta x e consulta y. Então aqui o ponto aqui que eu coloquei 13 e 13 x e 10 y, ele está perto aqui do ponto ponto P 0 12. Então nesse método ele aponta para esse lugar.

E você consegue mudar aqui quais são as áreas da do ramo do do outro método. E depois a gente tem a parte de de classificação de erro. que você consegue, é, mudar. Por exemplo, o tipo de profundidade aqui, que uma profundidade máxima que ele tem, é, acesso a tudo, ele não faz nenhum nenhum tipo de erro na matriz de confusão.

Ou seja, você você pode Você não tem Para cada erro que você tem uma condição específica. Quando você muda essa profundidade, você reduz a quantidade de classificação de o que você tem. Então, você vê que aqui na matriz de confusão, quando você está todos no aqui significa que ele tá 100% preciso. Como agora você você retirou a profundidade, significa que você tá dando outra uma uma possibilidade dele eh dar mesmo a classificação para duas condições diferentes.

Então, você consegue fazer eh mostra aqui e você consegue me fazer um teste algo aqui, só que eu vou fazer aqui para dar a pressão alta. E aí é isso, o nosso simulador.
