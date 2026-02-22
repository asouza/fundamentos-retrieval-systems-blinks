# Information Retrieval é o motor invisível por trás de toda busca

Toda vez que você pesquisa algo no Google, busca um produto em um e-commerce ou pede algo a um assistente de voz, existe um sistema de Information Retrieval trabalhando nos bastidores. Em essência, Information Retrieval é sobre encontrar informações relevantes dentro de grandes volumes de dados com base em uma query do usuário.

Para entender como esses sistemas funcionam, pense em uma biblioteca enorme. Você precisa de um livro específico, mas existem milhões de volumes. Sem um sistema organizado, você levaria uma eternidade. Information Retrieval é justamente o sistema que permite localizar esse livro de forma rápida e eficiente.

Todo sistema de Information Retrieval se apoia em **três pilares fundamentais**:

**Indexing** é como montar um catálogo detalhado. Você pega todos os documentos, divide-os em partes menores — palavras, frases — e os armazena de uma forma que permita recuperação rápida. É o equivalente digital de um fichário de biblioteca onde cada palavra-chave aponta para os livros que a contêm.

**Querying** é o processo de consultar esse índice. Quando você digita uma busca, o sistema pega sua entrada, percorre o índice e retorna os documentos correspondentes. É como perguntar ao bibliotecário por livros sobre Machine Learning e ele consultar o catálogo para encontrá-los.

**Ranking** é o que diferencia um bom sistema de busca de um medíocre. Não basta encontrar documentos que correspondam à query — eles precisam ser ordenados por relevância, com os mais importantes aparecendo primeiro.

> "Não basta apenas encontrar os documentos que correspondem à query, eles precisam ser ordenados por relevância. Os algoritmos de ranking determinam quais documentos são mais relevantes e os colocam no topo dos resultados."

{blurb, class: tip}
Sempre que você projetar um sistema que envolva busca, pense nesses três pilares: como você indexa os dados, como processa as queries e como ranqueia os resultados. Essa estrutura se aplica desde um buscador simples em um site até pipelines complexos de RAG.
{/blurb}
