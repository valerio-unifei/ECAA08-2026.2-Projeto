Boa tarde. Boa tarde, gente. Tudo bem? Meu nome é André. Hoje a gente vai retomar o nosso projeto da planta de biodiesel e agora a gente fez algumas melhorias nele, que a gente vai fazer até aqui hoje. Só para dar uma retomada do nosso processo faz, a gente uma planta de biodiesel e a gente está dividindo ela em quatro setores. O primeiro, a gente tem a parte que a gente armazena o metóxido de óxido que vão formar o metóxido, é a segunda parte dele.

É o reator que vai fazer a mistura desses dois componentes, uma temperatura controlada, na terceira, ele vai fazendo a destilação do diesel aí no sereno e a quarta parte dele, a gente vai dividir, a gente faz a purificação do diesel. Esse é o sumário do que a gente vai falar hoje para eles terem mais um pouco de conhecimento.

Eh, primeiro problema que a gente atacou é para fazer a ligação entre todos os componentes com o barra muito estado. Até, antes, a gente estava ligando todos os pontos entre si e agora a gente queria otimizar isso para reduzir os custos do projeto, né? E para isso a gente adotou a estratégia de fazer um ciclo em que cada ponto se liga com o outro uma vez só e todos os pontos estão ligados entre si.

Com isso, agora a nossa nova ligação, que antes era de 318 m, caiu para 111, uma diminuição em economia de 65% do projeto. Antes a gente usava 14 arestas para ligar tudo. E matematicamente a gente conseguiu fazer a melhor ligação possível, que agora estão com sete arestas e a gente teve uma economia de 207 m na ligação dos barramento. Para isso a gente usou dois tipos de algoritmo, Kruskal e o Prim.

O Kruskal ele primeiro ordenou todas as distâncias entre todos os verts do maior para o menor, e ele aplicou também esse algoritmo do Union Fight, que ele analisa assim, na hora de ele fazer ligação, ele já tem já tem algum outro ponto ligado com ele, para ele não fazer ligações redundantes. É, e também a gente usou o print, que dá já para mais uma implementação no campo, para você conseguir ligar todos sem fazer deixar nenhuma ilha isolada.

Então, você parte de partir de um ponto que a gente escolheu o nosso como campo, e a partir dele você vai ligando todos os outros pontos que você quiser. A gente também quis resolver um problema de sobrecarregamento de dados na rede. E antes a gente estava com muitos A gente tinha mandava 5 bits a cada uns 20, 40 milissegundos e só acabava a sobrecarregando a gente.

E para a gente dizer isso, a gente aplicou o algoritmo de Huffman, que a gente adaptou o seguinte princípio, que é 90% da do tempo dessa planta, provavelmente vai estar tudo normal, menos a gente mandava 5 bits, todos valendo 0 para indicar que está tudo certo. E com o algoritmo de Huffman, a gente vai mandar 1 bits só, que é o 0.

Com isso, o que eu disseram 5 bits por segundo quase, a gente acabou caindo para 1.18 bits por segundo e a gente conseguiu se aproximar mais do valor matematicamente possível que era 0.64 bits por segundo. A gente teve uma redução de 76% de informações não dadas e para a gente garantir que tudo ocorra de maneira correta, a gente fez do modo practical sweep.

que todos os códigos que indicam alguma coisa, nenhum deles vai começar com 0 e 5 ou 1, como vocês podem ver, para quando a o processador receber o 0, ele já sabe que está tudo certo, não precisa estar analisando mais nada. Com isso a gente vai mandar mensagem que é o cabeçalho 0 a 5, o tamanho dos bits que a gente vai mandar, vai variar de 1 até 5.

Ah, o que efetivamente a gente quer mandar se está tudo certo, o que está acontecendo, qual o problema que deu e a gente também coloca no final, esse CRC 16, que ele indica a qualidade do sinal que chegou para a rede para não mandar um bit errado ou não e quando esse valor que tem uma falha, ele vai acionar uma flag para os operadores poderem saber.

