# Simulações dos Grupos

- [Grupo 1 "Tem erro no link do README.md"](https://luizfellipifreire25.github.io/Projeto-ECAA08/etapa-04-relacoes/)
- [Grupo 2 Relações da envasadora](https://poggerssll.github.io/Automatica---Grupo-2/doc/etapa-04-relacoes.html)
- [Grupo 3 BOTTLE RELATIONS](https://guicastro7.github.io/Grupo-3---ECAA08/doc/jogo_relacoes.html)
- [Grupo 4 Relações da linha de classificação de arroz](https://felipeconradovidal.github.io/SCADA-Core_Automatica_GRUPO4/etapa-04-relacoes/)
- [Grupo 5 BIODIESEL FACTORY](https://igorfantucci.github.io/Aula-Automatica---GRUPO-5/etapa-04-relacoes/)
- [Grupo 6 Simulador Gráfico de Relações Binárias da Planta](https://marinazakimi.github.io/ECAA08--Grupo-06/etapa-04-relacoes/)
- [Grupo 7 "Sem link" PAÇOCA OPS — Simulador de Relações](https://annagavinho.github.io/Grupo-7-ECAA08/etapa-04-relacoes/index%20.html)
- [Grupo 8 SCADA-RELATIONS: CÉLULA FMS • RELAÇÕES BINÁRIAS, ORDENS & EQUIVALÊNCIA](https://d005810.github.io/ECAA08-Manufatura-Flexivel/)
- [Grupo 9 Simulador Gráfico de Relações · Estação H₂ (SCADA Core)](https://leovarconrenno.github.io/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/etapa-04-relacoes/)

## Organização dos Simuladores

* **Grupo 4 — 90% de qualidade**: apresenta a estrutura mais completa no índice da `etapa-04-relacoes`, com `index.html`, `README.md`, `gerar_simulador.py`, o ficheiro de teste `tests/check.mjs` e 15 capturas de ecrã (`prints/`) que cobrem estados como seleção de nó, correção transitiva, ordem parcial, diagrama de Hasse e versão mobile. Ficou abaixo de 100% por não se ter executado a aplicação nem auditado o código interno.

* **Grupo 1 — 80% de qualidade**: reúne em `etapa-04-relacoes/` o `index.html`, `README.md`, `css/simulador-relacoes.css` e quatro módulos JavaScript separados (`01-modelos-e-motor.js`, `02-renderizador-svg.js`, `03-controlador-e-fechos.js` e `04-paineis-e-matriz.js`), indicando divisão clara de responsabilidades.

* **Grupo 6 — 80% de qualidade**: apresenta estrutura equivalente em `etapa-04-relacoes/` (`index.html`, `README.md`, `css/styles.css`, quatro scripts JS — `app.js`, `domain-model.js`, `graph-renderer.js`, `relations-engine.js` — e `data/drone-relacoes.json`), o que evidencia separação de domínio, motor e renderização.

* **Grupo 9 — 80% de qualidade**: inclui `etapa-04-relacoes/index.html`, mas também apresenta outras páginas/variantes de simulador no repositório (`assets/simulador_grafos_h2.html` e `assets/simulator/`), exigindo confirmar qual corresponde ao entregável principal da etapa 4. Além do grupo possuir apenas 3 alunos, 1 a menos dos demais grupos.

* **Grupo 5 — 70% de qualidade**: dispõe de `index.html`, `app.js` e `style.css` na `etapa-04-relacoes/`, mas o índice mostra duplicação/dispersão de pastas relacionadas (`etapa-04-relacoes/`, `etapa-04-relaçoes/` e `docs/etapa-04-relacoes/`), o que pode gerar ambiguidade sobre qual é a versão ativa.

* **Grupo 7 — 60% de qualidade**: contém `motor-relacoes.js`, `css/styles.css` e o ficheiro `teste` na pasta `etapa-04-relacoes/`, porém o ficheiro HTML aparece com espaço antes da extensão (`index .html`), fator de risco em caminhos/links web.

* **Grupo 8 — 60% de qualidade**: apresenta um único ficheiro `etapa-04-relacoes/index.html`, alinhado à ideia de entregável único em HTML, mas sem ficheiros JS/CSS separados ou testes listados na pasta que permitam inferir modularidade ou cobertura sem abrir o código.

* **Grupo 2 — 50% de qualidade**: na pasta `etapa-04-relacoes/` consta apenas `README.md`, enquanto os ficheiros da etapa 4 surgem deslocados para `doc/etapa-04-relacoes.html` e `doc/js/etapa-04-simulator.js`.

* **Grupo 3 — 40% de qualidade**: não há pasta `etapa-04-relacoes/` listada no pacote; existem `doc/jogo_relacoes.html` e scripts em `doc/js/`.

