# Stack

| Componente | Decisão |
|---|---|
| Linguagem | Rust edição 2024; toolchain estável fixada em rust-toolchain.toml, atualmente 1.99.1 |
| Interface | Iced 0.14.0, widgets 0.14.2; janela nativa sem webview |
| Dados | SQLite incorporado por rusqlite; WAL e foreign_keys |
| EPUB | ZIP, XML/HTML analisados em Rust; sem JavaScript do livro |
| Renderização | wgpu e tiny-skia; seleção automática e fallback por CPU |
| Fontes | fontdb, fontes locais; quatro sugestões de leitura |
| Automação | Python 3.12+ na CI; Big Bang 3.1.0, perfil compiled |
| Licença | MIT do aplicativo; fontes OFL, Lucide ISC, dependências com notices próprios |

As versões diretas são fixadas nos manifestos e transitivas em Cargo.lock; não atualizar silenciosamente no build. Antes de uma atualização, verificar a estável disponível, compatibilidade e avisos de segurança. A preferência do dono por versões estáveis atuais não autoriza versões preliminares nem ignorar o lockfile.

Não há backend remoto, serviço web, banco acessível pelo navegador ou dependência de Python/Rust instalada para executar os binários publicados. O Python opcional do Linux registra apenas o atalho desktop.
