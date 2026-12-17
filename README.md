<div align="center">
  <h1>Data Structures From Scratch</h1>

  <p>
    Coleção de estruturas de dados clássicas e algoritmos implementados <strong>do zero</strong> em <strong>C</strong> e <strong>Python</strong> — sem abstrações prontas de bibliotecas padrão — aplicadas a problemas práticos de engenharia de software.
  </p>

  <p>
    <img src="https://img.shields.io/badge/C-C11+-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
    <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3" />
    <img src="https://img.shields.io/badge/Estruturas-Heap_%7C_Hash_%7C_Pilha_%7C_Fila_%7C_Lista-10B981?style=flat-square" alt="Estruturas de Dados" />
    <img src="https://img.shields.io/badge/Compilador-GCC_%2F_Clang-00599C?style=flat-square" alt="GCC / Clang" />
  </p>
</div>

---

## Sobre o Projeto

O **Data Structures From Scratch** reúne implementações manuais das estruturas fundamentais de organização e manipulação de dados em memória, construídas explicitamente com alocação dinâmica, aritmética de índices, ponteiros em C e referências de nós em Python.

Em vez de delegar operações a coleções prontas da linguagem (como `heapq` ou `deque`), cada módulo isola os invariantes estruturais e a complexidade algorítmica da estrutura subjacente em uma aplicação interativa via terminal (CLI).

---

## Funcionalidades Principais

| Módulo | Linguagem | Estrutura Implementada | Problema Resolvido |
| :--- | :---: | :--- | :--- |
| **[`BibliotecaMatematica`](./BibliotecaMatematica)** | C | **Arrays & Vetores** | Armazenamento vetorial, soma, produto escalar, norma euclidiana e busca por **Similaridade de Cosseno** |
| **[`FilaPrioridadePedidos`](./FilaPrioridadePedidos)** | Python | **Árvore Max-Heap** | Gerenciamento de fila de pedidos por prioridade com `max_heapfy`, inserção $O(\log n)$ e construção bottom-up $O(n)$ |
| **[`Genius`](./Genius)** | C | **Fila Dinâmica Encadeada (FIFO)** | Jogo de memória sequencial utilizando `structs` e manipulação direta de ponteiros |
| **[`Playlist`](./Playlist)** | Python | **Lista Dinâmica Encadeada** | Gerenciador musical com inserção no início, fim ou posição arbitrária, busca e remoção por nó |
| **[`TabelasHash`](./TabelasHash)** | Python | **Tabela Hash (Encadeamento Externo)** | Função de espalhamento $h(k) = k \bmod m$, resolução de colisões com listas encadeadas e análise de fator de carga ($\alpha$) |
| **[`TorredeHanoi`](./TorredeHanoi)** | Python | **Pilha Dinâmica Encadeada (LIFO)** | Simulador interativo da Torre de Hanói controlado exclusivamente por `push`, `pop` e `peek` manuais |

---

## Arquitetura & Decisões Técnicas

- **Implementação sem atalhos de biblioteca padrão:** estruturas como **Max-Heap**, **Pilha**, **Fila**, **Lista Encadeada** e **Tabela Hash** são programadas a partir de nós (`struct` em C / classes de nó em Python) ou vetores com aritmética explícita de índices (`pai = (i - 1) // 2`, `esq = 2*i + 1`, `dir = 2*i + 2`).
- **Gerenciamento explícito de memória em C:** uso controlado de alocação dinâmica e ponteiros nos módulos `BibliotecaMatematica` (vinculado à `math.h`) e `Genius`.
- **Documentação modular individual:** cada diretório possui seu próprio `README.md` detalhando operações internas, invariantes matemáticos, análise de complexidade/fator de carga e exemplos reais de execução em terminal.

---

## Stack Tecnológica

| Categoria | Ferramenta / Padrão |
| :--- | :--- |
| **Linguagens** | C (padrão C11+, biblioteca padrão `stdio.h`, `stdlib.h`, `math.h`) e Python 3.x |
| **Compilação C** | `gcc` ou `clang` (com flag `-lm` quando `math.h` é utilizada) |
| **Execução** | Interface interativa de linha de comando (CLI) multiplataforma |

---

## Estrutura do Projeto

```text
data-structures-from-scratch/
├── BibliotecaMatematica/
│   ├── BibliotecaMatematica.c      # Vetores em C, álgebra linear e similaridade de cosseno
│   └── README.md
├── FilaPrioridadePedidos/
│   ├── Pedidos_heap.py             # Fila de prioridades sobre Max-Heap manual em Python
│   └── README.md
├── Genius/
│   ├── Genius.c                    # Jogo Genius sobre Fila Dinâmica Encadeada (FIFO) em C
│   └── README.md
├── Playlist/
│   ├── Playlist.py                 # Gerenciador de playlist sobre Lista Encadeada em Python
│   └── README.md
├── TabelasHash/
│   ├── Tabelas_hash.py             # Tabela Hash com encadeamento externo em Python
│   └── README.md
└── TorredeHanoi/
    ├── Torre de Hanói.py           # Torre de Hanói sobre Pilha Dinâmica Encadeada (LIFO) em Python
    └── README.md
```

---

## Como Executar Localmente

### Pré-requisitos
- **GCC** (ou Clang / MinGW no Windows) para os módulos em **C**
- **Python 3.8+** para os módulos em **Python**

### 1. Clone o repositório
```bash
git clone https://github.com/AlessandroMoreira19/data-structures-from-scratch.git
cd data-structures-from-scratch
```

### 2. Compilar e executar os módulos em C

- **Biblioteca Matemática & Similaridade de Cosseno:**
  ```bash
  gcc BibliotecaMatematica/BibliotecaMatematica.c -o biblioteca_matematica -lm
  ./biblioteca_matematica
  ```

- **Jogo Genius (Fila Dinâmica FIFO):**
  ```bash
  gcc Genius/Genius.c -o genius
  ./genius
  ```

### 3. Executar os módulos em Python

```bash
# Fila de prioridades com Max-Heap
python FilaPrioridadePedidos/Pedidos_heap.py

# Gerenciador de playlist com Lista Encadeada
python Playlist/Playlist.py

# Tabela Hash com encadeamento externo
python TabelasHash/Tabelas_hash.py

# Torre de Hanói com Pilha Dinâmica LIFO
python "TorredeHanoi/Torre de Hanói.py"
```

---

## Autor

Desenvolvido por **Alessandro Moreira**

- **Portfólio:** [alessandromoreira19.vercel.app](https://alessandromoreira19.vercel.app)
- **GitHub:** [@AlessandroMoreira19](https://github.com/AlessandroMoreira19)
