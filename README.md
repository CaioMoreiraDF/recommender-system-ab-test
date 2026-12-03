# Teste A/B: Novo Sistema de Recomendação

> **EN:** A/B test analysis of a new recommendation system for an online store (`recommender_system_test`): data diagnosis, experiment-design audit, conversion funnel by group, two-proportion z-tests with Bonferroni correction and confidence intervals for the relative lift, plus business recommendations.

## Desafio

Uma loja online testou um **novo sistema de recomendação** com novos usuários da região UE, divididos em grupo **A (controle)** e grupo **B (teste)**. O critério de sucesso era um **aumento mínimo de 10% na conversão** em cada etapa do funil: página de produto (`product_page`), carrinho (`product_cart`) e compra (`purchase`).

**Hipóteses (uma por etapa do funil)**
- H0: a taxa de alcance da etapa é igual nos grupos A e B.
- H1: a taxa de alcance da etapa difere entre os grupos A e B.

A pergunta "existe diferença?" (teste de hipótese) foi separada da pergunta "a meta de +10% foi atingida?" (intervalo de confiança do lift relativo, com o caso "inconclusivo").

## Dados

Quatro tabelas do bootcamp de Análise de Dados da TripleTen (ver [`data/README.md`](data/README.md)):

| Tabela | Linhas | Conteúdo |
|:---|:---|:---|
| `final_ab_new_users_upd_us` | 58.703 | novos usuários: cadastro, região e dispositivo |
| `final_ab_events_upd_us` | 423.761 | eventos dos usuários (login, página, carrinho, compra) |
| `final_ab_participants_upd_us` | 14.525 | participantes e grupos dos testes |
| `ab_project_marketing_events_us` | 14 | campanhas de marketing no período |

## Ações

- **Diagnóstico e tratamento** dos quatro datasets: tipos, ausentes, duplicados, padronização de regiões e filtro do teste de interesse.
- **Auditoria do desenho experimental:** público-alvo, tamanho da amostra, balanceamento entre grupos, janela de observação, contaminação por outro teste, sazonalidade e campanha de marketing.
- **Funil de conversão** (login, página de produto, carrinho e compra) por grupo, em duas amostras: UE (3.481 participantes) e UE com janela completa de 14 dias (1.660).
- **Testes estatísticos:** z-test bilateral de duas proporções por etapa, α = 5% com **correção de Bonferroni** (α ajustado ≈ 1,67%) e **intervalo de confiança do lift relativo** (método score), além de Mann-Whitney para eventos por usuário.

## Resultados

- **A meta de +10% não foi atingida:** o grupo B ficou abaixo do A em todas as etapas (lift de −2,2% a −16,0%).
- **Única diferença significativa:** `product_page` (UE: 56,2% no B contra 64,7% no A; janela completa: 55,4% contra 62,4%).
- **O experimento não foi executado como planejado:** amostra de 8,8% dos novos usuários elegíveis da UE (esperado: 15%), desbalanceamento de cerca de 3 para 1 entre A e B a partir de 14/12, 25,5% dos participantes expostos a outro teste e janela de observação incompleta.
- **O funil não é estritamente sequencial:** cerca de 69% dos compradores não registraram o evento de carrinho.

**Recomendações:** não adotar o novo sistema com base neste teste; repetir o experimento com randomização verificada, sem testes simultâneos e fora do período de festas; investigar o rastreamento de eventos e a queda em `product_page`.

## Ferramentas

Python (Pandas, NumPy, SciPy, Statsmodels, Plotly), Jupyter Notebook.

## Estrutura

- `notebooks/teste_ab_sistema_recomendacao.ipynb`: objetivo e hipóteses, limitações do desenho, diagnóstico, funil, testes e conclusões (com as saídas salvas).
- `data/`: informações sobre os dados utilizados.

## Como reproduzir

```bash
git clone https://github.com/CaioMoreiraDF/recommender-system-ab-test.git
cd recommender-system-ab-test
pip install -r requirements.txt
# colocar os 4 arquivos CSV em data/raw/ (ver data/README.md)
jupyter notebook notebooks/teste_ab_sistema_recomendacao.ipynb
```

**Autor:** Caio Moreira · [LinkedIn](https://linkedin.com/in/caio-moreira-freitas)
