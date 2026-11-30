Pronto, boa noite, boa tarde. É, nessa nova etapa do projeto, a gente, o objetivo da equipe agora foi otimizar, é, a rede de comunicação da nossa manufatura, que é cima.

É, de forma que as conexões entre o CLP, o escada e o switch de cada setor da, da planta, fossem conectados de forma a gastar o mínimo de cabeamento possível e sem, é, é, e sem repetir ponto, sem laço fechado. É, é, então é isso.

É, a gente modelou os 10 postes da célula, os oito rota possíveis como um gráfico, de forma que o peso de cada aresta seria o comprimento em metros do cabo e aplicamos os algoritmos de crystal e para para melhorar a eficiência e e e reduzir reduzir, né, o custo e a implementação.

Com isso a gente conseguiu reduzir 18 rotas para nove peixes e o cumprimento gerencial da marinha completa diminuiu de 48,9 m para 18,2. Tem uma redução de 62,8% e sem nenhum nenhum laço fechado, ou seja, de forma assim. Pode passar. Tá joia.

É É, tendo definido já que vamos resolver o problema do cabeamento, a próxima etapa é resolver os problemas no tráfego de dados. E a pergunta que fica é: como enviar continuamente, de forma eficiente, as informações do CLP para o risco sem ter problemas no tráfego na rede? Em resposta disso, é a compressão de dados risco com algoritmo de vanca. O que é que isso faz basicamente?

A, por exemplo, a operação de, a operação nominal do sistema, ou seja, com, ah, normalmente, sempre era passada com o com os cinco bits no no vetor de status. Para melhorar essa eficiência, as operações que ocorrem com maior frequência, elas têm esse número de bits inclusivos. Por exemplo, a alteração nominal eh pode ser representada por apenas um bit.

Já eh eventos mais raros como sobrecarga ou paradas de emergência são representados por cinco bits. Com isso a gente consegue uma redução, uma economia de banda de 75,56% e garante maior eficiência na proteção de dados.

É, porém, na aplicação industrial dessas, desses algoritmos de arte de análise de imagem, tem um problema que é o seguinte, como ela é é, direção única, se romper o cabo no meio do caminho, é, o o ciclo todo é interrompido.

Para isso, para resolver esse problema, a gente a gente aplica uma redundância e, é, usando o protocolo RPMS O que que ele faz basicamente? A rede, ela é montada, é, em anel, de forma que caso o desvio do equipamento ainda consegue haver essa essa transmissão de dados.

Também para para esse protocolo, ele ele faz uma situação que é a seguinte, que quando ocorre qualquer um evento, qualquer coisa assim, ele restabelece de uma forma muito mais rápida em comparação com o STP antigo, que levava de cerca de 30 a 50 segundos para ativar o protocolo do CLP, nesse nesse caso ele leva menos de 30 mil de segundos para poder restabelecer o funcionamento.

Bom, enquanto a primeira parte ela é voltada a garantir que os dados eles cheguem na nossa rede, no nosso sistema, a segunda parte ela é utilizada para que esses dados sejam processados sem travar e aí a gente utilizou a árvore binária BDT e a árvore binária AVL para essa parte e também processar os dados de uma forma eficiente rápida, que a gente usou a RRD e a RBD, que eu vou explicar mais para frente. Mas bom, o que que é a árvore BDT?

A árvore BDT ela é árvore de decisão binária Então, ela basicamente, ela vai fazer perguntas, binárias e lógicas para o nosso sistema, que a resposta pode ser sim ou não. E com base nessas respostas, cada atuador vai mandar a peça para um caminho. Então, se a peça for grande, ela vai para a próxima etapa, se for pequena, ela vai deitar.

E bom, para a gente, a gente colocou a árvore AVL, mas para a gente ter tomado essa decisão, eu vou introduzir para vocês é porque que a gente não colocou uma árvore VST, que seria uma árvore binária simples. A árvore binária simples, conforme a gente fosse colocando tags, é, 1, 2, 3, 4, 5, é, diversas quantidades de tags, ela acabaria se tornando toda uma lista encadeada, ou seja, todos os nós iriam somente para um lado.

