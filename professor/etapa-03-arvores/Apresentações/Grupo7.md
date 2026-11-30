Bom, boa tarde. A gente é do grupo 7. A gente veio apresentar agora nossa etapa 3, que é a automação de controle industrial. Então a nossa nossa titular é estruturas em árvore aplicadas, a fábrica automatizada que a nossa é a fábrica de passaporte. A gente dividiu nessa nessas etapas aqui para a gente estar falando estar apresentando, né?

Então a otimização, o cabeamento, a compressão de telemetria, indexação de sensores, de navegação AGVS, redutante redutante de de rede, né, da internet e verificação formal da linha de produção. Então, primeiro começando aqui na parte da arquitetura do projeto. Eh, a primeira que a gente destacou é infraestrutura física, que é a parte da interligação mínima dos cabeamentos.

Então, tanto de cabeamentos quanto eletrodutos de toda nossa fábrica em todas as nossas etapas. Então, no Siri Jamundain, no torrador, no moinho, misturador, a prensa e também o embalador, que são todas etapas do nosso nosso processo, né, para que tenha uma integração mínima e aí a gente acaba usando crucial e premium, né, que a gente vai falar um pouquinho deles depois também.

A parte de dados e telemetrias também com rúbrica e árvores binárias, eh aqui entra muito a parte de compressão de loss less, de loss e scales, que loss less é uma parte de é uma questão de você comprimir, né, os dados sem que tenha perca de dados, então tem uma compressão mais mais efetiva ativa, digamos assim.

E também uma busca rápida de alarmes e tags e instrumentos por setor da fábrica, para que todos os alarmes, todas as tags sejam habilitados e sejam também, é, tenha essa, tenha essa busca mais rápida, né?

A parte também três é a parte de logísticas de redes, então mais focados aí a parte de desvios dinâmicos e obstáculos do, dos AGVs, que são os robôs de inspeção lá que a gente apresentou na etapa dois, no chão de fábrica de rede e também a parte de internet, que é a parte de loops e rede de rede de rede.

A parte quatro é a parte de controle formal, então é que entra as árvores de redes e árvores em redes de de Petri, sei lá, é, que entra na parte de verificação então de atingibilidade e cobertura para evitar os evitar os dead locks, que dead locks são aqueles intertravamentos, né? Que uma um processo não pode rodar duas duas assim precisa, né?

colocar duas coisas ao mesmo tempo para funcionar, se uma funcionar e a outra não funcionar não funciona. Então tem esse travamento para que possa evitar esse descontrole dos fios intermediários. Aqui é a parte de otimização e cabeamento da da planta com o Crucial e Prime. Então, a primeira parte é a parte de modelagem, né, da nossa da nossa planta.

Então, a gente definiu um objetivo claro que é para conectar todos os painéis seria ver, né, de todas de todas as nossos processos e com o menor comprimento total de cabos.

Então, para que a gente tenha para que não fique muitos cabos na nossa planta, para que não fique cabos sobrando ou cabos a mais, a gente utilizou o algoritmo de crush, para ele ordenar os trechos possíveis entre máquinas, então, dividir ele em custos, em distâncias, para que possa ser realmente efetiva essa parte de cabeamento e também adicionar as conexões mais baratas, eh para que não fique muito caro também esse esse processo.

Aí a gente fez também o algoritmo de Prime, que ele expande a rede a partir do quadro geral série de trimestre. Então incorporando cada passo de equipamento mais próximo. Ele é o que vai fazer essa parte de expansão da nossa rede para que a gente possa mesmo delimitar todas as áreas e possa trabalhar aonde aonde tenha mais mais processos, vamos dizer. Aqui é a parte do impacto técnico operacional.

Então na topologia de árvore, a gente percebeu que a gente a gente tem oito de setores principais na nossa sala e sete é trechos principais que para que a gente pode estar ali para estar eliminando esses loops físicos da dos necessários.

