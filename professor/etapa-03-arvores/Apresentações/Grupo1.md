Pessoal, boa tarde. Iniciando aqui a apresentação do meu grupo. É, nosso projeto, né, é um cada cor aplicado a um GB logístico. E na etapa 1, nós fizemos um mapeamento das variáveis de entrada e saída do processo. Na etapa 2, nós modelamos a malha de navegação segunda de gráficos. Agora na etapa 3, a gente vai levar um pouco mais o nível e aplicar as árvores, que são uma classe especial de gráficos.

Então, matematicamente falando, as árvores podem ser compreendidas como sendo gráficos, conectores e assíclicos. Então, basicamente a ideia é partir de um nó raiz, percorrer vários vértices e de forma fechar um caminho sem ter ciclos. E porque por que que isso é útil aqui no nosso projeto?

Através das árvores, nós podemos compactar informações de telemetria, como isso reduzir, por exemplo, cabeamento, tudo isso relacionado à transmissão de dados e também é mais fácil da gente da gente setar um tempo, constante complicação entre os componentes do circuito. Porque cada vértice tem o mesmo número de opções, né, para ele transladar, para ele caminhar, então fica mais fácil a gente fazer isso.

É, na aula 19, nós aplicamos o algoritmo de Kruskal-Priem, é, no nosso projeto. Tudo isso para a gente extrair a árvore geradora mínima. Basicamente essa árvore geradora mínima, ela vai dar um fill para a gente do, das estações de recarga do, do processo. Então basicamente o AGV ele vai estar está operando ali em tempo real. Então, uma hora ou outra ele vai ter que parar, fazer a recarga e voltar. Então, o que vai dar esse feeling inteligente para a gente é a árvore geradora mínima.

É, agora falando um pouco dos algoritmos, basicamente o algoritmo de Kruskal, ele parte de uma nova raiz e percorre os demais vértices, seguindo basicamente o menor trecho possível. Então, ele vai formar um gráfico um grafo hierárquico e assim, partindo sempre do menor trecho. O frim é basicamente a mesma ideia, só que ele ordena por uma uma fila de prioridades.

Basicamente, nós implementamos esses algoritmos no no último aqui da aula 19 e a gente teve aqui uma redução significativa no cabeamento. Então, quem tiver interesse, pode olhar lá. Eh, na aula 20, nós aplicamos a codificação de RUPMA. Então, basicamente, no nosso processo, a gente tem cinco cinco estados críticos, né? Cinco instrumentos críticos que a gente precisa monitorar eles.

Só que se a gente for pensar em mais de 90%, até mais das vezes, o AGV ele opera de maneira estável, né, de maneira, é, opera tipo de maneira OK. Então a gente não precisa a todo momento utilizar esses cinco bits, um bit para cada instrumento. Então o que a gente faz é aplicar a codificação e representar o estado do AGV como um único bit.

E quando há alguma algum estado de operação anormal, aí sim a gente usa os cinco bits para identificar os alarmes. Então isso também foi, é, no verificado o notebook, quem quiser pode dar uma olhada. É, agora eu vou falar um pouco das árvores finais de decisão e a gente tem uma árvore que é estática e a outra árvore que é dinâmica e ela ajuda na nos erros.

É, a nossa árvore estática de decisão ela funciona baseado na ordem decrescente de severidade. Então a gente tem aqui os níveis que não vai dar para enxergar certo, sabe? Mas tem o nível 4, 3, 2, 1, o nível 0 é raiz sendo mais Vai ser o mais script.

É, tá, tem a fórmula que ela usa e na complexidade no pior dos casos o scan vai o o de H que é a altura da árvore que a gente deu como cinco níveis sendo do zero ao quatro, ele vai ser o O igual a cinco e o O igual a um determinístico e ele capita um a frequência a cada 10 mil segundos. Então eu vou chegar aqui mais.

