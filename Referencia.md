# Referência de dados e formatos

Tema JSON: o aplicativo usa o esquema implementado em `app-core::theme`; exporte um tema existente como modelo e preserve os campos/valores válidos. A importação deve rejeitar estrutura inválida, cores inválidas e conteúdo fora do limite. Não é um mecanismo de execução de plugins ou scripts.

SQLite: biblioteca de pastas e preferências versionadas por chave; arquivo `tournepage.sqlite3` no diretório do ambiente. Metadados, temas, avaliações, notas e histórico usam persistência local. Não edite o banco com o aplicativo aberto. Os arquivos `-wal` e `-shm` podem participar de uma sessão ativa.

Os pacotes contêm `manifest.json` com SHA-256 dos arquivos, licenças do aplicativo, fontes, ícones e dependências Rust. O SBOM da candidata é separado e não substitui os avisos de licença. Algumas dependências do lockfile são opcionais ou específicas de outros sistemas; sua presença no inventário não implica vinculação em todo binário.
