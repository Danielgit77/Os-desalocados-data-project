# Os Desalocados: predição de cancelamento de alunos (churn)

Projeto da disciplina **Data Project: Modeling & Implementation** (Faculdade Impacta, 2º semestre de 2026), seguindo o CRISP-DM. O modelo estima a probabilidade de um aluno de um estúdio de artes marciais cancelar a matrícula nos **próximos 60 dias**, para que a equipe possa priorizar ações de retenção.

O relatório completo está em [`docs/relatorio_final.docx`](docs/relatorio_final.docx).

## Resultados principais

| Métrica | Resultado |
|---|---|
| ROC-AUC no teste final (25% dos alunos) | 0,752 (IC 95%: 0,69 a 0,81) |
| ROC-AUC na validação cruzada | 0,710 ± 0,063 |
| ROC-AUC em alunos novos (uso único) | 0,678 (IC 95%: 0,63 a 0,73) |
| F1 da classe cancelamento | 0,218 (alertar todos os alunos daria cerca de 0,10) |
| Recall nos 20% de maior risco | 0,481 |
| Silhouette (clustering, 3 grupos) | 0,233 |

Modelo escolhido: **Regressão Logística** com regularização forte, por ter desempenho equivalente ao dos modelos mais complexos (Random Forest, Gradient Boosting, Árvore de Decisão) e por permitir explicar o motivo de cada alerta. O cancelamento é raro (cerca de 5,7% das observações), por isso a acurácia (0,90) não é a métrica principal.

Na lista de risco de 30/09/2026, a faixa Alta (10% dos alunos) tem 17% de cancelamento observado, contra 3% na faixa Baixa. Os 20% de maior risco concentram cerca de 48% dos cancelamentos.

## Estrutura do repositório

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── base_dimensional_v2.xlsx      # base completa (fatos, dimensões e abas do modelo)
│   ├── validacao_500_alunos.csv      # alunos novos, usados uma única vez na validação
│   └── robustez_cenarios.csv         # resultado do modelo em cenários alternativos
├── notebooks/
│   └── modelo_churn_v2.ipynb         # pipeline completo, já executado
├── resultados/                       # tabelas e gráficos gerados pelo notebook
└── docs/
    └── relatorio_final.docx          # relatório final do projeto
```

### Dados (`data/base_dimensional_v2.xlsx`)

Modelo dimensional (esquema estrela), de 01/10/2025 a 30/09/2026, com 1.000 alunos:

| Aba | Conteúdo |
|---|---|
| `fato_frequencia` | 60.777 check-ins de treino |
| `fato_pagamento` | 9.552 parcelas mensais e atrasos |
| `dim_aluno`, `dim_modalidade`, `dim_graduacao`, `dim_tempo` | Cadastro, turmas, faixas e calendário |
| `ml_snapshot_churn_60d` | Tabela usada no treino (aluno por mês, 25 variáveis e o alvo) |
| `ml_score_risco_atual` | Risco de cancelamento por aluno em 30/09/2026, com faixa e motivo principal |
| `Relacionamentos`, `Notas_PowerBI` | Guia para ligar as tabelas no Power BI |

Os dados são **sintéticos**, produzidos para o projeto a partir das regras operacionais do estúdio; não há registros pessoais reais. Os resultados refletem as premissas usadas e devem ser validados com dados reais antes de qualquer uso operacional (ver relatório, etapa 2).

## Metodologia

1. **Observações mensais:** a cada fim de mês, uma "foto" de cada aluno ativo. O alvo é cancelar nos 60 dias seguintes.
2. **Sem vazamento de dados:** as 25 variáveis (frequência, recência, atrasos de pagamento, tempo de casa e cadastro) usam só informação até a data de corte. O notebook tem um teste automático dessa regra, e com o alvo embaralhado o AUC cai para 0,51.
3. **Validação por aluno:** o mesmo aluno nunca aparece no treino e na validação. 25% dos alunos ficam reservados como teste final.
4. **Desbalanceamento:** ponderação de classes, sem SMOTE (as linhas de um aluno são correlacionadas).
5. **Modelos:** Árvore de Decisão, Regressão Logística, Random Forest e Gradient Boosting, ajustados com `RandomizedSearchCV`. A regra de escolha do campeão foi fixada antes da busca: maior AUC de validação cruzada e, dentro de 1 erro-padrão, o modelo mais simples.
6. **Avaliação complementar:** alunos novos usados uma única vez, cenários alternativos, calibração das probabilidades, limiar pelo custo do contato e utilidade dos grupos de clustering.

## Como executar

Requer Python 3.10 ou superior.

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook modelo_churn_v2.ipynb
```

Execute o notebook a partir da pasta `notebooks/`: ele lê os dados de `../data/` e grava tabelas e gráficos em `../resultados/`. Os caminhos podem ser trocados com as variáveis de ambiente `DATA_DIR` e `RES_DIR`. A execução completa leva alguns minutos, e as sementes são fixas, então os resultados se repetem.

## Limitações

- Base sintética: o desempenho real do modelo no estúdio pode ser diferente (o notebook mostra a variação em cenários alternativos, com AUC entre 0,58 e 0,80).
- O F1 é baixo porque a classe é rara e há saídas abruptas sem sinal prévio nos dados.
- O teste de 25% foi consultado duas vezes; a avaliação em alunos novos é a estimativa feita com uso único.
- O ganho das ações de retenção ainda não foi medido; é uma expectativa de negócio.

## Próximos passos

Validar com dados reais do estúdio (mínimo de 12 meses), rodar o modelo em modo sombra por 2 a 3 ciclos mensais e, depois, um teste A/B com grupo de controle para medir o retorno das ações de retenção.