A nossa outra árvore, ela é dinâmica e ela resolve o problema do historiador do escava, que ele adquire as amostras em forma crescente e em ordem cronológica crescente. E se a gente inserir chaves, é, se a gente inserir chaves crescentes na árvore binária de busca, todos eles vão cair só para a direita e isso vai gerar uma degeneração na nossa árvore.

E para a gente impedir isso a gente coloca essa árvore AVL para fazer um outro cálculo que esse cálculo aqui para corrigir esses erros. Aí ele pode tomar quatro ações. Ele pode dar uma rotação para direita, uma rotação dupla para direita, para esquerda ou dupla para esquerda.

E aqui usando o RRT, ele é complemento que a gente aprendeu no no capítulo 2, que é aquele algoritmo de de de alguma coisa assim. que, se algum objeto cai no meio de uma planta, ele não precisa aportar a missão.

Ele usa justamente esse algoritmo para ele, dar a volta, contornar esse objeto utilizando um pouco de espaço para contar com o tamanho do AVG e É, ele é ativo o planejamento local do RRT sobre o espaço livre.

E a árvore cresce a partir da pose atual, amostrando coordenadas aleatórias é pro alvo, localizando o nó mais próximo e avança o passo delta gerando um Q novo que valida o segmento respeita o raio de segurança do obstáculo. Agora na na 23, eu vou falar sobre a comunicação, é, os protocolos de comunicação entre o sistema escada e o Agile V.

Então, na planta do nosso projeto, ela vai ter conexões de fibra óptica redundante, você vai ter várias conexões. E com isso, o que que pode acontecer? Ele pode girar ciclos na rede e é, acontecer a tempestade de broadcast. E como que a gente vai resolver esse programa? Com o protocolo RSTP, que ele vai eleger um switch principal e com isso ele vai selecionar o melhor caminho e bloquear os caminhos redundantes. E por que que a gente escolheu o RSTP em vez do STP?

Por conta de uma velocidade de convergência, porque o STP ele deu em torno de 30 a 50 segundos e já o RSTP ele deu inferior a 50 mil segundos. Então a resposta é bem mais rápida. E já na aula 24, eu vou falar com Como que a rede de PET, ela vai ajudar na resolução da concorrência entre as GBs.

Então vamos supor em um cruzamento, tem dois GBs e para não acontecer colisão dos dois, a gente colocou um semáforo um semáforo de exclusão mútua com uma ficha inicialmente. Então como é que a gente vai fazer isso? Primeiramente, ele vai ser entregue a GB essa ficha, ele vai gastar essa ficha para ter um caminho dele livre e o outro bloqueado para ele passar. Aí, no final, ele vai devolver essa ficha e passar para o outro AGV.

Então, com a árvore de agilidade também, a gente vai poder verificar vai analisar essas possíveis, eh, eh, estados e verificar as suas propriedades, ou seja, segurança e eu verificar se um único AGV tá passando de cada vez, limitação para que essas fichas não criassem nada e e a ausência de dead lock, para não ter travamentos no meio do cruzamento. Pode te passar?

E agora para finalizar minha fala, eu vou falar sobre as árvores de comportamento. Primeiro eu vou explicar o o qual que é a diferença de uma árvore de comportamento e de uma máquina de estados comum. Então a a árvore de comportamento ela não não vai ser tipo uma sequência, só uma sequência. Ele vai colocar em análise a prioridade e hierarquia. Então ele vai no nosso projeto ele vai ter uma resposta de 50 Hz, ou seja 20 segundos e ele vai retornar os estados.

ou seja, falha, ou, se ele tá em andamento e sucesso. E vai ter as prioridades também, as prioridades também, que vai ser emergência, o nível de bateria, que o inferior é 20%, o desvio de objeto e a operação normal. Então, vamos supor, o adverte tá indo fazendo alguma atividade, alguma ação e acontece uma emergência, ele detecta uma emergência. Então, ele vai poder fazer essa parada e para atualizar a segurança dele.

