# 📜 Changelog

Mudanças relevantes do Tourne la page organizadas por versão, seguindo [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e [SemVer](https://semver.org/lang/pt-BR/).

[⬇️ Baixar versões](https://github.com/BrunodosSantosVaz/tourne-la-page/releases) · [🏠 Início](Home) · [🧭 Limites conhecidos](Limites-e-backlog)

---

## [0.1.0] — 2026-10-20 · Estável

### Adicionado

- Primeira versão estável do leitor EPUB desktop para Windows, macOS e Linux.
- Seis pacotes portáteis: x64 e ARM64 para cada sistema. Cada pacote inclui manifesto de hashes; a release também publica arquivos SHA-256 e SBOM CycloneDX.
- Biblioteca com capas, busca, categorias, favoritos, notas, comentários pessoais e progresso de leitura.
- Leitor de rolagem contínua, índice do livro, fontes locais, temas editáveis, marcações e comentários associados.

### Corrigido

- Preserva gravações pendentes ao trocar de livro ou fechar o aplicativo.
- Limita o trabalho agregado durante a leitura de EPUBs com referências repetidas.
- Valida caminhos de extração ZIP antes de escrever arquivos.
- Corrige preparo de ferramentas GNU nos pacotes macOS e inicialização do launcher no smoke test Windows.
- Mantém um único botão de fechar no cabeçalho do modal Sobre em janelas menores.

### Publicação

A [release v0.1.0](https://github.com/BrunodosSantosVaz/tourne-la-page/releases/tag/v0.1.0) promoveu os pacotes da candidata aprovada, sem recompilação. Consulte [[Historico]] para as decisões e verificações da entrega.

---

## [Não publicado]

Ainda não há mudanças posteriores à versão estável publicadas em uma nova release.
