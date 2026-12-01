em valor de arquitetura em quatro tópicos: infraestrutura e rede resiliente, telemetria e segurança e estreador, verificação formal e controle de ativo e diagnóstico de inteligência de integração. Os As novas técnicas de de estrutura de árvore são nas três primeiras. Na quarta, tá o D3, o C4.5 e o Castle. Aí, primeiramente, primeiro tópico, topologia mínima em redes industriais.

Normalmente, você quer que a topologia seja o melhor possível para ele tá gasto à toa e você quer que ela tenha redundância para ela aguentar forte. Ou se for a que pode vir. Então, no primeiro caso, há jogadora mínima, mas é assim que eu te digo. Quando a gente coloca todos os oito pontos e as 13 rotas, agora foi.

E as 13 rotas, tanto o Krusko quanto o Prim, dão exatamente a a mesma topologia. E depois o RSTP. Como a gente quer evitar problema de Como que fala?

Broadcast Storm. Como você quer editar o Broadcast Storm, você não pode colocar em anel. Então para isso usando o RSTP, você coloca algumas partes da rede como discard. Assim caso ela se ponha ela pega um ponto de ponto.

E agora tópico dois, tem três segurança e torre dois. Bom, começando a falar um pouco mais sobre a nossa telemetria, aqui a gente tem uma compressão rosa com uma via de arco e de roughing. Aqui a gente pegou cinco vetores diferentes e comprimou eles para ter uma barreira de 20 mil segundos para fazer um enlace de RS 485 em 9.600 bps. Tá? Então, o que que ele vai fazer?

Como o nosso limite, é, teórico de Xeno, ele dá 90, 90% das amostras vai ocorrer no estado final de 0, 0, 0, 0. Isso tudo vai reduzir o nosso tamanho médio ali, é, para 1,1850 bits. Então, a gente tem menos 76,3 porcento, é, da, de tamanho médio do nosso, é, da nossa árvore. É, pode passar?

Ah, pode falar. Que eu acho que tá aqui que tá travado. Passou aí, desculpa. Passou? Aí. Aí aqui a gente criou duas árvores binárias diferentes. É, a árvore BDT, que é a árvore estática, ela vai fazer por nível de prioridade.

Então, para a gente ter a nossa árvore estática de por circuito por sis, é, ele vai E agora, por exemplo, se o ESD 100 for igual a 1, ele vai ativar um trip de segurança e vai travar todos os outros passos. Então, por exemplo, se a pressão atmosférica for de maior de 25%, ele também ativa um trip de segurança. Então, ela faz tudo isso com prioridades. Já o AVR, ele serve para dar uma auto balanceada.

Então, para não denegrir, vou falar dessa forma, degenerar É, o resto da árvore, a gente faz o AVL para evitar uma rotação mais rápida e a gente ter 129 vezes mais rápida a rotação e a altura dele. Tá? Pode É, deixa eu tentar passar aqui. Outro tempo travou. Nossa, voltou pro um. É, mais simples. Aqui, no CAD Bridge, o que que a gente fez?

A gente pegou todas as anomalias, todas, todos, os, os erros, tudo E a gente colocou no no espaço 4D.

Esse espaço 4D, ele vai analisar a possibilidade de cada erro e nesses erros, antes que a gente ative um trip físico, né, a gente dê uma uma ativação física, ele vai fazer toda a varredura pra gente poder identificar instantaneamente todas as consultas, todos os problemas eh em resolução do nosso circuito. Eh, pode passar?

Aqui, a gente vai passar para a parte do aplicação formal, então, tirando um pouco da parte de dados, assim, não é só um dado final agora, é um pouco mais a parte prática do que a gente vai implementar no nosso circuito.

Já com o F5 que ele, sem massa de novo, ele volta a me olhar a água só com o filme no vídeo.

Bom, aqui finalizando a minha última parte dos slides, eu vou falar um pouco da da rede de back aí do Carpe Miller. Eh, se você analisar aqui todo nosso circuito, eh que a gente montou aqui, a gente tem dois cenários. Então, um cenário vai ser sem controle e o outro cenário vai ter um controle pra gente não ter tantos problemas.

Se a gente não tiver o controle, aqui no P4, a gente tem um sinal de ômega e esse sinal de ômega, mais nada nada menos, ele vai representar uma sobrepressão no nosso circuito inteiro. Então, ele não vai ter uma drenagem nessa sobrepressão e ele vai comprometer todo o nosso circuito.

Com a parte de controle, então, tendo um lugar complementar do P6, a gente vai conseguir fazer eliminar esse símbolo de ômega para ele ligar na antizer dead blocks e não comprometer o nosso circuito com essa sobrepressão. Eu vou passar a palavra agora para o Nél.

Ah, não, não, perdão. Esse aqui é Perdão, perdão. É, só dando uma trégua resumida, já que esse aqui ele é um tópico recorrente na na apresentação.

É, a nossa explicação rápida na trajetória SAEJ 2601, é, num pequeno dinâmico RRT, então ele vai pegar todo todos os nossos passos, principalmente o Tiler, que é a parte mais importante nossa no quesito desse tópico aqui, é porque o Tiler ele é atrapalha muito toda a nossa malha de circuitos.

Ele atrapalha muito se não tiver ele com a a norma do a norma do SAE J2601, ele identifica que a gente tem que ter o Tiler de menos 40 graus Celsius ou igual. E se não tiver, ele vai descartar um monte de ramos inseguros, porque o Tiler ele vai ficar sem ele, ele vai causar um efeito que vai simplesmente, é, estragar toda parte de pressão do nosso circuito. É, o nome do efeito é Joule-Thomson, entendeu?

E daí a gente fez toda essa identificação com a a pequena dinâmica RLT. Pronto, agora sim, eu vou. É, a gente utilizou a behavior tree para controlar o nosso sistema, então ele lê o o as condições por se liga. por ciclo e consegue parar ou parar algum processo se precisar.

Então, na condição normal, ele mantém esse esse HAX 201 em -40° e a liberação por até 70 bars, 700 bars. Só que se ele identifica um erro no sensor AT 101, aqui chegando a 34%, que é maior do que o limite, 25 % ele já ativa o trick de erro.

É, aí agora falando de diagnóstico inteligente e integração, a gente Pode passar. A gente utilizou A gente testou os três e de três, o C4.5 e o CART. E o melhor teve um melhor desempenho no nosso sistema foi o CART.

E ele consegue tanto identificar uma falha a temperatura, aqui está maior do que a 55.9 graus Celsius e também uma sobrepressão estando acima de 381,8 bar. É, aqui a gente utilizou as nove técnicas de árvore, executando tudo junto para ela validar o caminho.

Então os os dados foram passados por rede, eles são comprimidos, protegidos e avaliados. E aí depois eles são armazenados e conseguem diagnosticar alguma falha crítica, alguma anomalia ou alguma falha.

Aqui a gente fez um cenário testando dois erros simultâneos, uma um erro de comunicação com uma fibra óptica apertada e um vazamento de hidrogênio. E aí a gente percebe que o nosso sistema consegue sobreviver com essas duas falhas. Então, é é tendo abaixando o dado de uso de rede, o uso da banda por em 70%.

E é é abrir, eu não sei se abrir ou fechar o CXB 301. E aí o CAD detecta o desvio e o cart é é conserta o E é isso. E agora com isso. É. É que não tem muita gente fazendo aqui na sala, eu acho.
