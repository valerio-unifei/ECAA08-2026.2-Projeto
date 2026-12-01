# Prompt Principal

Context: https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/tree/main
Atue como um professor de matemática discreta, este é o repositório do professor.
Avalie os repositórios de 9 grupos de alunos com as seguintes informações:
- o endereço dos repositorios dos alunos está no arquivo "professor/20262_grupos_repos.json"
- analise apenas a pasta "etapa-03-arvores" desses repositórios
  - veja se cumpriu com o enunciado no repositório do professor "README.md"
  - verifique incoerencias ou descomprimento do enunciado
  - gere uma nota de 1 a 10 para os repositórios de cada grupo
- veja as apresentações na pasta "professor/etapa-03-arvores/Apresentações" nelas avalie:
  - incoerencias em relação aos repositórios
  - informações incorretas sobre a teoria
  - informacoes incorretas sobre a aplicação
  - forneça uma nota de 1 a 10 para a apresentaçao de cada grupo
 
# Avaliações

## GPT-6.1 Terra

Vou confrontar o enunciado com a etapa 3 de cada grupo e, separadamente, verificar as apresentações e suas afirmações teóricas e práticas.

O enunciado exige busca de tags, hierarquia de alarmes e algoritmo de trip; vou distinguir esses requisitos dos demais tópicos estudados e verificar o que está realmente implementado.

Encontrei diferenças importantes entre presença de notebooks, implementação dos três entregáveis e afirmações feitas nas falas; estou conferindo os casos concretos antes de atribuir as notas.

### Avaliação

As notas são **propostas**, baseadas na análise estática das pastas `etapa-03-arvores` e nas transcrições das apresentações. Os notebooks não foram executados; portanto, resultados e tempos anunciados não foram confirmados experimentalmente. Trechos possivelmente afetados pela transcrição foram tratados com cautela.

Para os repositórios, atribuí até **2 pontos** a cada critério: busca de tags; hierarquia e supressão de alarmes; trip; consistência e evidências; abrangência e documentação. Busca por *timestamp* recebeu crédito parcial, mas não equivale à busca pelo identificador da tag. Priorizar uma ação também não equivale, por si só, a suprimir alarmes secundários de forma causal.

| Grupo | Tags | Alarmes | Trip | Consistência | Abrangência | Repositório | Apresentação |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0,5 | 0,5 | 1,5 | 1,0 | 2,0 | **5,5** | **5,5** |
| 2 | 2,0 | 0,5 | 2,0 | 1,5 | 2,0 | **8,0** | **6,5** |
| 3 | 0,5 | 0,5 | 1,5 | 1,5 | 2,0 | **6,0** | **6,0** |
| 4 | 0,5 | 0,5 | 1,5 | 1,5 | 1,0 | **5,0** | **5,5** |
| 5 | 0,5 | 0,5 | 1,5 | 1,0 | 2,0 | **5,5** | **4,5** |
| 6 | 0,5 | 0,5 | 1,5 | 1,5 | 2,0 | **6,0** | **7,5** |
| 7 | 0,5 | 0,5 | 1,5 | 1,0 | 1,0 | **4,5** | **5,5** |
| 8 | 0,5 | 1,5 | 1,5 | 1,5 | 2,0 | **7,0** | **6,5** |
| 9 | 0,5 | 0,5 | 1,5 | 1,5 | 2,0 | **6,0** | **6,5** |

### Parecer por grupo