A gente notou uma redução de cabos, porque ele ele minimiza, né, os gastos de cabos que a gente tem que usar a mais e também cabos industriais ligados que por ser cabos industriais eles são muito caros, então ele vai vai eliminar um pouco disso. As calhas metálicas e também as freios de sinal. Então, é mais essa redução de custos para para nossa planta. E também a comparação de uso, enquanto crucial, crucial, né?

Ele destaca-se mais para plantas espaçadas com restrições físicas, o prime é mais para eficiente lá um layout denso. Então, mais para onde todos os setores tem multiplanos como a nossa nossa planta, né?

Então, a gente a gente atua também com aquele algoritmo do aquele aquela metodologia do vizinho mais próximo, né, para estar fazendo com que a gente possa ter eh menos menos cabimento, possa usar menos as coisas, menos as coisas desnecessárias para que a nossa planta rode com mais eficiência. Ok.

Basicamente durante o processo de automação, durante o processo de trabalho da fábrica, você tem muitos sensores, consequentemente um volume muito grande de dados, aí para fazer a telemetria você tem um volume muito grande de informações, porém muitas delas são repetidas.

Por exemplo exemplo, como você tem uma leitura constante, informações constantes, por exemplo, operação normal, temperatura estável, dentro do limite, todas essas coisas possuem um volume de informações que ao longo do tempo pode começar a causar problema. Por isso, a ideia do algoritmo de Google, nesse caso, seria comprimir essas estados normais.

Por exemplo, ao invés de você dizer todo o conteúdo texto da situação, às vezes você só coloca P1 ou POK, você comprime, que diz ainda a mesma coisa, mas você não precisa sempre dizer muita coisa. Já situações mais raras ou situações que não deveriam acontecer, aí você tem espaço, você tem opção de colocar mais informações sem comprimir o fluxo de dados.

Já no caso de buscas, você que através de uma padronização já existente pela I30, você consegue classificar qualquer coisa dentro da fábrica com codificações já pré-estabelecidas. Porém, se você simplesmente colocar uma lista, você tem que ir sempre buscando e lendo toda a lista sempre que você busca alguma coisa.

Porém, com a codificação desse modelo, é possível você construir uma árvore que vai se expandindo conforme algumas informações você vai colocando. por exemplo, você coloca um t inicialmente, você já sabe que é relacionado à temperatura. Você não precisa ter que ler a parte de pressão, ler a parte de volume, você só precisa ler as informações devido à temperatura. Aí se você colocar a o t de novo, você já sabe que reduz ainda mais.

Aí tem menos setores, já começar, já sabe que é o transmissor. Aí você coloca um mais específico ainda, aí fica muito mais fácil você você buscar, muito mais fácil que você pesquisar e muito mais rápido, já que a busca é arrombado. Nessa mesma ideia de árvores, não só para busca, é possível fazer árvores de caminhos.

No caso o RRT, você simplesmente dentro do da fábrica já mapeada e ao sortear pontos importantes ou pontos quase aleatórios dentro do desse mapa é possível através do do os algoritmos, dá uma otimizada melhor na viagem dos dos AGVs e qualquer outro objeto ou máquina que precise fazer esses caminhos.

Já que não só você já tem um percurso ótimo, você ainda tem um segundo percurso ótimo que acaba levando em conta o cotidiano, pessoas passando, máquinas passando, outras máquinas passando que o os algoritmos algoritmos anteriores não levavam isso em conta que são as modificações menores. Basicamente isso. Bom, falando agora um pouco sobre STP e NSTP.

Para garantir que a operação da fábrica ela não pare quando um cabo se romper, nós podemos utilizar uma estrutura de anel. O problema dessa estrutura de anel é que a mensagem ela fica circulando em um loop. Então é aqui que entra o STP. Ele cria caminhos alternativos para que criar uma uma espécie de árvore sem loop. O problema do STP clássico é que ele leva até 50 segundos para identificar a falha e ligar esses caminhos. Então é por isso que a gente adota o RSTP.

