# Books Spider

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Scrapy](https://img.shields.io/badge/Scrapy-60A839?logo=scrapy&logoColor=white)

Crawler em [Scrapy](https://scrapy.org/) que percorre todo o catálogo do [Books to Scrape](http://books.toscrape.com/), um site feito para praticar web scraping, e salva em JSON os livros bem avaliados e baratos.

![Primeiros livros de Books.json](docs/telas/resultado.png)

## Como rodar

```bash
git clone https://github.com/henriquessouzas/books-spider.git
cd books-spider
pip install scrapy
python Books.py
```

O resultado é gravado em `books.json`. O repositório já traz um exemplo em [Books.json](Books.json).

## Filtros

Entram no resultado os livros que custam até £50 **e** têm 4 ou 5 estrelas. Para mudar os critérios, edite a condição em `parse`, no arquivo [Books.py](Books.py).

## Dados coletados

| Campo | Tipo | Descrição |
|---|---|---|
| `title` | texto | Título |
| `price` | número | Preço em libras |
| `stars` | texto | Avaliação, de `One` a `Five` |
| `availability` | texto | Situação do estoque |

```json
{
    "title": "Sapiens: A Brief History of Humankind",
    "price": 47.99,
    "stars": "Five",
    "availability": "In stock"
}
```
