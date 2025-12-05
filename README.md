# 📚 Análise de Dados de Livros com SQL

## Contexto do Projeto
Este projeto realiza uma **análise exploratória utilizando SQL** sobre um banco de dados contendo informações de livros, autores, editoras, avaliações e usuários.  

O objetivo é extrair insights que apoiem decisões de negócio relacionadas a engajamento e interesses do público leitor, ajudando a identificar potenciais oportunidades para desenvolvimento de novos produtos.

## 🎯 Objetivos da Análise
1. Investigar o comportamento de avaliações e publicações de livros.  
2. Identificar editoras e autores com melhor desempenho.  
3. Analisar o engajamento dos usuários na plataforma.  
4. Responder perguntas estratégicas para apoiar tomada de decisão.

## 📂 Estrutura dos Dados
O banco de dados contém informações como:

| Tabela | Descrição |
|--------|-----------|
| `books` | Livro, autor, editora, data de publicação, número de páginas |
| `ratings` | Avaliações feitas pelos usuários |
| `users` | Perfil e comportamento dos usuários |

O conjunto de dados foi consultado diretamente com comandos SQL em um ambiente Python.

## ⚙️ Metodologia

### 1. **Conexão e inspeção dos dados**
- Acesso ao banco por meio de engine SQL  
- Visualização das primeiras entradas das tabelas  

### 2. **Consultas SQL realizadas**
As perguntas de negócio estruturadas na análise foram:

1️⃣ **Quantos livros foram lançados após 01/01/2000?**  
➡️ 819 livros identificados

2️⃣ **Para cada livro, quantas avaliações recebeu e qual a sua média?**  
➡️ O livro mais avaliado foi *“Twilight (Twilight #1)”* com **160 avaliações** e **média 3,66**

3️⃣ **Qual editora publicou mais livros com mais de 50 páginas?**  
➡️ *Penguin Books* com **42 livros**

4️⃣ **Qual autor possui a maior média de avaliação considerando apenas livros com ao menos 50 avaliações?**  
➡️ *J.K. Rowling / Mary GrandPré*

5️⃣ **Qual é o número médio de avaliações feitas por usuários que avaliaram mais de 50 livros?**  
➡️ Média de **24,33 avaliações** por usuário

### 4. **Interpretação e Conclusões**
A análise revelou insights relevantes sobre o comportamento do público leitor e o desempenho de livros no mercado editorial.

## 📈 Principais Insights

- Autores populares com grande base de fãs tendem a manter boas avaliações mesmo com alto volume de feedback.
- Editoras com portfólio mais robusto dominam o mercado de livros de maior extensão.
- Usuários que mais interagem são peças-chave para campanhas de engajamento.
- Há oportunidades para produtos que incentivem leitura frequente e trocas de recomendações.

📌 **Potenciais ações estratégicas**:
- Incentivar avaliações e recomendações sociais entre usuários ativos  
- Mapear tendências de autores e títulos com forte apelo comercial  
- Desenvolver produtos gamificados para aumentar o engajamento  

## 🛠️ Tecnologias Utilizadas

- **SQL** → consultas e extração de insights  
- **Python (pandas, SQLAlchemy)** → conexão ao banco e manipulação  
- **Jupyter Notebook** → execução, análise e documentação  
