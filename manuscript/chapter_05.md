# Três modelos de retrieval, três formas de encontrar o que você procura

Nem toda busca é igual. Às vezes você sabe exatamente o que quer — um livro específico, com critérios rígidos. Outras vezes, está explorando, aberto a descobertas. É por isso que existem diferentes modelos de retrieval, cada um otimizado para um tipo de necessidade.

O **Boolean Retrieval Model** funciona como um sistema de filtros rígidos. Você especifica critérios exatos usando operadores lógicos: AND, OR e NOT. Buscar "Smartphone AND Samsung AND menos de mil" retorna apenas produtos que atendem a **todos** os critérios simultaneamente. É tudo ou nada — ou o documento atende, ou não. Não existe meio-termo nem classificação por relevância. É simples, preciso e previsível.

O **Vector Space Model** é mais flexível. Em vez de filtrar por critérios binários, ele entende que uma busca como "smartphone com boa câmera para fotos" pode significar coisas diferentes para pessoas diferentes. Ele classifica os documentos com base em quão bem eles combinam com a descrição, usando uma medida matemática de similaridade. É ótimo para descobrir opções que você não havia considerado, mas que ainda são relevantes.

O **Probabilistic Retrieval Model** funciona como um sistema de recomendação inteligente. Ele analisa padrões — compras anteriores, comportamento de usuários similares — e calcula a **probabilidade** de um documento ser relevante para você. Quanto mais dados o sistema tem, melhor ele fica.

> "Você usaria o Boolean Model se tivesse requisitos muito específicos e não negociáveis. O Vector Space Model se quisesse ver uma variedade de opções. E o Probabilistic Model se estivesse procurando inspiração com base no que outros usuários com perfil similar compraram e gostaram."

{blurb, class: tip}
Na prática, escolha o modelo com base na natureza da busca. Filtros rígidos? Boolean. Busca por similaridade semântica? Vector Space. Recomendação baseada em padrões? Probabilistic. Sistemas reais frequentemente combinam mais de um modelo.
{/blurb}
