# 🏅 Sistema de Avaliação de Atleta

Projeto desenvolvido em **JavaScript** para calcular informações de um atleta com base em seus dados físicos e notas em uma competição.

---

## 📌 Funcionalidades

O sistema:

- ✅ Calcula a **categoria do atleta** com base na idade  
- ✅ Calcula o **IMC (Índice de Massa Corporal)**  
- ✅ Calcula a **média válida das notas**, descartando:
  - A menor nota
  - A maior nota  
- ✅ Exibe todas as informações no console  

---

## 🛠 Tecnologias utilizadas

- JavaScript  
- Node.js  

---

## 📊 Regras de Negócio

### 🏷 Categoria por idade

| Idade        | Categoria        |
|--------------|------------------|
| 9 a 11       | Infantil         |
| 12 a 13      | Juvenil          |
| 14 a 15      | Intermediário    |
| 16 a 30      | Adulto           |
| Acima de 30  | Sem categoria    |

---

### 🧮 Cálculo do IMC

IMC é calculado pela fórmula:
peso / (altura × altura)

---

### 🏆 Cálculo da Média Válida

Cada atleta possui **5 notas**.

O sistema:

1. Ordena as notas  
2. Remove a menor  
3. Remove a maior  
4. Calcula a média das 3 notas restantes  

---

## ▶️ Como executar o projeto

1. Instale o Node.js  
2. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
```
3. Acesse a pasta do projeto:
```cd nome-do-repositorio ```
4. Execute o arquivo:
```node nome-do-arquivo.js```

---

###  🎯 Objetivo do Projeto

Projeto criado para praticar:

Classes em JavaScript

Métodos

Manipulação de arrays

Ordenação

Lógica de programação

---

## 👩‍💻 Desenvolvido por
Jennifer Mandu

