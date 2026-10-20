# 🕰️ Histórico e decisões

Esta página registra marcos confirmados do Tourne la page. Mudanças do produto por versão ficam no [[Changelog]]; limitações atuais ficam em [[Limites-e-backlog]].

## Linha do tempo

| Data | Marco |
|---|---|
| **18–19/10/2026** | Definição da identidade, arquitetura desktop local e execução incremental. O produto passou a se chamar **Tourne la page**. |
| **19/10/2026** | Conclusão da implementação da versão 0.1.0 e dos ajustes locais de biblioteca, leitura contínua, temas, fontes, marcações, comentários e controles responsivos. Colunas e impressão foram retiradas do escopo. |
| **19/10/2026** | Correção do empacotamento multiplataforma. A CI preparou e verificou pacotes nativos para Linux, Windows e macOS, em x64 e ARM64. |
| **20/10/2026** | A release estável **v0.1.0** foi publicada após aprovação humana do ambiente de produção. A promoção reutilizou os binários da candidata aprovada; não houve recompilação. |

## 📦 Publicação estável v0.1.0

A execução [Publish #39246308585](https://github.com/BrunodosSantosVaz/tourne-la-page/actions/runs/39246308585) concluiu com sucesso em **20/10/2026**. A [release v0.1.0](https://github.com/BrunodosSantosVaz/tourne-la-page/releases/tag/v0.1.0) contém seis pacotes portáteis (Linux, Windows e macOS; x64 e ARM64), arquivos SHA-256 e uma SBOM CycloneDX.

A tag da release aponta para `0f3d9584ddd8bc67e9075772344dee95e6e144cd`. A promoção manteve os artefatos já aprovados, sem recompilar ou alterar seus hashes. Os pacotes passaram pelas verificações automatizadas de extração, integridade e inicialização isolada. Isso não representa uma sessão gráfica manual em cada sistema operacional.

## 🧭 Decisões de produto

- **Desktop nativo:** Rust edição 2024, Iced, SQLite e renderização própria, sem webview.
- **Dados locais:** biblioteca, progresso, preferências e anotações ficam no computador do usuário; os EPUBs originais são somente leitura.
- **Três ambientes:** local, homologação e produção usam dados separados. O modo local compila incrementalmente e não exige gerar uma release.
- **Leitor contínuo:** uma única rolagem pelo livro, índice lateral e barra de ferramentas responsiva.
- **Aparência:** a fonte da interface é separada da fonte do livro. As opções sugeridas coexistem com as fontes instaladas no computador.
- **Marcações:** selecionar um trecho cria o destaque; o comentário é opcional e fica associado à mesma anotação.
- **Distribuição:** pacotes portáteis por plataforma e arquitetura; os instaladores e certificados comerciais permanecem no backlog.

## 🧱 Decisões arquiteturais

### ADR-0001 · Stack local

O aplicativo usa Rust e Iced para a interface nativa, SQLite para dados locais e componentes próprios para o leitor. A decisão e suas alternativas estão em [[ADR-0001-stack-local]] e [[Stack]].

### ADR-0002 · Marca

O nome visível do produto, os ícones e os ativos usam **Tourne la page**. As regras e arquivos da identidade visual estão em [[ADR-0002-marca]] e [[Identidade-visual]].

### ADR-0003 · Primeira distribuição portátil

A decisão definiu pacotes portáteis por sistema e arquitetura, com executável, licenças e manifesto de hashes. A publicação estável v0.1.0 concluiu esse marco. No Linux há um lançador `AppRun` e registro opcional do atalho; no macOS o aplicativo recebe assinatura ad hoc, sem notarização comercial. Veja [[Distribuicao-nativa]].

### Processo de desenvolvimento · modo Flash

O fluxo Flash concentra a execução dos testes afetados depois das alterações, preservando os checks de CI, a revisão independente e a aprovação humana exigida para publicação em produção. O contrato local não amplia, por si só, a autorização para produção. Consulte [[Fundacao]] e [[Operacao]].

## 🔎 Correções que protegeram a primeira versão

Durante a preparação da release, foram corrigidos dois problemas de empacotamento: o uso de utilitários GNU ausentes no Bash padrão dos runners macOS e a resolução do executável no smoke test Windows. O PR [#65](https://github.com/BrunodosSantosVaz/tourne-la-page/pull/65) integrou essas correções à candidata.

Também foram incluídos limites para referências repetidas do spine EPUB, extração segura de arquivos ZIP e persistência de anotações ao trocar de livro ou fechar a janela. A descrição funcional e os cenários estão em [[Importacao-EPUB]], [[Destaques-e-comentarios]] e [[Rastreabilidade]].

## 📚 Histórico de implementação

As issues retrospectivas **#11–#27** organizaram o histórico e a documentação dos recursos já implementados. Os PRs de documentação foram revisados e integrados à `develop`; eles registram a consolidação documental feita durante a entrega, sem afirmar que testes retrospectivos foram escritos antes das implementações originais.

As propostas e PRs de distribuição estão registrados em [#43](https://github.com/BrunodosSantosVaz/tourne-la-page/pull/43), [#65](https://github.com/BrunodosSantosVaz/tourne-la-page/pull/65) e [#66](https://github.com/BrunodosSantosVaz/tourne-la-page/pull/66). Consulte também a [lista completa de PRs](https://github.com/BrunodosSantosVaz/tourne-la-page/pulls?q=is%3Apr).

---

[📜 Changelog](Changelog) · [🗺️ Limites conhecidos](Limites-e-backlog) · [🏠 Início](Home)