E aí a árvore a árvore, ela soluciona esse problema, porque a árvore a árvore, ela faz uma busca e ela tem a auto, é, uma rotação automática. Então, todo, toda toda montagem da árvore a velha, ela vai seguir essa essa essa equação aqui e ela vai ter que estritamente pertencer ao menos um, ao zero, ao um. O que que isso quer dizer? Ela só pode ter um ramo para cada lado.

E aí, caso aconteça dela acabar desbalanceando, ela mesma já faz uma uma auto rotação para encaixar de volta dessa forma, sendo uma rotação simples ou uma rotação dupla mesmo, que garante bastante o nosso sistema se tornar bem mais rápido, é garantindo uma menor busca e também sem travar o sistema numa lista de cadeias.

E bom, é, assim, a gente acabou utilizando o o RRT e a e a árvore KD para auxiliar no planejamento do AGV 300. Porque o AGV 300 ele precisa ir, caso uma caixa ela enche no nosso no final da nossa esteira, ela ele precisa ir até essa esteira fazendo um desvio do nosso motor da nossa esteira mesmo dos pistões de qualquer outro equipamento.

E aí o RRT, ele auxilia nisso, porque o algoritmo de extra, ele meio que exige que o ambiente que abriu ele seja dividido em várias em várias grades. E se o nosso sistema for muito grande, vai ficar uma quantidade enorme de grades. O RRT, basicamente, ele vai fazer o sequenciamento eh em quatro etapas.

A primeira etapa, ele vai jogar um ponto aleatório no nosso sistema e aí a segunda etapa, ele vai é encontrar o vizinho mais próximo da árvore que foi gerada por ele e aí a terceira etapa, ela vai é montar o caminho entre os dois e se esse caminho não tiver nenhuma colisão, ele fecha essa rota. Ele vai fazendo isso até chegar a origem da árvore gerada pela R ou T e aí assim o nosso caminho do AGV 300, ele vai ser criado. Pode passar.

Porém, o RRD ele pode ter o problema de garganta, porque se a gente tiver 2.000 nosso, a gente fica fazendo busca, vai custar muito para o nosso sistema a cada iteração que a gente vai ter que fazer. Então a gente acabou implementando a árvore HD também. Porque basicamente a árvore KD, ela vai auxiliar o o RRD, por quê?

Ele vai perguntar para ela: "Ah, qual é o nó mais próximo?" A árvore KD, ela vai partir todo o nosso sistema nos eixos X, nos eixos Y, fazendo fazendo com que toda a parte que não precise para rota AGV, ela seja descartada, fazendo com que o nosso sistema tenha uma resposta bem mais rápido que o procedimento somente a RMT.

É, agora falando da modelagem e a rede de pet, gente, a rede de pet vocês vão ver tanto joguinho de vandal lá, vocês vão ficar craque rapidinho, mas passando aqui só por cima como que funciona um pouco a rede de pet. Você tem os lugares na rede de pet primeiro, que são os P1, P2 3, que aqui no nosso caso seria por exemplo as caixas e as esteiras das dos lugares.

Tem as transições que são ali como os pistões atuando, que são as realmente a o ato de que acontece, a transição e tem também as fichas ali os tokens que você gasta de uma transição para outra, que vai ser por exemplo as peças aqui na nossa produção. Então, a gente mapeou aqui via rede de PET para garantir que não há deadlock no no sistema, que todos os lugares são alcançáveis e garantir bastante que é a consistência do projeto.

Então a gente consegue que você testa primeiro via rede técnica, tipo uma máquina do estado mesmo, você faz a programação e testa antes com ela para você poder realmente monitorar depois a programação no CRP e ver que todos os estados estão sendo ocorridos, estão sendo alcançados de forma correta, que não está tendo nenhum travamento no meio do caminho. É, aqui tinha um sistema aberto, primeiro.

No caso, o primeiro sistema fechado, que tem um AGV, tem uma transmissão a mais, consegue coletar as informações depois que ele chega no final que as peças são abastecidas, consegue o AGV coletar e retirar ele do do estado que não não teria como colocar peças mais que ele fica cheio dentro do estado e não consegue mais reabastecer. Aí aqui nesse estado, nesse primeiro projeto tem um AGV para coletar e esvaziar a transição.

Já no sistema aberto, sem esse lugar P6 que é a transição adicional, você já cai num caso que você atinge o Omega e aí você tem uma possibilidade infinita, e você vai ter mais perto do que que o seu lugar aguentava a capacidade, que era de três. Você vai tentar e vai ocorrer um transbordo de peças, pois o lugar não foi projetado para receber aquela quantidade, você vai tentar colocar uma espécie que a tensão suporta.

