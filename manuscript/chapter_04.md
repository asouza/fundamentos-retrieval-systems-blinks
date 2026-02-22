# Tokens para a IA não são palavras — são identificadores numéricos sem significado semântico

Quando você escreve "computadores" em uma query, pode parecer uma palavra simples. Mas para um modelo de IA como o GPT, essa palavra pode virar dois ou mais tokens. E é aí que muita gente se confunde: os tokens que a IA vê não são as palavras que nós vemos.

O tokenizer da OpenAI ilustra isso de forma clara. Ao inserir a frase "Machine Learning é um campo da inteligência artificial que permite que computadores aprendam padrões a partir de dados", o modelo não processa cada palavra como uma unidade. Palavras como "computadores" e "programados" são quebradas em múltiplos tokens. Palavras mais curtas e comuns tendem a ser um único token.

Cada token recebe um **Token ID** — um número identificador. O ponto final, por exemplo, sempre recebe o mesmo ID (13 no modelo GPT-4). Mas esses IDs **não têm significado semântico**. O fato de dois IDs serem numericamente próximos não significa absolutamente nada — eles são apenas identificadores, como números de matrícula.

Um detalhe importante: o sistema de tokenização evoluiu significativamente entre gerações de modelos. A mesma frase em português que gerava 90 tokens no GPT-3 gera apenas 50 tokens no GPT-4. As versões mais antigas nem reconheciam acentos corretamente, quebrando palavras acentuadas em múltiplos tokens. As versões mais recentes compactam muito mais.

> "Esses IDs, token IDs, ainda não têm relação alguma com embeddings, com vetores."

Essa distinção é fundamental: tokens e Token IDs são a primeira camada de processamento. Embeddings e vetores — que carregam significado semântico — são uma camada posterior e completamente diferente.

{blurb, class: tip}
Não se preocupe em decorar como tokenizers funcionam internamente — os modelos fazem essa contabilidade automaticamente. O importante é entender que tokens não são palavras, que palavras em idiomas com acentos e caracteres especiais podem gerar mais tokens, e que isso afeta custo e limites de contexto nas APIs.
{/blurb}
