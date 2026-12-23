# A estreptomicina funcionou contra a tuberculose?

Análise em Python dos dados do ensaio clínico publicado em 1948 pelo Medical Research Council britânico, considerado um marco dos ensaios randomizados modernos.

> **Em andamento.** A estrutura e os dados estão prontos; a análise está sendo construída no notebook.

## Contexto

O estudo acompanhou 107 pacientes com tuberculose pulmonar grave, divididos por sorteio: 55 receberam estreptomicina e repouso no leito, e 52 ficaram apenas em repouso. A evolução foi avaliada por raio X ao fim de 6 meses.

## Perguntas

**Principal:** a estreptomicina aumentou a chance de melhora em 6 meses?

- O tratamento reduziu as mortes?
- O efeito se mantém após considerar a gravidade inicial dos pacientes?
- Quantos pacientes tratados desenvolveram resistência ao remédio?

## Dados

A base é a `strep_tb`, do pacote `medicaldata`, com 107 pacientes e 13 variáveis. Ela foi reconstruída a partir das tabelas do artigo original, então a combinação de características de cada paciente pode não corresponder a uma pessoa real.

As referências completas, com links para o artigo e para a base, estão em [docs/fontes.md](docs/fontes.md).

## Estrutura

```
├── data/              base original, sem alterações
├── docs/              referências
├── figures/           gráficos gerados pela análise
├── notebooks/         análise
└── requirements.txt   bibliotecas usadas
```

## Como executar

Projeto feito com Python 3.13.

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analise_estreptomicina.ipynb
```
