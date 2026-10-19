# Segurança

O aplicativo é desktop de usuário único, sem login, API HTTP, servidor remoto ou serviço multiusuário. Regras de autorização web, CORS e limitação de endpoints não se aplicam à arquitetura atual; novos serviços exigem análise própria. O navegador nunca acessa o SQLite.

EPUBs são entrada não confiável. O parser limita tamanho de arquivo/entrada, razão de descompressão, caminhos e referências. O agregado de leitura é limitado a 256 MiB, e o spine a 10 mil referências, antes da emissão de capítulos. Repetir um recurso no spine não contorna o orçamento. Falhas devem ser exibidas sem executar conteúdo do livro.

Conteúdo do EPUB não executa JavaScript, abre rede nem altera seus arquivos. Preferências e notas são locais e não são telemetria. Isso não equivale a sandbox do sistema operacional nem proteção contra malware que já tenha acesso à sua conta. Não há criptografia própria da biblioteca.

A esteira exige checks de integridade, lint, compilação, testes, cobertura e scanners sem enfraquecimento para obter verde. Um scanner ignorado não vale como executado. Vulnerabilidade grave ou crítica aberta bloqueia a produção. Relatos sensíveis seguem [SECURITY.md](https://github.com/BrunodosSantosVaz/tourne-la-page/blob/main/SECURITY.md).
