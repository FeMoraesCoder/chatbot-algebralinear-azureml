# Assistente Virtual RAG para Revisão de Álgebra Linear 📐🤖

## 🎯 Objetivo do Projeto
Desenvolver um sistema inteligente de busca e recuperação de informações utilizando a arquitetura RAG (Retrieval-Augmented Generation). O projeto foi desenhado para processar o material "Fundamentos de Matemática Elementar - Álgebra Linear", criando um assistente de estudo que facilita a revisão de conceitos matemáticos e lógica, permitindo buscas rápidas e contextuais em materiais extensos.

## 🛠️ Tecnologias e Ambiente Utilizados
- **Microsoft Azure Machine Learning Studio:** Utilização de Compute Instances e Jupyter Notebooks.
- **Python:** Bibliotecas `langchain`, `pypdf` e `faiss-cpu`.
- **Modelos de Embeddings:** `all-MiniLM-L6-v2` via HuggingFace para vetorização de texto.
- **Ambiente Local:** Desenvolvimento e versionamento realizados via terminal no sistema operacional Fedora.

## 🚀 Arquitetura RAG Implementada
O fluxo do pipeline de dados consistiu nas seguintes etapas:
1. **Ingestão (Loader):** Leitura automática do arquivo base (`03 - Algebra Linear.pdf`).
2. **Processamento (Chunking):** Fatiamento estratégico das páginas em blocos de 1000 caracteres (com sobreposição de 100) para preservar a integridade das fórmulas matemáticas e raciocínios lógicos.
3. **Vetorização (Embeddings):** Conversão do texto em coordenadas numéricas.
4. **Armazenamento Vetorial (Vector Store):** Criação de um banco de dados temporário local utilizando FAISS, garantindo alta velocidade de busca por similaridade com **custo zero** de infraestrutura na nuvem.
5. **Recuperação Contextual (Retrieval):** Busca vetorial que retorna os trechos exatos (e suas respectivas páginas) que respondem à dúvida do usuário.

![Teste de Busca Vetorial no Azure](prints/teste_busca_algebra1.png)

![Teste de Busca Vetorial no Azure](prints/teste_busca_algebra2.png)

![Teste de Busca Vetorial no Azure](prints/teste_busca_algebra3.png)

## 💡 Insights e Possibilidades
- **Eficiência no Aprendizado:** A arquitetura RAG provou ser uma ferramenta poderosa para extrair definições precisas (como conceitos de matrizes e determinantes) de livros densos, acelerando o processo de revisão teórica.
- **Governança e Custos:** A decisão de utilizar o FAISS para processamento local dentro da Compute Instance do Azure ML permitiu implementar uma solução robusta de IA sem a necessidade de provisionar bancos vetoriais gerenciados de alto custo.
- **Escalabilidade do Projeto:** O pipeline atual pode ser facilmente escalado para ingerir volumes adicionais de pré-álgebra e lógica, criando uma base de conhecimento unificada para consultas rápidas.
