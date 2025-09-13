# Assistente de Políticas Internas
## Este projeto implementa um assistente virtual para responder a perguntas sobre as políticas internas da empresa Carraro Desenvolvimento. Ele utiliza LangChain e LangGraph para triar as perguntas dos usuários e fornecer respostas com base em documentos PDF fornecidos.

### Funcionalidades
<br>
Triagem de Mensagens: Classifica as perguntas em "AUTO_RESOLVER", "PEDIR_INFO" ou "ABRIR_CHAMADO" com base no conteúdo.
<br>
Auto-Resolução (RAG): Utiliza Retrieval Augmented Generation (RAG) para buscar respostas em documentos PDF relevantes.
<br>
Pedido de Informação: Solicita informações adicionais quando a mensagem do usuário é vaga.
<br>
Abertura de Chamado: Simula a abertura de um chamado para solicitações que requerem aprovação ou exceção.