Bom, agora continuando sobre o que o corte tava falando, eh sobre a a árvore de comportamentos, a gente chega num ponto que a gente tem um gargalo computacional, porque a gente tem um tempo todo a a câmera, eh os sensores mandando sinais. Então, a gente constrói um tempo todo o mapa do local em volta do do drone. Então, se a gente fosse processar de forma linear isso, a gente ia gastar muito o processamento.

Para poder simplificar essa parte, a gente acabou clicando CAD Trees né, que são as, é, arte de K-dimensional, tá? Então, é, e para reduzir mais ainda, a gente acabou usando o critério de poda de subárvore, que a gente faz um intervalo onde a distância é é relevante ou não para mudança de de trajetória.

Então, ele quando ele encontra uma subárvore onde não é, vamos dizer, não é eficiente, ele corta toda a subárvore, então você acaba, é, economizando muita parte do processamento. tá? Eh, E na na na na aula 27, a gente colocou a parte de manutenção preditiva, tá, utilizando o ID3 e Cart.

Eh, na aula 21, a gente chegou a comentar aqui que a gente usava uma uma parte normativa para fazer as eh as os alarmes, né? Nesse na aula 27, a gente já transformou esses alarmes realimentados pela própria telemetria do drone. Então, ela mesma faz a sua árvore ótima e compara gerando os alarmes por si só, tá? E agora a gente tem algumas partes aqui do simulador para mostrar.

Fica mais fácil de explicar. Aqui é sobre a primeira aula que eu tô contando, né, sobre os algoritmos de de Kruskal e Prim. Eh, a gente consegue ver aqui que ambos chegaram ao ao mesmo trajeto, como seja o trajeto mínimo. Eh, a gente saiu de 289 m que seriam eh o normal, né, o linear. Então, a gente aplicando os dois algoritmos, a gente conseguiu redução de 289 para 130 9, né, uns 2 m.

Eh, passando para o segundo simulador dessa parte aqui é o eh é a parte de alarmes, né, onde os bits são reduzidos, onde apenas quando eh eh o o evento ocorre, ele vai ler todos bits de de de alarme, tá?

Então, quando eles acontecem, ele vai gerar os eventos e também ele vai rejeitar quando ele encontrar alguns a situação não é que não estava prevista dentro do eh da sua árvore de decisões, né? Então, na parte três, no modo no na simulação três, a gente tem a comparação aqui do modo BCT versus ART e AVL, né, que é a eh a sequência mais otimizada.

Então, a gente pode adicionar aqui vários eh eventos aleatórios aqui e e tentar fazer rodar aqui. Ele tem perdas, né, se você quiser na na parte de pré-serviços, na verdade, aqui, ó. Ele acaba eh Deixa eu ver. Um estourando. O pessoal usou terminologia. Bom.

Bom, mas ele acaba anunciando utilizando o método ABR. Esse aqui é o é a mudança dinâmica, tá, da das trajetórias. Então, ele usa a árvore CAD3, então quando você adiciona obstáculos, ele faz operações eh automaticamente, girando para a esquerda duas vezes, direita algumas vezes e otimizando toda a trajetória.

Inclusive, né, com os simuladores que dá para verificar mais ou menos, ele entra em também a elevação do terreno, coisas do tipo, para traçar um melhor trajeto. E aí, por último, a última situação, né, que a gente comentou sobre a manutenção preditiva. Então, a gente tem vários tipos aqui de de alarme, eh tem a bateria, temperatura, temperatura, cada uma vai gerar uma situação diferente. Então, cada uma tem sua prioridade, ele é de barros diferentes, entendeu?

Da Da Do nível que tá cada coisa. Eh, tem níveis críticos, tem níveis que não são críticos, a bateria tem um nível mínimo, né? Porque é o mínimo ótimo. Então, a partir de um certo ponto ela vai funcionar e a partir de um certo ponto ele vai declarar com, eh, falha. 
