# Referência de dados e formatos

Tema JSON: o aplicativo usa o modelo `ThemeDefinition` implementado em `app/src/reader.rs`; exporte um tema existente como modelo e preserve os campos/valores válidos. A importação rejeita estruturas e cores inválidas. Ainda não há limite de tamanho para o arquivo JSON; utilize arquivos de temas de procedência conhecida e tamanho pequeno. A proteção por orçamento de importação está no backlog. Não é um mecanismo de execução de plugins ou scripts.

SQLite: biblioteca de pastas e preferências versionadas por chave; arquivo `tournepage.sqlite3` no diretório do ambiente. Pastas, temas, avaliações, notas e histórico usam persistência local. Os metadados do livro são reextraídos do EPUB; não há catálogo persistente de metadados completo. Não edite o banco com o aplicativo aberto. Os arquivos `-wal` e `-shm` podem participar de uma sessão ativa.

Os pacotes contêm `manifest.json` com SHA-256 dos arquivos, licenças do aplicativo, fontes, ícones e dependências Rust. O SBOM da candidata é separado e não substitui os avisos de licença. Algumas dependências do lockfile são opcionais ou específicas de outros sistemas; sua presença no inventário não implica vinculação em todo binário.