Então aqui a gente também fez esse PC, na primeira a gente fez um PC para garantir que não há desse transbordo de peças. A gente testou o sistema aberto e vou mostrar para vocês, porque aí acontece esse transbordo de peças e ainda dá errado a rede.

Já a árvore de antiguidade bonita, ela veio para mostrar para a gente que o setor consegue É, coloca uma atenção a mais para garantir que você elimina aquele homem que é do transbordo de peças. Então você consegue ali fazer toda aquela a rede e conseguir sair de um lugar para o outro sem dar esse transbordo de peças.

Então aqui explicando que quando dá um deadlock, é a linha de transição, todas as transições são reatingíveis e libera em parte a célula, que os blocos da transição a mais consegue funcionar bem. Aí na simulação depois você consegue visualizar melhor, explicar isso aqui que mais Aí, você consegue retirar o deadlock.

Agora a questão das behavior trees, os comportamentos, elas vêm para resolver os problemas da árvore de Petri, que é quando você tem você tem muitos alarmes, você tem muitas condições para testar, o que acontece por exemplo, falar em Petri, que você precisaria de muitas transições na rede de Petri para mostrar aquele lugar. É, daria muito trabalho via rede de Petri.

Com as árvores comportamentais, é, pegando a estrutura de de cima para baixo, da esquerda para a direita, você consegue garantir que tem ramos que trabalham de acordo com as suas, é, prioridades. Então vai ter ali um alarme mais crítico, por exemplo, um alarme de atenção só, ele não é tão crítico como um alarme de emergência que para todo sistema. Tem alarme só de cuidado que você ainda vai conseguir, é, produzir a peça e continuar com o funcionamento normal da planta.

Só que se acontece um um deadlock ali já no primeiro trava, que é o primeiro ramo de segurança, primeiro dá um alarme, um alarme de emergência mesmo. Você não consegue fazer mais nada, mas você tente dar os tiques que são cada cada passo ali dentro da árvore, que é um tique, você vai contando e vai fazendo um passo, você não consegue dar nenhum passo dentro dela, porque o sistema interno vai ficar travado naquele banco, porque deu uma alarme de emergência mesmo, que realmente trava tudo.

Então, na situação que que eu vi certinho, mas basicamente aí isso ela vem para resolver o problema da da rede de PET, que é esses estados, essas emergências. você diriria muitas transições ali via rede TCP e daria muito trabalho. Então, você consegue eh exemplificar muito patentes para alguns ramos e conseguir analisar melhor a árvore aqui que tá funcionando só por Bom, pessoal, eh vamos alimentando, então.

Agora a gente tem uma série de dados e alarmes, eh que é uma bem maciça, né, a quantidade bem significativa e a gente precisa aplicar um filtro, uma espécie de diagnóstico aí de causa e claridade, né, sobre quais são os problemas que estão acontecendo na vida. É, esse tipo de processo ele enfrentou um problema de alarm flood.

É, nada mais é do que qualquer tipo de alarme, seja uma esteira ou um sensor de falha, é, ele acaba restringindo no em diversos gatilhos ali para o operador e acaba confundindo mesmo ali na hora de tomar uma decisão sobre o que está acontecendo na linha. É, para resolver esse problema a gente aplicou é, uma largura de decisão Então, e para isso a gente atribui o ID3, o C4.5

e o Cart também para fazer essa essa prioridade, né, sobre o os programas. O ID3 ele funciona escolhendo, né, os atributos com maior ganho de promoção, com base na entropia. Já o C4.5 ele evolui o ID3 e com razão de ganho para evitar viés com atributos com muita muitos valores, além de lidar também com os dados contínuos e aplicar a placa.

Já o cart, ele cria árvores binárias usando os de G.

Assim, é, como ficou um pouco mais aberto a parte da simulação, é, no simulador acabei colocando meio que um cenário para cada, para cada um dos conteúdos, que aí que na minha visão todos eram importantes. antes, mas é, o o o ele vai me mostrar aí para vocês. Esse aqui é o primeiro cenário que é da empresa que se chama MST e o RSTP. E aí se você tem a parte de cruz que eu te expliquei aqui, se você clicar aqui no anel, clica aí no anel.

