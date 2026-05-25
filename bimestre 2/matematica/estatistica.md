# Matemática — Estatística
### 2º Bimestre · Atividades de Casa

---

## Mapa dos Conteúdos

```
ESTATÍSTICA
├── 1. Conceitos Iniciais
│   ├── População e Amostra
│   └── Variáveis (qualitativas e quantitativas)
├── 2. Organização de Dados
│   ├── Rol (dados em ordem)
│   ├── Tabela de frequência
│   └── Gráficos (barras, setores, histograma)
├── 3. Medidas de Tendência Central
│   ├── Média Aritmética
│   ├── Mediana
│   └── Moda
└── 4. Medidas de Dispersão
    ├── Amplitude
    ├── Variância
    └── Desvio Padrão
```

---

## 1. Conceitos Iniciais

| Conceito | Definição | Exemplo |
|---|---|---|
| **População** | Conjunto total de elementos estudados | Todos os alunos da escola |
| **Amostra** | Parte representativa da população | 50 alunos sorteados |
| **Variável qualitativa** | Descreve qualidade/categoria | Cor dos olhos, estado civil |
| **Variável quantitativa discreta** | Números inteiros contáveis | Número de filhos, quantidade de livros |
| **Variável quantitativa contínua** | Números com casas decimais | Altura, peso, temperatura |

---

## 2. Organização de Dados

### Rol
Lista dos dados em **ordem crescente**. Sempre faça o rol antes de calcular mediana e moda.

> Ex: `8, 3, 5, 9, 3, 7` → Rol: `3, 3, 5, 7, 8, 9`

### Tabela de Frequência

| Termo | Símbolo | Significado |
|---|---|---|
| Frequência absoluta | fi | Quantas vezes o valor aparece |
| Frequência relativa | fri | fi ÷ total (pode ser em %) |
| Frequência acumulada | Fi | Soma das frequências até aquele ponto |

**Exemplo de tabela:**

| Nota | fi | fri | Fi |
|---|---|---|---|
| 5 | 2 | 10% | 2 |
| 7 | 8 | 40% | 10 |
| 8 | 6 | 30% | 16 |
| 9 | 4 | 20% | 20 |
| **Total** | **20** | **100%** | — |

---

## 3. Medidas de Tendência Central

### Média Aritmética (x̄)

```
x̄ = (soma de todos os valores) ÷ (quantidade de valores)
```

**Exemplo:** Notas: 6, 8, 7, 9, 5
```
x̄ = (6 + 8 + 7 + 9 + 5) ÷ 5 = 35 ÷ 5 = 7
```

**Média Ponderada** (quando há pesos diferentes):
```
x̄p = (v1×p1 + v2×p2 + ...) ÷ (p1 + p2 + ...)
```

> Muito usada em notas escolares com pesos diferentes por avaliação.

---

### Mediana (Md)

É o valor **central** do rol. Passos:
1. Ordene os dados (faça o rol)
2. Conte quantos elementos há (n)

```
n ímpar  → mediana = elemento do meio
n par    → mediana = média dos dois elementos centrais
```

**Exemplo com n ímpar:** `3, 5, 7, 9, 11` → Md = **7** (3º elemento)

**Exemplo com n par:** `3, 5, 7, 9` → Md = (5 + 7) ÷ 2 = **6**

---

### Moda (Mo)

É o valor que **mais se repete**. Não exige cálculo, apenas contagem.

| Situação | Nome |
|---|---|
| Um valor se repete mais | Unimodal |
| Dois valores empatam | Bimodal |
| Três ou mais valores empatam | Multimodal |
| Nenhum valor se repete | Amodal (sem moda) |

**Exemplo:** `2, 3, 3, 5, 7, 9, 9, 9` → Mo = **9** (aparece 3 vezes)

---

### Quando usar cada medida?

| Medida | Quando usar | Sensível a valores extremos? |
|---|---|---|
| Média | Dados sem discrepâncias grandes | Sim |
| Mediana | Dados com valores muito altos ou baixos | Não |
| Moda | Dados qualitativos ou com muitas repetições | Não |

> **Dica:** Se a questão tiver um valor muito diferente dos outros (ex: salário de um CEO numa lista de salários comuns), a **mediana** representa melhor o grupo do que a média.

---

## 4. Medidas de Dispersão

### Amplitude (A)
```
A = Maior valor − Menor valor
```
Simples, mas não considera a distribuição interna dos dados.

---

### Variância (σ²)

Mede o quanto os dados se afastam da média.

**Passos:**
1. Calcule a média (x̄)
2. Subtraia a média de cada valor: (xi − x̄)
3. Eleve ao quadrado: (xi − x̄)²
4. Some todos os quadrados
5. Divida pelo total de elementos (n)

```
σ² = Σ(xi − x̄)² ÷ n
```

---

### Desvio Padrão (σ)

```
σ = √variância
```

- Quanto **menor** o desvio padrão → dados concentrados perto da média
- Quanto **maior** → dados mais espalhados

---

## Exemplo Completo Resolvido

**Dados:** Alturas em cm: `165, 170, 158, 170, 182, 165, 170`

**Rol:** `158, 165, 165, 170, 170, 170, 182`

**Média:**
```
(158 + 165 + 165 + 170 + 170 + 170 + 182) ÷ 7 = 1180 ÷ 7 ≈ 168,6 cm
```

**Mediana:** n = 7 (ímpar) → 4º elemento = **170 cm**

**Moda:** 170 aparece 3 vezes → **Mo = 170 cm** (unimodal)

**Amplitude:** 182 − 158 = **24 cm**

**Variância:**
```
(xi − x̄)²:
(158−168,6)² = 112,36
(165−168,6)² = 12,96 → ×2 = 25,92
(170−168,6)² = 1,96  → ×3 = 5,88
(182−168,6)² = 179,56

σ² = (112,36 + 25,92 + 5,88 + 179,56) ÷ 7 = 323,72 ÷ 7 ≈ 46,2
```

**Desvio Padrão:** σ = √46,2 ≈ **6,8 cm**

---

## Checklist para Resolver Exercícios

- [ ] Identificar o que está sendo pedido
- [ ] Fazer o rol (ordenar os dados)
- [ ] Calcular a média (somar e dividir pelo total)
- [ ] Encontrar a mediana (elemento central do rol)
- [ ] Identificar a moda (valor mais frequente)
- [ ] Se pedido: calcular amplitude, variância e desvio padrão
- [ ] Verificar a unidade (nota, cm, kg, R$...)
