# Boolean Retrieval na prática: busca exata com índices invertidos

Enquanto o Vector Space Model trabalha com graus de similaridade, o **Boolean Retrieval Model** opera na lógica binária: um documento ou corresponde à query ou não. Pode parecer limitado, mas para buscas com critérios não negociáveis, é exatamente o que você precisa.

Na implementação prática, o curso usa a biblioteca **Whoosh** para construir um índice invertido — uma estrutura de dados que mapeia cada termo aos documentos que o contêm. O processo tem três etapas claras.

Primeiro, você define um **schema**: cada documento recebe um ID (título) e um campo de conteúdo indexável. Depois, cria o índice em um diretório no disco e alimenta-o com os documentos pré-processados. Por fim, constrói queries booleanas usando um **QueryParser**.

A query "machine AND learn" é parseada em uma cláusula AND com dois termos. O sistema percorre o índice e retorna apenas documentos que contêm **ambos** os termos. Se a query fosse "machine NOT learn", retornaria documentos com "machine" que **não** contêm "learn".

Um detalhe importante no pré-processamento para busca booleana: ao remover stopwords, é preciso **preservar os operadores lógicos**. No caso de conteúdo em português, isso significa manter "e", "ou" e "não" na lista de exceções, já que eles funcionam como AND, OR e NOT nas queries.

> "Estamos trabalhando com correspondências exatas das palavras, não dá para captar o significado. E isso é algo que está faltando aqui no momento."

Essa é a limitação fundamental do modelo booleano: ele encontra palavras, não significados. Uma busca por "machine learning" não retorna documentos sobre "aprendizado de máquina" — mesmo que falem exatamente sobre o mesmo assunto.

{blurb, class: tip}
Use Boolean Retrieval quando precisar de filtros absolutos — por exemplo, um sistema que precisa retornar apenas documentos que contenham obrigatoriamente certos termos regulatórios ou jurídicos. Para busca por significado, combine com Vector Space ou embeddings.
{/blurb}