Você consegue ver aqui do lado do anel o que ele faz, se tiver o rompimento ali, no caso vai ser o rompimento desse daqui, pode romper ele por necessidade. No vermelho, ele é uma porta fechada. Ele vai calcular o a outra rota aqui para baixo. E aí ele tem o diagnóstico também. Pode subir? Sobe lá para aí com o outro É, tem a telemetria aqui, que faz a parte da tele telemetria também, que faz a rajada dos quadros e aí tem a árvore AVL.

Se você Aperta na AVL, que você vai ver. Aqui você consegue ver a árvore AVL. Se você for inserir o Paint Paint Paint Paint, pode ir clicando. Pode ir clicando. Você vai ver que ela vai ir rotacionando, ela vai crescendo, ela não vai se tornar uma lista encadeada. Você queria mostrar o da larga ou o mais assim? Vou mostrar primeiro o mais recente aqui também. Você consegue ver que aqui tem os lugares que eu instalei no zero o que eu começo.

Aqui, ó, se disparar a transição, para ter um, e passa a transição e coloca aqui, e deixa a ponta para disparar a próxima transição. Disparando, chega aqui e já tira uma posição. Aqui tava três porque três tá saindo máximo. Aí fica com dois. Então, vai aparecer aqui no começo com os pés. Você vai disparar e volta aqui e aí vai pôr com uma capacidade. E disparar mais uma vez, já zerou. É que eu não consigo mais, eu não deixo parar mais, porque a bomba tá cheia.

Aí a gente já desfaz essa posição, aí já volta, pega o GPS tag e daí acontece embora. A gente tira aqui o aumento da passagem de carros. O carro que eu vou levar com máximo dele que é três, aí eu consigo trabalhar novamente colocando as peças aqui. Parando essa. É, parando essa ele já volta em cima. É a capacidade de ter três que é a máxima e depois que acaba todas as três peças que quiser, não consegue.

Esse aqui é o primeiro estado que eu falei como o estado presente aqui, já tem um modo não seguro, que a gente ama essa estado aqui. Que aí a gente não consegue, se a gente faz assim aqui. Se a gente completar todas as condições, você vai chegar no estado ômega aí que vai transbordar peças que não vai conseguir ali.

No estado ômega onde as peças transbordam, essa destransborda peças, a capacidade fica limitada, você não consegue, mas vai ficar colocando peças de peças onde não tem mais facilidade, então, já deu um estado de não de merida. Eu não consegui colocar peça, né? Já tá num num contorno de peça que não deveria acontecer. Garra, comportamentos, que é a prioridade, né? De cima para baixo da esquerda para o direito.

A cada tipo que você dá nela, que é um passo da arco, ela vai enchendo uma peça. Segunda peça de 10, a gente vai enchendo a peça 10, vai dando um tipo e vai aumentando a cada peça mais no caixa. 7 10, né? 10. Pega aqui de 10 e 10. Vai para o outro sábado e já tardo. Já tá aqui cheio. Você tem que estar rodando e vai voltar pro zero.

Se eu só der uma alarme aqui, que é o sinal vazio, por exemplo, é só uma tensão, eu tenho oportunidade, mas eu consigo voltar fixo normalmente. Já se eu dou um alarme de emergência, por exemplo, toque, não consigo, por mais que eu tente, dar um erro, pode ter um erro grave e não deixa eu você tá no chip.

Por exemplo, se o chip do vazio, ele ele não engana porque por mais que eu deixo o chip do vazio, ele vai ter a prioridade, vai ver se o valor do chip do vazio, mas você não vai conseguir sacar e vai perder a prioridade. Ou essa falha que também também é uma falha crítica, né? Deixa eu executar mais um um processo aqui. É a parte das ordens de carta também. É basicamente a parte da lista que ela vai fazer as perguntas para você, o tamanho da carta. a disposição.

E aí, é, conforme você vai respondendo, ela vai encaminhando para algum lugar. Tipo, aqui tá tá caixa 301. É uma peça É uma peça grande e uma peça vermelha, então ela vai para 301. Conforme você vai alterando, ela vai mudando. E se você tiver uma pressão de ar baixa, pode só baixa a pressão do ar, né? Ou uma corrente alta bem também. Pode baixar. Aí ela tira o valor. Basicamente isso.
