# Econometria com Python

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Python](https://img.shields.io/badge/Python-3.15.3-blue?logo=python&logoColor=white)
![License](https://img.shields.io/badge/Licen%C3%A7a-CC%20BY--NC%204.0-lightgrey)

Material didático, códigos, notebooks e bases sintéticas do livro ***Econometria com Python: Proposta de estrutura didática e aplicada***, de **Evandro Ferreira de Avellar**.

A obra busca reunir, em uma abordagem integrada e progressiva, o rigor matemático e estatístico da Econometria clássica com a sua implementação prática e reproduzível em Python[cite: 272].

---

## 🎯 Objetivos do projeto

* Apresentar os fundamentos matemáticos e estatísticos da Econometria conectados à interpretação econômica[cite: 272].
* Implementar métodos econométricos usando ferramentas abertas do ecossistema Python[cite: 272].
* Utilizar experimentos computacionais e simulações para ilustrar propriedades dos estimadores e violações de hipóteses[cite: 272].
* Distinguir associação estatística, capacidade preditiva e inferência causal[cite: 272].
* Adotar boas práticas de pesquisa computacional reproduzível (ambientes virtuais, sementes fixas e caminhos relativos)[cite: 272, 273].

---

## 📚 Status do livro

- [x] **Elementos pré-textuais** (Capa, Folha de rosto, Créditos, Apresentação e Pré-requisitos)
- [x] **Capítulo 1:** O que é econometria?
- [x] **Capítulo 2:** Ambiente computacional e dados econômicos
- [ ] **Capítulo 3:** Probabilidade e inferência para econometria *(em breve)*
- [x] **Apêndice A:** Ferramentas matemáticas essenciais
- [x] **Apêndice B:** Fundamentos de Probabilidade, Estatística e estimação
- [ ] **Apêndice C:** Guia de Python e bibliotecas *(Seção C.1 concluída)*
- [x] **Apêndice D:** Notação, Glossário e Convenções
- [x] **Apêndice G:** Exemplo mínimo de código reproduzível

---

## 🛠️ Ambiente computacional

Todos os exemplos foram desenvolvidos e testados com as seguintes versões:

| Ferramenta | Versão | Papel principal |
| :--- | :--- | :--- |
| **Python** | `3.15.3` | Linguagem principal |
| **uv** | `0.14.0` | Gerenciamento de ambiente virtual e pacotes |
| **NumPy** | `2.5.5` | Computação numérica vetorizada e simulação[cite: 273] |
| **pandas** | `3.1.2` | Manipulação e análise de dados tabulares[cite: 273] |
| **matplotlib** | `3.11.2` | Visualização de dados e figuras[cite: 273] |
| **statsmodels** | `0.15.0` | Estimação econométrica e testes estatísticos[cite: 273] |
| **JupyterLab** | `4.7.0` | Ambiente interativo de notebooks[cite: 273] |

### Como reproduzir o ambiente

1. Clone o repositório:
   ```bash
   git clone [https://github.com/avellar1975/econometria-com-python.git](https://github.com/avellar1975/econometria-com-python.git)
   cd econometria-com-python
