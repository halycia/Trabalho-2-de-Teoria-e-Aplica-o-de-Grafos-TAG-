# Projeto 2: Emparelhamento Estável Máximo (Student-Project Allocation - SPA)

**Universidade de Brasília (UnB)**, Departamento de Ciência da Computação (CIC)  
**Disciplina:** Teoria e Aplicação de Grafos (TAG), Turma A, 2026/2  
**Professor:** Díbio Leandro Borges

## Sobre o Projeto

Este repositório contém a implementação computacional de um algoritmo para resolver o problema de **Emparelhamento Estável Máximo** aplicado à alocação entre estudantes e projetos universitários, baseado no problema clássico **Student-Project Allocation (SPA)** formalizado por Abraham, Irving e Manlove (2007).

O objetivo é vincular **200 estudantes** a **50 projetos financiados** (que somam até **80 vagas**), respeitando:
* A ordem de até **3 preferências** indicadas por cada aluno
* A capacidade máxima de vagas de cada projeto
* Os requisitos mínimos de **Nota Agregada** inteira ({3, 4, 5}, onde 3 = suficiente, 4 = muito boa e 5 = excelente)
* A condição de **estabilidade**, garantindo a ausência de **pares bloqueadores** (nenhum par de aluno e projeto que prefiram estar associados entre si em vez de suas alocações atuais ou da ausência de vínculo)

## Modelagem e Lógica Implementada

Embora a literatura clássica do SPA defina um grafo tripartite restrito entre estudantes (S), projetos (P) e professores (L), o conjunto de dados de entrada (entradaProj2.26TAG.txt) associa as restrições de vagas e notas mínimas diretamente a cada projeto. Assim, o modelo reduz a estrutura a um **grafo bipartido** (S → P), aplicando variações determinísticas do **algoritmo de Gale-Shapley** e análise de **caminhos alternados** ao longo de até **10 iterações** (convergindo deterministicamente na 4ª iteração para a Variante 1 e na 3ª para a Variante 2).

Foram simuladas e comparadas duas variações do algoritmo:

### 1. Variante 1: Focada nos Alunos (Student-Proposing / Student-Optimal)
* **Mecânica:** A cada iteração, estudantes livres enviam propostas ao projeto no topo de sua lista de preferências (arestas de proposta ativa)
* **Decisão:** O projeto descarta candidatos abaixo da Nota Agregada mínima e aceita temporariamente os elegíveis até o limite de vagas; havendo excesso, ordena os candidatos de forma decrescente pela Nota Agregada, mantendo os melhores e devolvendo os excedentes à fila para tentarem suas opções seguintes
* **Resultado:** Garante um emparelhamento **estudante-ótimo**, assegurando a cada aluno o melhor projeto possível dentro do conjunto de soluções estáveis

### 2. Variante 2: Focada nos Projetos (Project-Proposing / Project-Optimal) (Solução Final Adotada)
* **Mecânica:** Cada projeto constrói previamente sua lista de interesse com todos os alunos elegíveis (nota igual ou superior ao requisito) que o selecionaram, ordenando-os de forma decrescente pela Nota Agregada; a cada rodada, projetos com vagas ociosas enviam convites aos próximos candidatos de sua lista
* **Decisão:** O aluno livre aceita o convite provisoriamente; caso já esteja vinculado a outro projeto, compara as opções em sua lista pessoal e migra para o novo convite apenas se este possuir maior prioridade, liberando vaga no projeto anterior
* **Resultado:** Produz um emparelhamento **projeto-ótimo**, permitindo que os projetos preencham suas vagas com os estudantes de maior desempenho acadêmico dentro do universo estável, sendo esta a **proposta final adotada** conforme especificado para o projeto

> **Tratamento de Dados:** Candidaturas direcionadas a projetos inexistentes na base (P51, P52, P53 e P54) são ignoradas na Variante 1 (avançando para a próxima preferência do aluno) e filtradas na pré-construção das listas na Variante 2.

## Funcionalidades e Saídas do Notebook

O notebook `Projeto2TAG.ipynb` (desenvolvido para execução no Jupyter ou Google Colab) implementa:
1. **Visualização Colorida do Grafo Bipartido:** Acompanhamento visual da evolução das iterações com distinção por cores para arestas de **proposta ativa**, **emparelhamento temporário** e **rejeição**
2. **Índice de Demanda Relativa por Projeto:** Cálculo e visualização gráfica da razão entre candidatos elegíveis e vagas disponíveis por projeto
3. **Matriz Final de Emparelhamento:** Exibição comparativa detalhando o projeto alocado, a **classificação do aluno na lista de preferência do projeto** e a **classificação do projeto na lista de preferência do aluno** (evidenciando o ganho ou perda de cada lado)
4. **Simulação Comparativa:** Execução completa tanto da Variante 1 (Student-Proposing) quanto da Variante 2 (Project-Proposing), alcançando **57 estudantes alocados** e **38 projetos ocupados** em ambas as abordagens

## Como Executar

1. Faça o download do notebook [`Projeto2TAG.ipynb`](https://github.com/halycia/Trabalho-2-de-Teoria-e-Aplica-o-de-Grafos-TAG-/blob/main/Projeto2TAG.ipynb) ou abra-o diretamente no **Google Colab**.
2. Certifique-se de que o arquivo de entrada `entradaProj2.26TAG.txt` esteja no mesmo diretório de execução (ou carregado no ambiente do Colab).
3. Execute todas as células sequencialmente para visualizar as iterações do grafo bipartido, o gráfico de demanda relativa e as matrizes finais de emparelhamento.

## Autores

* **Eduardo Amaral Melo**, Matrícula: `211038440`
* **Hagatta Amorim Reis**, Matrícula: `211055479`
* **Halycia de Oliveira Fonseca**, Matrícula: `221037625`

## Referências

* ABRAHAM, D. J.; IRVING, R. W.; MANLOVE, D. F. *Two algorithms for the student-project allocation problem*. Journal of Discrete Algorithms, v. 5, n. 1, p. 73-90, 2007
