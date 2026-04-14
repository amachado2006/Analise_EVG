# Escola Virtual de Governo (EVG) — Análise de Desempenho dos Programas

Projeto de Business Intelligence desenvolvido para análise e visualização do desempenho dos programas de capacitação da Escola Virtual de Governo (EVG), vinculada ao CEUB.

---

## Objetivo

Construir um dashboard interativo no Power BI que permita acompanhar indicadores-chave de desempenho (KPIs) relacionados a matrículas, alunos, cursos e turmas da EVG, facilitando a tomada de decisão por professores e gestores.

---

## Estrutura do Projeto

```
Analise_EVG/
├── planilha_turmas.pbip              # Arquivo principal do Power BI (formato projeto)
├── planilha_turmas.Report/           # Pasta com as definições do relatório
├── planilha_turmas.SemanticModel/    # Pasta com o modelo semântico de dados
├── .gitignore
└── README.md
```

---

## Modelo de Dados

O projeto adota um **esquema estrela**, com a tabela fato central (`fMatriculas`) conectada a quatro tabelas dimensão:

| Tabela | Tipo | Descrição |
|---|---|---|
| `fMatriculas` | Fato | Registros de matrícula com chaves estrangeiras e status |
| `DimPessoa` | Dimensão | Dados dos alunos (sexo, idade, localização, esfera, poder) |
| `DimCurso` | Dimensão | Informações dos cursos (nome, carga horária, temática) |
| `DimTurma` | Dimensão | Dados das turmas (modalidade, situação, datas) |

### Relacionamentos

- `fMatriculas.codigo_pessoa` → `DimPessoa.codigo_pessoa` (N:1)
- `fMatriculas.cod_curso` → `DimCurso.cod_curso` (N:1)
- `fMatriculas.cod_turma` → `DimTurma.cod_turma` (N:1)

---

## Dashboard

O painel foi desenvolvido com estilo visual corporativo escuro e contém:

- **KPIs:** Total de Matrículas, Total de Alunos, Taxa de Conclusão e Horas de Capacitação
- **Gráfico de colunas:** Matrículas por mês
- **Gráfico de rosca:** Distribuição por modalidade de ensino
- **Gráfico de barras horizontal:** Top cursos por número de matrículas
- **Gráfico de barras:** Matrículas por esfera administrativa
- **Tabela:** Listagem de turmas com modalidade e situação

---

## Tecnologias Utilizadas

- [Power BI Desktop](https://powerbi.microsoft.com/) — construção do dashboard
- Modelo de dados relacional (esquema estrela)
- Fonte de dados: arquivo CSV (`sample_evg_enriquecido.csv`)
- Versionamento: Git + GitHub

---

## Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/amachado2006/Analise_EVG.git
```

2. Abra o arquivo `planilha_turmas.pbip` no **Power BI Desktop**

3. Ao abrir, redirecione a fonte de dados para o caminho local do arquivo `sample_evg_enriquecido.csv`:
   - Página Inicial → Transformar dados → Configurações da fonte de dados → Alterar fonte

4. Atualize os dados e explore o dashboard

---

## Observações

> O banco de dados utilizado neste projeto é uma **amostra** de um conjunto maior. Alguns indicadores, como a taxa de conclusão e a distribuição por modalidade, podem não refletir a realidade completa do sistema EVG, sendo normalizados quando conectados à base de dados completa.

---

## Autores

Desenvolvido como projeto acadêmico no **CEUB** — Centro Universitário de Brasília.
