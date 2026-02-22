# Retrieval é a base invisível do RAG e da IA generativa moderna

Todo o percurso do curso — tokenização, pré-processamento, TF-IDF, Boolean Retrieval, BM25 — converge para um ponto: esses são os fundamentos sobre os quais se constrói o **RAG (Retrieval Augmented Generation)**, uma das técnicas mais importantes da IA generativa atual.

O RAG funciona de forma simples em conceito: em vez de depender apenas do conhecimento interno de um modelo de linguagem (que pode estar desatualizado ou ser impreciso), você **recupera** documentos relevantes de uma base de conhecimento e os passa como contexto para o modelo gerar uma resposta. A qualidade dessa resposta depende diretamente da qualidade do retrieval.

Quando o retrieval falha, o modelo recebe contexto irrelevante e gera respostas ruins — é o famoso "garbage in, garbage out". E como o curso destaca, a maioria dos RAGs falha justamente na etapa de pré-processamento e construção dos chunks. Não no modelo de linguagem.

Cada técnica vista no curso tem seu papel nesse ecossistema:

- **Tokenização e preprocessing** definem como os dados são preparados e indexados — e erros aqui se propagam para todas as etapas seguintes.
- **TF-IDF e Vector Space Model** são a base conceitual para entender como embeddings modernos funcionam — a lógica de vetorizar texto e medir similaridade é a mesma.
- **Boolean Retrieval** serve como filtro rígido quando você precisa de critérios não negociáveis.
- **BM25** continua sendo usado como componente de retrieval em sistemas de produção, frequentemente combinado com embeddings em abordagens híbridas.

> "Quando formos construir uma aplicação real, o que importa é pegar o conteúdo e o contexto e então passar isso para o LLM para gerar uma resposta satisfatória."

{blurb, class: tip}
Antes de investir em embeddings sofisticados e modelos caros, domine os fundamentos. Um BM25 bem configurado com bom pré-processamento pode superar um sistema de embeddings mal implementado. Construa sobre bases sólidas.
{/blurb}
