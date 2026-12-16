# NLP Semantic Search

Projeto de estudo sobre recuperação de informação em português, comparando busca lexical com TF-IDF e busca semântica com embeddings.

## Notebook

Abra `notebooks/01-introducao-busca-semantica.ipynb` no Jupyter ou VS Code. O notebook cobre:

- Vetorização TF-IDF e similaridade de cosseno.
- Busca com embeddings multilíngues.
- Comparação por Recall@3 e análise de erros.

## Como executar

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute as células do notebook em ordem. Na primeira execução, o modelo de embeddings será baixado.

## Escopo

Os documentos e rótulos são didáticos e pequenos. Os resultados servem para demonstrar conceitos, não para estimar desempenho em produção.
