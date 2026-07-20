<h1 align="center">🏫 NYC Schools: Explorando o Desempenho no SAT</h1>

<p align="center">
  <img src="images/schoolbus.jpg" width="500" alt="Escola de NYC">
</p>

<p align="center">
  <em>Uma análise exploratória de dados sobre o desempenho das escolas de Nova York no SAT</em>
</p>

---

## 📖 Sobre o projeto

Todos os anos, milhares de estudantes do ensino médio na cidade de Nova York fazem o **SAT**, teste padronizado amplamente utilizado para admissões universitárias nos Estados Unidos. Este projeto explora dados de desempenho de centenas de escolas públicas de NYC para responder perguntas específicas usando Python e pandas.

## ❓ Perguntas respondidas

1. Quais escolas de NYC têm os melhores resultados em matemática?
2. Quais são as 10 escolas com melhor desempenho com base nas pontuações combinadas do SAT (matemática + leitura + redação)?
3. Qual único distrito (borough) tem o maior desvio padrão na pontuação combinada do SAT?

## 🛠️ Tecnologias utilizadas

- Python 3
- Pandas
- Jupyter Notebook

## 📂 Estrutura do repositório

```
EscolasPublicasNY/
├── main.ipynb          # Notebook com a análise
├── schools.csv         # Dataset utilizado
├── images/
│   └── schoolbus.jpg   # Imagem usada no notebook
├── requirements.txt     # Dependências do projeto
└── README.md
```

## ▶️ Como executar

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/EscolasPublicasNY.git
cd EscolasPublicasNY

# Crie um ambiente virtual (opcional, mas recomendado)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Instale as dependências
pip install -r requirements.txt

# Abra o notebook
jupyter notebook main.ipynb
```

## 📊 Dataset

O arquivo `schools.csv` contém informações sobre escolas públicas de Nova York, incluindo nome da escola, distrito (borough) e médias de pontuação em matemática, leitura e redação no SAT.

## 👤 Autor

Feito como projeto de estudo em análise de dados.