É, o nosso projeto a gente sobre as áreas queimadas, a gente usou três. A primeira é a BDP de um equipamento, que ela vai verificar é o reator aqui de R200 pela, pela prioridade. Então, primeiro a segurança, sobrepressão, é, a temperatura, o metanol e o nível do tanque também.

A segunda que a gente usou é a AEP, é, ela vai verificar a lógica boliana no CLP. Então, ela só vai ligar o o aquecedor se o resfriador e o agitador tiverem ligados, tiverem ativados. E a última é a BL a exploradora de água.

Que ela ela é onde guarda os dados dos sensores, então ela faz um balanciamento para Para ficar mais balanceado, você precisa ser mais rápido com o sistema, já que a consulta é uma faixa de 1 9 9 9 9 9. É, a usando o RT, a gente usou para verificar a rota do nosso robô.

Então, para eh com o RT, a gente primeiro verifica a segurança, ou seja, para ele ir da junta ao controle que é a R 200, ele precisa passar por alguns obstáculos, então ele ele vai desviar dessas desses obstáculos como balões e outras pessoas que podem interferir, e eh eh garantido essa segurança. Então, ele também usa as normas que é de espaço para para não ocorrer perigo.

Para Para ir calcular essa essa questão de distância, para ir eh desviar dos seus obstáculos, ele usa o viés de peronóia. Então, ele, ele verifica a os danos livres e consegue percorrer essas rotas. É, uma uma outra característica do RNT é que ele ele otimiza o tempo e consequentemente a rota.

Então, ele ele tem essa característica de otimização de tempo.

E por por último, a gente usou protocolo que ele vai garantir os dados entre o CPF e o Não é nossa culpa, que é que que se fala, mas eles se comuniquem de maneira maneira melhor, do certo?

Porque assim, se a gente usasse um um STP normal, a partir do momento que tivesse um documento de um carro, por exemplo, é, eu acho que não, acredito 40 dias vai ser em 40 segundos mais ou menos. Isso, é, ativaria o WhatsApp do CEP e cancelaria a bateria da água. Então isso tem um problema.

Por isso que a gente está usando o RSE, que gera um algoritmo de 0,5 segundos, mais ou menos, que tem um sistema que mais rápido dá o WhatsApp do CEP.

Bom, para verificar a lógica formal do nosso sistema de acesso, a gente construiu uma rede de Petri com 13 lugares e um 12 transições e aplicamos a árvore de de comportamento pelo algoritmo de Karp-Miller. Bom, o algoritmo mostrou para a gente que a ausência do ômega, ele é zero, então isso garante que a rede não é limitada. Com isso a gente pode aplicar todos os conceitos da rede.

E os P invariantes, eles depois disso os P invariantes ele mostrar mostrar para a gente E é impossível você abrir o tanque de diesel junto com o tanque de óleo diesel, o que mostra claramente que se alguma coisa acontecer, é uma falha no processo. E com isso o ciclo de batelada que se fecha de forma estável.

Passando para as árvores de comportamento, a a a uma vez de você trabalhar com máquina de status, a gente consegue ver a diferença. Quando você usa máquina de status, para você adicionar um erro nela, para a cada estado que você tem no processo, você tem que adicionar mais um margem de transição. O que aumenta muito a sobrecarga do seu processo.

Com uma hardware free, a gente construiu o ramo esquerdo do nosso processo como o ramo de erros. Então, a cada 50 milisegundo, ele vai checar esse ramo e toda e ele retorna o valor.

Quando esse valor der positivo, ele vai ignorar o plano direito do processo que é o ramo onde todas as coisas funcionam e vai levar a árvore para o lugar seguro e vai parar todos os estados de transição da cancela tudo que tá acontecendo dentro do processo.

Falando um pouquinho sobre o cadetrio. Esse daqui foi uma árvore binária que implementou, né, correspondente à árvore número 26 e ela funciona da da seguinte forma: ela é uma árvore binária, assim como já dito um pouquinho atrás como as outras, e ela funciona pegando o os os pontos, né, e dividindo eles exatamente na metade com forma mediana. Então, ele pega um ponto, metade fica para um lado, os menores, né, e a outra metade fica para o outro.

