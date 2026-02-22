# Vetores transformam texto em matemática — e tornam a busca possível

A ideia mais poderosa por trás do Vector Space Model é simples: transformar texto em vetores numéricos que podem ser comparados matematicamente. Quando você entende isso, entende como funciona toda busca moderna.

Na implementação prática com o **TfidfVectorizer** do scikit-learn, o processo funciona assim: você pega seus documentos pré-processados, aplica `fit_transform` e recebe uma **matriz TF-IDF**. Em um exemplo com 11 documentos, essa matriz tem dimensões 11×106 — cada documento é representado como um vetor de 106 dimensões, onde cada dimensão corresponde a um termo único do corpus.

Quando uma query chega — digamos, "machine learning" — ela passa pelo mesmo processo. O vectorizer cria um vetor de 106 dimensões para essa query, mesmo que ela tenha apenas duas palavras. As dimensões que não correspondem a termos da query recebem valor zero.

Com os vetores de documentos e da query em mãos, entra a **Cosine Similarity**. Essa métrica mede o ângulo entre dois vetores — quanto menor o ângulo, mais similares eles são. Documentos cujo vetor aponta na mesma "direção" que o vetor da query recebem pontuação alta.

O código é surpreendentemente enxuto: `cosine_similarity(tfidf_matrix, query_vector)` retorna um array de scores. Aplique `flatten()` para converter a matriz 2D em um array simples, ordene de forma decrescente e você tem os documentos ranqueados por relevância.

> "A ideia central aqui é transformar os dados brutos em um formato que possa ser manipulado matematicamente, o que nos permite medir similaridades entre documentos e queries."

{blurb, class: tip}
A lógica geral de qualquer retrieval é sempre a mesma: vetorize os documentos, vetorize a query, meça a distância. Essa mesma lógica se aplica tanto ao TF-IDF clássico quanto a embeddings modernos com modelos de linguagem — muda a sofisticação do vetor, mas o princípio permanece.
{/blurb}
