# 📦 Otimização de Estoque com IA: Redução de 83% no Custo Logístico

## 🎯 O Problema de Negócio
No varejo e e-commerce, o planejamento e controle da produção (PCP) e de compras enfrenta um dilema diário:
* **Comprar a menos (Ruptura):** Deixa o cliente na mão e perde margem de lucro.
* **Comprar a mais (Carrego):** Imobiliza capital e gera custos de armazenagem.

O método tradicional (Média Móvel) é reativo e gera altos custos invisíveis na operação. O objetivo deste projeto foi desenvolver um modelo preditivo capaz de antecipar a demanda de vendas, minimizando o erro financeiro e protegendo o fluxo de caixa.

## 💡 A Solução e a Lógica Aplicada
Foi desenvolvida uma solução de ponta a ponta utilizando Machine Learning (LightGBM) para prever o volume diário de itens vendidos. 

Mais do que buscar a perfeição estatística (redução do MAE), o modelo foi avaliado sob uma ótica de Engenharia de Produção, aplicando uma assimetria de custos realista:
* Custo de Ruptura (Lucro cessante): R$ 50,00 por item faltante.
* Custo de Carrego (Armazenagem): R$ 0,15 por item/dia sobrando.

## 💰 Impacto Financeiro (Simulação de 30 Dias)
Ao colocar o modelo de Inteligência Artificial para competir com a regra padrão de Média Móvel de 7 dias do PCP tradicional, os resultados foram:

* Custo PCP Tradicional: R$ 28.622,57
* Custo Modelo LightGBM: R$ 4.755,87
* ✅ Economia Gerada: R$ 23.866,70 em um único mês.
* 📉 Redução de Custos: 83,38%

## 🗄️ Dados e Reprodução do Projeto

Por questões de boas práticas, os arquivos de dados e o ambiente virtual foram ignorados no controle de versão (.gitignore). Para reproduzir o projeto localmente:

1. Origem dos Dados: Utilize a base de dados do [E-commerce Brasileiro (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Estrutura de Diretórios: Mantenha a organização abaixo para que os scripts funcionem corretamente:

├── data/
│   ├── raw/             # Coloque o arquivo .csv bruto aqui
│   └── processed/       # Onde os scripts salvarão os dados limpos
├── notebooks/
│   ├── 01_exploracao_e_limpeza.ipynb
│   ├── 02_modelagem_preditiva.ipynb
│   └── 03_business_case.ipynb
├── .gitignore
├── requirements.txt
└── README.md

3. Configuração do Ambiente:
   * Instale as dependências: pip install -r requirements.txt
   * Execute os notebooks na ordem numérica (01 -> 02 -> 03).

---
**Lucas**  
*Engenharia de Produção & Soluções em Dados*