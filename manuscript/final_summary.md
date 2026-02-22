# Resumo Final

Os fundamentos de retrieval systems formam a base para qualquer trabalho sério com busca, processamento de linguagem natural e IA generativa. Aqui está o que você aprendeu:

**Mensagem Central:** Antes de um LLM gerar qualquer resposta, os dados certos precisam ser encontrados e entregues a ele. Retrieval é essa camada fundamental — e dominá-la é o que separa sistemas de IA que funcionam de sistemas que alucinam.

O pipeline começa com **tokenização** (quebrar texto em unidades processáveis), passa pelo **pré-processamento** (normalizar e limpar os dados), e chega à **indexação e busca** usando modelos como Boolean Retrieval (correspondência exata com lógica AND/OR/NOT), TF-IDF e Vector Space Model (similaridade vetorial com cosine similarity), ou BM25 (ranking probabilístico por relevância).

Cada modelo tem seu lugar: Boolean para critérios absolutos, TF-IDF para medir importância relativa de termos, BM25 para ranking probabilístico robusto. Sistemas reais frequentemente combinam mais de uma abordagem.

## Conselho prático

{blurb, class: tip}
Comece pelos fundamentos. Um pré-processamento bem feito com BM25 pode produzir resultados melhores que embeddings sofisticados mal configurados. Entenda tokenização, domine TF-IDF, implemente BM25 — e só então avance para embeddings e modelos neurais. A base sólida vai te poupar muito tempo e frustração.
{/blurb}
