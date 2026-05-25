# 📊 Sprint 4 — Análise Estatística de Dados | Megaline

Projeto de análise de dados desenvolvido durante o curso de Data Science da [TripleTen](https://tripleten.com/), com foco em análise estatística e testes de hipóteses.

---

## 📋 Descrição do Projeto

A empresa de telecomunicações **Megaline** oferece dois planos pré-pagos: **Surf** e **Ultimate**. O objetivo deste projeto é analisar o comportamento de 500 clientes ao longo de 2018 para determinar qual plano gera mais receita, auxiliando o departamento comercial a otimizar o orçamento de publicidade.

---

## 🎯 Objetivos

- Preparar e limpar os dados de clientes, chamadas, mensagens e uso de internet
- Calcular a receita mensal gerada por cada usuário em cada plano
- Analisar o comportamento de consumo por plano (minutos, mensagens, dados)
- Testar hipóteses estatísticas sobre diferenças de receita entre planos e regiões

---

## 📁 Estrutura do Repositório

```
sprint4-analise-estatistica-megaline/
│
├── notebook.ipynb            # Notebook principal com toda a análise
├── megaline_calls.csv        # Dados de chamadas dos usuários
├── megaline_internet.csv     # Dados de uso de internet
├── megaline_messages.csv     # Dados de mensagens de texto
├── megaline_plans.csv        # Informações dos planos Surf e Ultimate
└── megaline_users.csv        # Dados cadastrais dos clientes
```

---

## 📦 Planos Analisados

| Plano | Preço Mensal | Minutos | Mensagens | Dados |
|-------|-------------|---------|-----------|-------|
| Surf | $20 | 500 min | 50 SMS | 15 GB |
| Ultimate | $70 | 3.000 min | 1.000 SMS | 30 GB |

---

## 🔍 Etapas da Análise

1. **Carregamento e inspeção dos dados** — leitura dos 5 datasets e verificação de tipos e valores ausentes
2. **Preparação dos dados** — conversão de tipos, tratamento de erros e cálculo da receita mensal por usuário
3. **Análise exploratória** — distribuição de minutos, mensagens e dados por plano (média, variância, desvio padrão e histogramas)
4. **Testes de hipóteses**:
   - A receita média dos usuários do plano Ultimate é diferente da do plano Surf?
   - A receita média dos usuários da região NY-NJ é diferente das demais regiões?
5. **Conclusão geral** com os principais insights

---

## 🛠️ Tecnologias Utilizadas

- Python 3
- Pandas
- NumPy
- Matplotlib / Seaborn
- SciPy (testes estatísticos)
- Jupyter Notebook

---

## 📈 Principais Resultados

A análise revelou diferenças estatisticamente significativas na receita gerada pelos dois planos, fornecendo embasamento para decisões de alocação do orçamento de publicidade da Megaline.

---

## 🎓 Contexto

Projeto desenvolvido no **Sprint 4** do curso de **Data Science** da TripleTen — módulo de Análise Estatística de Dados.
