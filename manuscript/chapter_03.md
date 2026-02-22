# Preprocessing transforma texto ruidoso em dados prontos para análise

Tokenizar o texto é só o começo. Se você jogar os tokens brutos diretamente em um algoritmo de busca, vai ter resultados ruins. O motivo? Texto real é cheio de ruído — pontuações, variações de maiúsculas e minúsculas, palavras irrelevantes. É por isso que o **preprocessing** (pré-processamento) é uma etapa tão fundamental.

O pré-processamento é onde você pega o texto bruto e o transforma em uma forma limpa e padronizada para análise. Três operações formam a base desse processo:

**Conversão para minúsculas** garante que "Machine" e "machine" sejam tratados como a mesma entidade. Sem isso, o algoritmo os consideraria tokens completamente diferentes, diluindo a relevância de ambos.

**Remoção de caracteres não alfanuméricos** elimina pontuações, símbolos e caracteres especiais que introduzem ruído na análise. Vírgulas, pontos e traços geralmente não carregam informação útil para busca.

**Remoção de stopwords** descarta palavras de conexão como "de", "em", "a", "o" — palavras tão frequentes que aparecem em praticamente todos os documentos e, portanto, não ajudam a diferenciar um documento do outro. Porém, cuidado: em alguns contextos (como busca booleana), palavras como "e", "ou" e "não" têm significado lógico e devem ser preservadas.

> "Justamente nessa etapa é onde a maioria dos RAGs falham. Na construção dos chunks."

Essa observação do curso é crucial. O pré-processamento não é apenas uma formalidade — é o ponto onde decisões aparentemente pequenas (remover ou não stopwords? manter ou não acentos?) impactam diretamente a qualidade dos resultados de busca.

{blurb, class: tip}
Crie uma função de pré-processamento reutilizável que encapsule as três operações (lowercase, tokenização, filtragem). Use-a de forma consistente tanto nos documentos do índice quanto nas queries do usuário — aplicar regras diferentes nos dois lados é uma fonte comum de bugs em sistemas de retrieval.
{/blurb}