Ele em menos de 1 segundo consegue identificar essa falha e assim ligar os caminhos alternativos, fazendo com que o escada continue funcionando mesmo quando há esse comprimento de cabo. Na próxima etapa nós pegamos a linha de produção da paçoca e transformamos em estados lógicos. Então a dosagem de cada ingrediente, a prensa, a moagem e a embalagem. Nós utilizamos a árvore de atingibilidade, justamente para mapear todos esses estados lógicos desde o início.

Para os pontos onde nós temos uma despejo de produto que não tem limite, nós utilizamos a árvore de cobertura. Essa árvore de cobertura, ela marca esses pontos justamente com o ômega para que a gente evite fazer uma análise infinita.

Assim nós conseguimos um processo que é ausente de dead locks, então não tem intertravamento, por exemplo, entre a prensa e a esteira, tem, é, evita essa questão de transbordo, justamente pra gente marcar esses pontos, onde tem um espelho sem limite, evitando que a espreita ou que a alguma selagem, ela fica com a capacidade máxima e também tem a questão que tem uma operação contínua.

Então, todos os processos continuam funcionando e caso haja uma parada por manutenção ou por limpeza, nós garantimos que a fábrica ela volte no ponto de início no processo. Essa tabela ela traz um resumo do que nós apresentamos. Partindo com o processo da AGM, nós utilizamos nos cabos para ter o benefício de ter o menor custo. O algoritmo de routing nós utilizamos nos dados para ter uma economia de armazenamento. As árvores binárias nós utilizamos nos sensores para ter uma consulta mais rápida.

O RT nós utilizamos nos carros autônomos para e há obstáculos. Os protocolos RSTP nós utilizamos na rede para evitar essa parada por movimento de caos e a ar de teto nós utilizamos na lógica para evitar essa questão de intertravamento e também do transbordo.

Agora eu vou apresentar um pouquinho do nosso simulador porque basicamente tudo que tudo que foi falado na apresentação é aqui é a rede de comunicação entre os setores da fábrica. Nós colocamos cabos extras caso ocorra algum, arrebente, alguma coisa e para a empresa não, não parar.

É, nós também colocamos é um cabo de fibra direto para a expedição, deixando a rede ainda mais rápida e mais segura. Caso ocorra alguma coisa, esses daqui são os cabos de é, para substituir os que foram quebrados.

Ah, agora nós temos também essa essa árvore que é como se fosse um checklist rápido de coisas que vão acontecer antes do nosso processo iniciar. Então, por exemplo, o purga tem que estar ligado, ele não pode estar, o exaustor não pode estar desligado, o gás não pode estar aberto. Então aqui é como se fosse um checklist de segurança rápido e seguro para que o nosso processo ele consiga funcionar.

E nessa parte aqui, a gente a gente tem todas as o histórico, né, de que cada coisa tá acontecendo. O simulador mostra todos os caminhos possíveis para que o forno nunca fique travado ou no meio do processo não acumule um pouco de de material, de amendoim, toda essa essa questão. E por último, tem a telemetria que foi comentada.

Eh, o computador do forno, ele manda relatórios para a sala de controle a cada 10 segundos. Então, Isso gasta 500 bits.

Com o método de Com o método que a gente coloca aqui, é, nós damos um código bem curto, de 0 a 10 0 0 1, porque com isso esses códigos eles vão mandar pro pro sistema de controle e com esse sistema, essa esse sistema ele vai diminuir a quantidade de bits que é enviado, diminuindo o pelo 74% de redução na parte de controle, na parte de envio de sistemas ou de perdas e se era parada, sobre sobre tensão, sobre temperatura, perdas, toda essa parte.

Então, com a nossa telemetria, ele conseguiu diminuir 74% de como era antes.

Calma aí, calma aí.