**Grupo 1.** A [aula 21](https://github.com/LuizFellipiFreire25/Projeto-ECAA08/blob/c7bb93e/etapa-03-arvores/aula_21_arvores_binarias.md) contém trip por prioridade e histórico AVL, mas mistura grandezas e tags: por exemplo, associa LiDAR a pressão em bar e vibração a concentração em ppm. O README também indica um validador que não está na pasta. Na [apresentação](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo1.md#L9), Kruskal é descrito como se partisse de uma raiz; ele ordena arestas e evita ciclos. A fala também associa rotações à KD-tree, confundindo-a com AVL.

**Grupo 2.** A [aula 21](https://github.com/poggerssLL/Automatica---Grupo-2/blob/f77100a/etapa-03-arvores/Aula%2021%20-%20%C3%81rvores%20Bin%C3%A1rias%20-%20code.ipynb) implementa tanto índice AVL por `(setor, tag)` quanto trip e registro de falhas simultâneas. Entretanto, esse registro preserva os alarmes, em vez de demonstrar supressão causal. O [README](https://github.com/poggerssLL/Automatica---Grupo-2/blob/f77100a/etapa-03-arvores/README.md) ainda marca Petri como reservado, embora seus arquivos estejam presentes. Na [fala](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo2.md#L13), atribuir o menor caminho ao RRT básico é incorreto; a afirmação de alarme suprimido também contrasta com o barramento do notebook.

**Grupo 3.** A [aula 21](https://github.com/GuiCastro7/Grupo-3---ECAA08/blob/b748433/etapa-03-arvores/Aula%2021%20-%20%C3%81rvores%20Bin%C3%A1rias%20-%20code.ipynb) apresenta trip e buscas temporais AVL; não identifiquei índice por tag nem supressão causal. A [apresentação](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo3.md#L21) trata ω como indicação genérica de erro: na árvore de cobertura, ele representa crescimento ilimitado de uma componente, cuja interpretação depende do modelo. A simulação mencionada não foi verificada fora da pasta avaliada.

**Grupo 4.** A [aula 21](https://github.com/felipeconradovidal/SCADA-Core_Automatica_GRUPO4/blob/9d17286/etapa-03-arvores/Aula%2021%20-%20%C3%81rvores%20Bin%C3%A1rias%20-%20code.ipynb) demonstra trip e histórico; faltam evidências de índice por tag e supressão causal. A pasta contém materiais das aulas 19–24, mas não das aulas 25–27. Na [apresentação](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo4.md#L43), a ausência de travamento é apresentada como prova para o projeto físico; a análise de Petri comprova propriedades **do modelo e das hipóteses**, não automaticamente da planta real.

**Grupo 5.** Há [trip e histórico AVL](https://github.com/igorfantucci/Aula-Automatica---GRUPO-5/blob/1269216/etapa-03-arvores/Aula%2021%20-%20%C3%81rvores%20Bin%C3%A1rias%20-%20code.ipynb), além de materiais das aulas 19–27, mas não identifiquei busca por tag ou supressão causal. Na [fala](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo5.md#L9), Kruskal foi descrito com ordenação do maior para o menor; para a árvore **mínima**, usa-se ordem não decrescente. A fala também inverte o significado da ausência de ω e descreve incorretamente a razão de ganho do C4.5: ela usa a informação da divisão, não o tamanho em bytes do sensor.

**Grupo 6.** O [módulo integrado](https://github.com/marinazakimi/ECAA08--Grupo-06/blob/bd50035/etapa-03-arvores/Arquivos_de_Apoio/scada_arvores.py#L534) distingue supervisão simulada de atuação real, mantém alarmes e implementa bloqueio, retenção e rearme. O histórico é temporal, não um índice de tags; não identifiquei supressão causal. Três links de notebooks no README não correspondem aos nomes dos arquivos, que começam com espaço. Na [apresentação](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo6.md#L43), a busca KD é descrita como sempre aproximada; ela pode encontrar o vizinho exato. O [próprio documento de RRT](https://github.com/marinazakimi/ECAA08--Grupo-06/blob/bd50035/etapa-03-arvores/22_Rapidly_exploring_Random_Trees.md) ressalva corretamente que não garante caminho ótimo.

**Grupo 7.** A [aula 21](https://github.com/AnnaGavinho/Grupo-7-ECAA08/blob/62dd947/etapa-03-arvores/21%20-%20Arvores%20Binarias.ipynb) implementa trip do forno e histórico temporal, mas não identifiquei a busca por tags anunciada nem supressão causal. A pasta contém aulas 19–24, sem materiais das aulas 25–27. Na [apresentação](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo7.md#L45), o RRT é apresentado como produtor de percursos ótimos; isso não é garantido pelo RRT básico. Marcar ω também não evita, por si só, transbordo físico.

**Grupo 8.** Além do [trip e histórico](https://github.com/d005810/ECAA08-Manufatura-Flexivel/blob/e525989/etapa-03-arvores/Aula%2021%20-%20%C3%81rvores%20Bin%C3%A1rias%20-%20code.ipynb), a [aula 27](https://github.com/d005810/ECAA08-Manufatura-Flexivel/blob/e525989/etapa-03-arvores/Aula%2027%20-%20Arvores%20de%20Decisao%20-%20Algoritmos%20Classicos%20de%20Construcao%20de%20Arvore.ipynb) aborda explicitamente causa raiz e inundação de alarmes. Contudo, a taxa de supressão contabiliza um diagnóstico por evento sem demonstrar individualmente a supressão correta de cada alarme derivado; não identifiquei índice por tag. Na [fala](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo8.md#L27), o fator AVL entre −1 e 1 é a **diferença de alturas** das subárvores, não o número de ramos. Deadlock, por sua vez, não significa que todas as transições estejam habilitadas.

**Grupo 9.** O projeto reúne [trip, histórico](https://github.com/leovarconrenno/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/blob/71e2b26/etapa-03-arvores/Aula%2021%20-%20%C3%81rvores%20Bin%C3%A1rias%20-%20code.ipynb) e uma [simulação integrada](https://github.com/leovarconrenno/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/blob/71e2b26/etapa-03-arvores/Aula%2028%20-%20Apresenta%C3%A7%C3%A3o%20e%20Simula%C3%A7%C3%A3o%20do%20M%C3%B3dulo%203.md); não identifiquei busca por tag nem supressão causal. Na [fala](https://github.com/valerio-unifei/ECAA08-2026.2-Projeto/blob/main/professor/etapa-03-arvores/Apresenta%C3%A7%C3%B5es/Grupo9.md#L15), o limiar de 25% aparece associado à pressão atmosférica, enquanto o modelo o associa à concentração de hidrogênio em **% do limite inferior de explosividade**. KD-tree e CART auxiliam busca e classificação; não corrigem fisicamente uma falha por si só.

## Kimi K3

Fiz a recalibração. O problema das notas anteriores foi a rubrica: dei peso excessivo aos três itens do parêntese do enunciado (busca de tags, hierarquia de alarmes, trip) e pouco ao fato de o Módulo 3 exigir as aulas 19–28 completas. Reavaliei com pesos mais condizentes: **cobertura das aulas 19–28 (40%)**, **alinhamento com os entregáveis centrais (30%)**, **consistência/qualidade das evidências (20%)** e **organização/reprodutibilidade (10%)**. Também suavizei dois julgamentos: indexar o histórico por *timestamp* é interpretação legítima de "banco de dados de tags em BST", e priorização hierárquica com registro de falhas simultâneas é uma resposta defensável ao problema de inundação de alarmes (mascarar alarmes de segurança é questionável pela ISA-18.2).

| Grupo | Repositório (antes → nova) | Apresentação (antes → nova) | O que mudou |
|---|---|---|---|
| 1 | 5,5 → **8,0** | 5,5 → **6,0** | Cobertura total (19–28 + simulador) passou a contar; mantida a ressalva de unidades/tags inconsistentes na documentação e do validador ausente. |
| 2 | 8,0 → **9,0** | 6,5 → **7,0** | Único com índice AVL por `(setor, tag)`; README desatualizado sobre a Aula 24 é desconto menor. |
| 3 | 6,0 → **8,0** | 6,0 → **6,5** | Cobertura de 19–27 completa e boa qualidade de código; ω mal interpretado na fala. |
| 4 | 5,0 → **6,5** | 5,5 → **6,5** | Continua o mais penalizado no repositório: faltam as aulas 25–27; o que existe é consistente. |
| 5 | 5,5 → **7,5** | 4,5 → **5,0** | Repositório cobre 19–27 com código e slides; a apresentação segue baixa pelos erros teóricos (ordenação do Kruskal, ausência de ω, razão de ganho do C4.5). |
| 6 | 6,0 → **9,0** | 7,5 → **8,0** | Escopo honesto, validação sistemática, integração na aula 28 e ressalvas corretas sobre RRT/Petri; links quebrados no README são desconto pequeno. |
| 7 | 4,5 → **6,0** | 5,5 → **5,5** | Faltam aulas 25–27; a fala anuncia busca por tags que não está no repositório e afirma ótimo para o RRT. |
| 8 | 7,0 → **9,0** | 6,5 → **6,5** | Único com análise explícita de supressão de alarmes (causa raiz × alarmes brutos); limitação metodológica da taxa é desconto menor. |
| 9 | 6,0 → **8,5** | 6,5 → **6,5** | Cobertura total 19–28 com simulador integrado e aplicação forte (SAE J2601); fala confunde %LIE com pressão atmosférica. |

**Conclusão:** sim, as notas de repositório estavam sistematicamente baixas (em média ~1,5 ponto), sobretudo dos grupos 1, 3, 6 e 9, que entregaram o módulo completo. As notas de apresentação quase não mudaram: os erros teóricos apontados (Kruskal "partindo de raiz", RRT como caminho ótimo, ω como "erro", fator AVL como número de ramos) são objetivos e independentes de rubrica. A distinção clara fica: repositórios medem entrega (quase todos bons a excelentes); apresentações medem domínio conceitual — aí sim há variação real entre os grupos.

## Grok 4.7

A avaliação abaixo usa o enunciado do repositório do professor e as pastas `etapa-03-arvores` dos nove grupos. Os notebooks não foram reexecutados; as notas se baseiam no código, na documentação e nas transcrições das apresentações.

### Critério

O Módulo 3 pede as aulas 19 a 28. O entregável específico da etapa é busca de tags, hierarquia de alarmes e algoritmo de trip. Indexar o histórico por instante de tempo conta parcialmente como banco de tags; priorizar uma ação não equivale, sozinha, a suprimir alarmes secundários.

Peso do repositório: cobertura das aulas (40%), entregáveis centrais (30%), consistência das evidências (20%) e organização (10%).

| Grupo | Repositório | Apresentação |
|---|---:|---:|
| 1 | 8,0 | 6,0 |
| 2 | 9,0 | 7,0 |
| 3 | 8,0 | 6,5 |
| 4 | 6,5 | 6,5 |
| 5 | 7,5 | 5,0 |
| 6 | 9,0 | 8,0 |
| 7 | 6,0 | 5,5 |
| 8 | 9,0 | 6,5 |
| 9 | 8,5 | 6,5 |

### Repositórios

**Grupo 1 — 8,0.** Entrega as aulas 19–27, com simulador e trip por prioridade. O índice AVL usa *timestamp*, não o identificador da tag. A documentação mistura grandezas: LiDAR associado a pressão em bar e vibração a concentração em ppm. O README cita um validador que não está na pasta.

**Grupo 2 — 9,0.** É o único com índice AVL pela chave `(setor, tag)`, além de trip e registro das falhas simultâneas. Esse registro preserva os alarmes; não demonstra supressão causal. O README ainda marca a aula 24 como reservada, embora os arquivos existam.

**Grupo 3 — 8,0.** Cobre as aulas 19–27, com trip e busca temporal. Não há índice por tag nem supressão causal de alarmes. A simulação mencionada na fala não está verificável dentro da pasta da etapa.

**Grupo 4 — 6,5.** As aulas 19–24 são consistentes e incluem trip e histórico. Faltam as aulas 25–27. Também não há busca por tag nem supressão hierárquica de alarmes.

**Grupo 5 — 7,5.** Cobre as aulas 19–27, com trip e histórico AVL. Não identifiquei índice por tag nem supressão causal. A qualidade do código é boa; a apresentação é que compromete o domínio teórico.

**Grupo 6 — 9,0.** Entrega completa, com validação, integração na aula 28 e distinção honesta entre supervisão simulada e atuação real. O histórico é temporal. Três links do README não batem com os nomes dos notebooks, que começam com espaço.

**Grupo 7 — 6,0.** Há trip do forno e histórico temporal nas aulas 19–24. Faltam as aulas 25–27. A fala anuncia busca de tags que não aparece no repositório.

**Grupo 8 — 9,0.** Além de trip e histórico, a aula 27 trata explicitamente causa raiz e inundação de alarmes. A taxa de supressão conta um diagnóstico por evento, sem mostrar cada alarme derivado suprimido. Não há índice pelo identificador da tag.

**Grupo 9 — 8,5.** Cobre as aulas 19–28, com simulador integrado e aplicação coerente à estação de hidrogênio. Há trip e histórico, mas não busca por tag nem supressão causal.

### Apresentações

**Grupo 1 — 6,0.** Kruskal foi descrito como se partisse de uma raiz; ele ordena arestas e rejeita ciclos. Rotações foram associadas à KD-tree, quando pertencem à AVL. O resultado de 289 m para 139 m confere com o repositório.

**Grupo 2 — 7,0.** A decisão de não forçar o RRT na envasadora é correta. Porém, a fala atribui menor caminho ao RRT básico, que não garante ótimo, e fala em alarme suprimido, enquanto o código preserva os alarmes simultâneos.

**Grupo 3 — 6,5.** A distinção entre STP e RSTP está razoável. O símbolo ω foi tratado como erro genérico da esteira; na árvore de cobertura, ele indica crescimento ilimitado de uma componente da marcação.

**Grupo 4 — 6,5.** A planta e os números da árvore geradora mínima são compatíveis com o repositório. A ausência de deadlock em Petri foi apresentada como prova da planta física; ela prova propriedades do modelo, sob as hipóteses adotadas. O tempo de reconvergência também foi enunciado de forma inconsistente.

**Grupo 5 — 5,0.** Há erros objetivos: Kruskal ordenado do maior para o menor; ausência de ω interpretada como rede não limitada, quando o correto é o inverso; razão de ganho do C4.5 descrita como divisão pelo tamanho em bytes do sensor. A acurácia de 100% não pode ser apresentada como certeza de diagnóstico real.

**Grupo 6 — 8,0.** É a fala mais alinhada ao repositório e a que melhor delimita simulação e atuação. Dois deslizes: a busca por KD-tree foi dita sempre aproximada, embora possa achar o vizinho exato; o caminho do RRT foi chamado de melhor caminho, contra a ressalva correta do próprio documento da aula 22.

**Grupo 7 — 5,5.** Deadlock foi confundido com intertravamento. O RRT foi apresentado como produtor de percurso ótimo. Marcar ω evita a expansão infinita da análise; não impede, por si só, o transbordo físico.

**Grupo 8 — 6,5.** A demonstração do simulador acompanha o repositório. O fator de balanceamento da AVL foi explicado como “um ramo de cada lado”; ele é a diferença das alturas das subárvores. Deadlock também foi descrito como se todas as transições estivessem habilitadas.

**Grupo 9 — 6,5.** A arquitetura e a integração das nove técnicas conferem com a aula 28. O limiar de 25% foi associado à pressão atmosférica; no modelo, é concentração de hidrogênio em porcentagem do limite inferior de explosividade. KD-tree e CART detectam ou classificam; não corrigem a falha física.

# Totalização

| Grupo | GPT-6.1T Repo | GPT-6.1T Apres | KimiK3 Repo | KimiK3 Apres | Grok4.7 Repo | Grok4.7 Apres |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 5,5 | 5,5 | 8,0 | 6,0 | 8,0 | 6,0 |
| 2 | 8,0 | 6,5 | 9,0 | 7,0 | 9,0 | 7,0 |
| 3 | 6,0 | 6,0 | 8,0 | 6,5 | 8,0 | 6,5 |
| 4 | 5,0 | 5,5 | 6,5 | 6,5 | 6,5 | 6,5 |
| 5 | 5,5 | 4,5 | 7,5 | 5,0 | 7,5 | 5,0 |
| 6 | 6,0 | 7,5 | 9,0 | 8,0 | 9,0 | 8,0 |
| 7 | 4,5 | 5,5 | 6,0 | 5,5 | 6,0 | 5,5 |
| 8 | 7,0 | 6,5 | 9,0 | 6,5 | 9,0 | 6,5 |
| 9 | 6,0 | 6,5 | 8,5 | 6,5 | 8,5 | 6,5 |

# Avaliação do Professor

As avaliações anteriores dos modelos de LLM foram **excessivamente rigorosas** e penalizaram em demasia algumas lacunas pontuais. Revisando manualmente essas lacunas, considero que os trabalhos estavam **bem desenvolvidos**. Gerando as novas notas para os grupos:

| Grupo | Repositório anterior | Repositório revisado | Apresentação anterior | Apresentação revisada |
|---|---:|---:|---:|---:|
| 1 | 8,0 | **9,0** | 6,0 | **8,0** |
| 2 | 9,0 | **10,0** | 7,0 | **9,0** |
| 3 | 8,0 | **9,0** | 6,5 | **8,5** |
| 4 | 6,5 | **7,5** | 6,5 | **8,5** |
| 5 | 7,5 | **8,5** | 5,0 | **7,0** |
| 6 | 9,0 | **10,0** | 8,0 | **10,0** |
| 7 | 6,0 | **7,0** | 5,5 | **7,5** |
| 8 | 9,0 | **10,0** | 6,5 | **8,5** |
| 9 | 8,5 | **9,5** | 6,5 | **8,5** |

As notas revisadas reconhecem o esforço, a abrangência e a qualidade geral das entregas, mantendo distinções proporcionais às diferenças observadas entre os grupos.
