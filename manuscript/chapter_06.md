# TF-IDF mede a importância real de cada palavra no seu conjunto de dados

Se você quer saber quais palavras realmente importam em um documento, contar quantas vezes elas aparecem não é suficiente. Palavras como "de", "a" e "que" aparecem centenas de vezes, mas carregam zero informação útil. O **TF-IDF** resolve esse problema combinando duas medidas complementares.

**TF (Term Frequency)** mede com que frequência um termo aparece em um documento específico. A fórmula é simples: o número de vezes que o termo aparece, dividido pelo número total de termos no documento. Se "Machine" aparece 1 vez em um documento de 6 termos, o TF é 1/6.

**IDF (Inverse Document Frequency)** mede a relevância do termo no corpus inteiro. Usa-se o logaritmo do número total de documentos dividido pelo número de documentos que contêm aquele termo. Palavras que aparecem em poucos documentos recebem IDF alto — são mais discriminantes. Palavras que aparecem em todos os documentos recebem IDF baixo ou zero.

A pontuação final é simplesmente **TF × IDF**. E o resultado é revelador.

Considere três documentos sobre Machine Learning. A palavra "Machine" aparece em dois dos três documentos. Seu TF-IDF para o documento 1 é 0.029 — um valor baixo, porque a palavra é relativamente comum no corpus. Já a palavra "fascinante" aparece em apenas um documento. Seu TF-IDF é 0.08 — quase três vezes maior. Se alguém buscar por "fascinante", o sistema sabe exatamente qual documento retornar.

> "Palavras comuns como 'de', 'são', ou nesse exemplo, 'learning', frequentemente recebem valores de TF-IDF muito baixos ou até zero. Essas palavras são chamadas de stopwords e geralmente são removidas do corpus antes do processamento."

{blurb, class: tip}
O TF-IDF é elegante na simplicidade: palavras frequentes demais no corpus perdem importância, palavras raras ganham destaque. Essa mesma lógica se conecta diretamente com RAG — quando você domina TF-IDF, entende por que certos chunks são recuperados e outros não.
{/blurb}
