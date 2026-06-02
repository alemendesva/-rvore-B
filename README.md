# Simulação de Árvore B (B-Tree) 🌳

Este repositório contém uma implementação simples e didática de uma **Árvore B (B-Tree)**, desenvolvida para a disciplina de Algoritmos e Estruturas de Dados. O objetivo principal é simular o funcionamento básico dessa estrutura de dados auto-balanceada, amplamente utilizada em sistemas de arquivos e bancos de dados.

---

## 🚀 Sobre o Projeto

A Árvore B é uma estrutura de dados de busca especializada, projetada para funcionar eficientemente em memória secundária. Esta simulação foca em demonstrar visualmente ou via terminal como os nós se dividem (*split*) e como a árvore se mantém balanceada à medida que novos elementos são inseridos.

### Funcionalidades Implementadas
* **Inserção:** Adição de chaves com divisão automática de nós (*split*) quando a ordem máxima é atingida.
* **Busca:** Procura eficiente por chaves dentro da árvore.
* **Exibição:** Impressão da estrutura da árvore no terminal para fácil visualização do balanceamento e dos níveis.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** [Insira a linguagem aqui, ex: C / C++ / Java / Python]
* **Paradigma:** [Ex: Programação Orientada a Objetos / Funcional / Estruturada]

---

## 📋 Como Funciona (Conceito)

Diferente de uma árvore binária de busca tradicional, cada nó de uma Árvore B pode conter múltiplos elementos e múltiplos filhos. 

1. **Ordem ($M$):** Define o número máximo de filhos que um nó pode ter.
2. **Capacidade do Nó:** Um nó pode ter no máximo $M-1$ chaves.
3. **Divisão (*Split*):** Quando um nó transborda ao tentar inserir uma nova chave, o elemento central sobe para o nó pai, e o restante é dividido em dois novos nós.

---

## 💻 Como Executar o Projeto

### Pré-requisitos
Antes de começar, você vai precisar ter instalado em sua máquina o compilador/interpretador para a linguagem utilizada (ex: `GCC` para C/C++, `Python 3` ou `JDK` para Java).

### Passo a Passo

```bash
# 1. Clone este repositório
git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)

# 2. Acesse a pasta do projeto
cd nome-do-repositorio

# 3. Compile ou execute o arquivo principal
#