Ela funciona assim, organizando tudo em dimensões. O que que seriam as dimensões? Seriam as as variáveis, né, que a gente estaria trabalhando. No caso aqui, a gente usou ele em dois cenários diferentes. Um para o nosso reator R-200 e o outro para o nosso robô RRT que foi falado agora com o clavidore, no que tange a nossa aula 22.

Sobre o o reator nosso, a gente usou quatro dimensões de temperatura, pressão, nível e a parte referente à vaporização do metanol, como cada uma trabalha numa unidade de engenharia diferente, né? A gente passou por uma normalização Z-Score para conseguir fazer com que todas trabalhem em conjunto sem misturar elas e para fazer isso, né, a gente usou o que é chamado de poda geométrica.

A gente pega o valor atual da leitura, né, do dos sensores é e subtrai dele um limite de corte, uma faixa de corte. Se esse resultado do lado. For menor, do que a menor distância que a gente já tem, ele passa a adotar aquilo. Isso que serve muito mais para a parte de diagnóstico inteligente e auditável. Então, não sei se que nem eu falei, né? Ele sempre divide na mediana.

Toda vez que ele passa com essa forma geométrica, ele acaba eliminando um braço inteiro, metade do das possibilidades. Isso faz com que ao invés eu ter que sempre percorrer todas as linhas, né? De um histórico de de eventos, de outras coisas, eu começo cada vez menos, eh a cortar eles, né? Esse processo corta geralmente 70 a 90% de todo estoque, sem eu nem ter que precisar passar por ele.

No caso nosso do robô RRT, isso faz com que, ao invés dele fazer um um percurso dele, né, pela fábrica em o vértices, né, ele passa a ter um tempo logarítmico, que é um dos maiores tempos que a gente consegue alcançar aqui.

Falando um pouquinho também sobre as áreas de decisão, a gente trabalhou com três, a ID3, C4.5 e a CART usando o índice de Gini. Uma é a evolução da outra. A que nós realmente usamos aqui na parte de automação e a parte industrial é a parte de CART, mas não tem como trabalhar com ela sem trabalhar com as duas primeiras. A primeira delas, né, é o ID3. Como que funciona ela?

Ela é no no contexto da nossa automação é muito mais base teórica de tudo. Ela pega todas as os sensores, todas as informações que a gente tem e com base nelas, ela mede o grau de entropia e também o ganho de informação que os bits trazem. Então, ele pode ele diz para a gente, né, com base em tudo que a gente recebe, em qual estado, é, entre aspas, né, em qual estado do nosso processo de está?

A gente tá operando de forma normal, se teve, no caso nosso, né, a gente tá dividindo em quatro. Algum vazamento, uma cavitação, uma aí do o lição instantânea é causado pelo metanol, né? Quando ele passa do contribuição dele, tudo vira instantaneamente vapor e causa aumento de pressão. Então, ele consegue com base nisso medir e ver se algum sensor tem alguma informação que é realmente relevante para ditar esse estado. Só que a gente tem um problema. Ele não consegue trabalhar com variáveis contínuas.

Então, a gente também usou, né, o C4.5, porque daí ele pega aquele ganho de informação do ID3 e começa e divide pelo tamanho do da informação do nosso sensor. Por exemplo, o sensor de temperatura, ele pode trazer uma informação em 8 bits, né? 1 byte para representar um valor de temperatura. Ele pega lá o ganho de informação referente ao sensor e divide pelo pelo tal o comprimento, né?

Do do dado dele, permitindo é isso aí é chamado né de razão burgan, permitindo que a gente consiga fazer a mesma coisa, só que agora para variáveis contínuas. Só que o que importa porta mesmo para a gente, é o card. O card ele mede o quanto que as classes, né? É, o normal, o vazamento, a cavitação, a evolução instantânea estão misturadas.

O quanto que somente sabendo os sensores eu consigo falar, tá, com base nesses valores de sensores eu estou tendo vazamento, estou tendo uma cavitação. Ele pega isso daqui, né? Ele usa o índice de gini, que é aquele no caso nosso, né? A gente conseguiu o 0.700, indicando que tudo estava as classes estavam muito misturadas.

