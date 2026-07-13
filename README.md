# Pesquisa-inteligente-NotebookLM
# Central de Pesquisa Inteligente: A Evolução da Computação 🚀

Este projeto foi desenvolvido como o Desafio de Projeto final do bootcamp da **DIO (Digital Innovation One)**. O objetivo foi criar um caderno temático inteligente utilizando o **Google NotebookLM** como ferramenta de IA para curadoria de conteúdo acadêmico, análise histórica e engenharia de prompts.

---

## 🎯 1. Contexto e Objetivos de Estudo
O tema escolhido para este caderno temático foi a **História e Evolução da Computação**. O objetivo deste material é centralizar e cruzar informações históricas essenciais, focando em:
* Mapear as quatro gerações do hardware e a transição tecnológica dos componentes.
* Analisar o papel de Ada Lovelace como pioneira da lógica de programação.
* Compreender a transição de usabilidade das Interfaces de Linha de Comando (CLI) para as Interfaces Gráficas de Usuário (GUI) e telas de toque.

---

## 📚 2. Curadoria de Fontes (Fontes Abertas)
Para alimentar o NotebookLM e garantir a precisão das respostas, foram selecionadas e carregadas as seguintes fontes abertas na plataforma:
1. **Página Web / Artigo:** [História da Computação - Wikipédia](https://pt.wikipedia.org/wiki/Hist%C3%B3ria_da_computa%C3%A7%C3%A3o)
2. **Página Web / Biografia:** [Ada Lovelace e seu Legado - Wikipédia](https://pt.wikipedia.org/wiki/Ada_Lovelace)
3. **Documento de Metadados Técnico:** Roteiro curatorial e cronograma de vídeos acadêmicos inserido via entrada de texto personalizado no NotebookLM.

---

## 🧠 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

### Prompts Testados e Estratégia
A estratégia de prompts utilizou uma abordagem baseada em contexto ("Com base nas fontes fornecidas..."), forçando a IA a cruzar os dados da biografia de Ada com os artigos de evolução de hardware de forma síncrona.

* **Prompt Técnico 1:** *"Com base nas fontes que eu te dei (os links da Wikipedia e os metadados), crie um Guia de Estudos com 3 perguntas frequentes e respostas sobre a história da computação para o meu projeto da DIO."*
* **Prompt Técnico 2:** *"Faça um resumo executivo em tópicos destacando a importância de Ada Lovelace e a evolução das interfaces, cruzando as informações das fontes."*

### 🩹 Cicatrizes e Resolução de Problemas (Troubleshooting)
Durante o desenvolvimento do caderno temático, foram enfrentadas barreiras técnicas na importação de dados pelo celular:
* **Problema 1 (Transcrição de Vídeo Indisponível):** Inicialmente, tentou-se importar vídeos do YouTube para a curadoria multimídia, porém o NotebookLM barrou os links por restrições na API de legendas automáticas da plataforma.
* **Problema 2 (Bloqueio de Portais de Notícias):** Uma tentativa de incluir um artigo do portal TechTudo falhou devido aos sistemas de proteção contra Web Scraping (direitos autorais) do site.
* **Solução:** O problema foi contornado concentrando o ecossistema de dados textuais nas páginas da Wikipédia e criando um documento estruturado em Markdown com os metadados dos vídeos, alimentando o NotebookLM pela função de "Texto Copiado". Isso garantiu a integridade do banco de dados sem erros de leitura da IA.

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### A) Resumos Estruturados do Assunto

* **O Legado de Ada Lovelace:** Reconhecida como a primeira programadora da história, escreveu o primeiro algoritmo para a Máquina Analítica de Babbage (cálculo da Sequência de Bernoulli). Ela introduziu conceitos estruturais como **sub-rotinas**, **loops** e **saltos condicionais**. Sua "ciência poética" previu que os computadores deixariam de ser meras calculadoras para se tornarem ferramentas de colaboração social e processamento de mídia.
* **A Evolução do Hardware:** Dividida em quatro marcos geracionais: 1ª Geração (Válvulas; sistemas lentos e massivos); 2ª Geração (Transistores; miniaturização inicial); 3ª Geração (Circuitos Integrados; surgimento de sistemas operacionais); 4ª Geração (Microprocessadores; computação pessoal e ubíqua).
* **A Evolução da Interação (UI/UX):** A programação física do ENIAC (rearranjando cabos) evoluiu para cartões perfurados e interfaces de texto rígidas até o início dos anos 80. A introdução da Interface Gráfica (GUI) e do mouse pelo Macintosh (1984) democratizou o acesso, culminando hoje nas interfaces de toque e computação em nuvem.

### 🗂️ B) Glossário de Conceitos Aprendidos
* **Algoritmo:** Uma sequência finita de instruções lógicas e ordenadas para resolver um problema ou executar uma tarefa.
* **Sub-rotina:** Um bloco de código reutilizável dentro de um programa que realiza uma função específica.
* **Loop (Laço de Repetição):** Uma instrução que força a execução repetida de um bloco de código até que uma condição seja atingida.
* **Salto Condicional:** Desvio no fluxo de execução de um programa baseado em um teste lógico.
* **Interface Gráfica de Usuário (GUI):** Modelo de interface que permite a interação humana com o computador através de elementos visuais (ícones, janelas), substituindo comandos puramente textuais.

### 🔄 C) Prompts Reutilizáveis para Futuras Revisões
Para revisar este tema futuramente no NotebookLM, utilize os seguintes comandos:
1. `Explique a relação direta entre o tear de Jacquard (1801) e o conceito de entrada de dados por cartões perfurados usado por Charles Babbage.`
2. `Crie um questionário de múltipla escolha com 5 perguntas baseadas estritamente na evolução das quatro gerações de computadores descritas nas fontes.`
3. `Como o conceito de "ciência poética" de Ada Lovelace se reflete na forma como consumimos tecnologia e front-end nos dispositivos móveis atuais?`

---
Projeto desenvolvido por Juciana Soares - Trilha Front-End / DIO.
