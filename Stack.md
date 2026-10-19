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

## Dependências diretas permitidas

<!-- bb:dependencias:inicio -->
| Pacote | Ecossistema | Faixa de versão | Para quê | ADR |
| --- | --- | --- | --- | --- |
| app-core | cargo | workspace local | Componente da stack Rust aprovada e fixada | ADR-0001 |
| ego-tree | cargo | =0.11.0 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| epub-core | cargo | workspace local | Componente da stack Rust aprovada e fixada | ADR-0001 |
| fontdb | cargo | =0.24.0 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| iced | cargo | =0.14.0 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| iced_runtime | cargo | =0.14.0 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| image | cargo | =0.25.10 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| percent-encoding | cargo | =2.3.2 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| rfd | cargo | =0.17.2 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| roxmltree | cargo | =0.21.1 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| rusqlite | cargo | =0.40.2 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| scraper | cargo | =0.27.0 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| serde | cargo | =1.0.229 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| serde_json | cargo | =1.0.154 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| storage | cargo | workspace local | Componente da stack Rust aprovada e fixada | ADR-0001 |
| thiserror | cargo | =2.0.21 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| tokio | cargo | =1.53.3 | Componente da stack Rust aprovada e fixada | ADR-0001 |
| zip | cargo | =9.0.5 | Componente da stack Rust aprovada e fixada | ADR-0001 |
<!-- bb:dependencias:fim -->