Mas ao aplicar o cart, a gente conseguiu diminuir o 0,300, conseguindo realmente agora dividir as classes de com base nos sensores, permitindo 100% de aturação com com base só nos sensores, a gente tem certeza de qual classe que não está. No caso, né, vale mencionar que o cart, ele tem uma exportação direta de IRX e ELX, porque o método que ele funciona é puramente aritmético.

Então, por somos e subtrações. Isso faz com que ao final ele consiga transformar toda essa lógica em uma lógica de ser e se não. Isso faz com que a gente consiga implementar diretamente no nosso CLP, nossa IHM, no supervisor iscado, fazendo com que a gente tenha pleno controle e ciência do que tá acontecendo.

Porque ao contrário de alguns modelos de linguagem, né, que a gente tem uma caixa preta, a gente não sabe direito que funciona, aqui no caso nosso do da área dessa área de questão que a gente adotou, a gente acaba tendo completa noção de tudo que que tá acontecendo.

Falando um pouquinho sobre toda a validação, a gente fez aqui, coloquei aqui uma tabelinha com algumas coisas que a gente foi falando, é, que a gente fez, mas eu vou abrir agora o nosso simulador web para demonstrar eles.

Aqui a gente tem nosso simulador web, que está lá no nosso setor de desenvolvimento, e eu vou fazer alguns testes com ele. Eu separei o teclado mouse, aqui. Ele tem algumas etapas, né? O primeiro método que eu vou fazer é o que o André falou, sobre a árvore geradora mínima de trust ou e-pin. do prim.

Aqui, quando eu clico para verificar tanto o trânsito quanto o prim, eu percebo que ambos os tabus convergem para 111 m, que foi o que ele falou, dando uma economia de 150 65,09%. Para a gente avaliar, né, dos 318 m que a gente tinha modelado lá na etapa 2.

Falando um pouquinho sobre o teste de Rushmore, quando, por exemplo, eu venho aqui e se um uma sobre-tensão, ele vai pegar o S485, né, que tinha o endereço 0 x 95 que eu tinha falado e com base de o CRC 16, ele acaba reduzindo a banda de comunicação em 76,30%.

Falando aqui sobre o as aulas 21 e 23, né, com principalmente com RSTP, eh quando a gente se muda, por exemplo, um corte na fibra nossa, aqui a gente apresenta tudo aonde é que eu acho, quanto tempo que ele demorou para reconhecer a falha e quanto tempo que ele demorou para restabelecer a conexão sem perder a a conexão com o CLP, né, sem sem derrubar ele.

E por um dos últimos, né, a parte de do robô, usando tanto o CAD PILI, quanto o que foi falado pela Vitória, ele sempre age um um caminho mínimo, né? usando as armas de decisão, para tentar chegar no ponto que ele tá até o Qual que é o ponto que ele tem que chegar? Até o reator, sem encostar em nenhum objeto, sem encostar em nada.

Aqui, dá a de perto, é o que o Gabriel tinha falado, né? Se eu tentar injetar glicerina e metanol ao mesmo tempo, a gente tem que ter uma um bloqueio, que foi exatamente o que aconteceu aqui. Ele percebe isso, faz um um faz um trabalho, um bloqueio, né? E impede com que essa ação aconteça por meio de um um variando.

Por fim, também, né, trabalhando com o CAD Tree e o Perhaver Tree, quando eu simulo, por exemplo, uma uma condição de evolução rápida, ele consegue, primeiramente, detectar ela, ele já fala também qual o sensor que apontou isso e também, por último, opa, e ele reconhece que está no no regime crítico. Certo? Deixa eu voltar aqui para cá.

Em simples e dos resultados novos, a gente acabou com essa etapa 3 aqui com com a parte de artes, reduzindo o tamanho da da tubulação de 318 m para 111 usando Ruston e Prim. A gente conseguiu diminuir a banda de 76,30% usando Ruftek.

A gente conseguiu ter zero dead locks usando principalmente a rede de PET e a gente conseguiu ter uma 100% e um diagnóstico inteligente e aturado, usando card de triagem e card já jogando diretamente no CRP.
