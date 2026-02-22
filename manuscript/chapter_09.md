# BM25 usa probabilidade para ranquear documentos por relevância

O modelo probabilístico parte de uma premissa intuitiva: para cada query, existe um conjunto ideal de documentos relevantes, e cada documento tem uma certa probabilidade de pertencer a esse conjunto. O **BM25** (Best Matching 25) é a implementação mais popular desse modelo, e ele está por trás de motores de busca reais como o Elasticsearch.

O BM25 considera vários fatores para calcular a relevância. Ele usa o **IDF** (frequência inversa de documentos) — o mesmo conceito do TF-IDF — para ponderar a importância dos termos. Mas vai além: ele normaliza pela frequência do termo no documento e pelo comprimento do documento, evitando que documentos longos sejam artificialmente favorecidos.

Na implementação prática com a biblioteca `rank_bm25`, o processo é direto: você tokeniza os documentos, inicializa o modelo BM25 com esses tokens e chama `get_scores` passando a query tokenizada. O resultado é um array de scores — quanto maior o valor, mais relevante é o documento.

Um ponto crucial destacado no curso: ao contrário do modelo booleano, **não remova stopwords ao usar BM25**. O modelo foi projetado para lidar com elas naturalmente através do IDF. Remover stopwords pode até prejudicar os resultados, porque certas palavras aparentemente irrelevantes carregam significado contextual que o BM25 sabe ponderar.

> "Não devemos remover as stopwords ao construir BM25. O BM25 foi projetado para lidar com stopwords, e ele também usa o IDF, a frequência inversa dos documentos."

Para ordenar os resultados, basta usar `numpy.argsort` no array de scores e inverter a ordem para que os documentos mais relevantes apareçam primeiro.

{blurb, class: tip}
O BM25 é uma escolha excelente como baseline para qualquer sistema de retrieval. Ele é rápido, não precisa de GPU, não depende de embeddings e produz resultados surpreendentemente bons. Muitos pipelines de RAG modernos usam BM25 como primeiro estágio de filtragem antes de aplicar reranking com modelos mais sofisticados.
{/blurb}
