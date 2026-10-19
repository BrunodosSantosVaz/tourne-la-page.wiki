# Importacao EPUB

## Finalidade

Interpretar EPUBs locais sem executar conteúdo ativo e entregar capítulos em ordem, com títulos de navegação e metadados.

## Atores

O usuário escolhe o arquivo; o parser trata ZIP/XML/HTML como entrada não confiável e devolve dados ao aplicativo.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-S01, TL-R01, TL-R02.

## Fluxo principal

Validar entradas e mimetype, localizar OPF, ler metadados/índice, conferir referências e orçamento agregado, emitir capítulos e carregar a capa. EPUB2 NCX e EPUB3 nav têm cenários próprios.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Arquivo inválido, DRM de conteúdo, esquema URI, travessia de caminho, duplicata normalizada ou orçamento excedido produzem erro de domínio. Obfuscação de fontes permitida não é confundida com criptografia de conteúdo.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `crates/epub-core/tests/parser.rs:repeated_chapters_cannot_amplify_the_total_text_budget`
- `crates/epub-core/tests/parser.rs:rejects_excessive_spine_references_before_emitting_chapters`
- `crates/epub-core/tests/boundaries.rs:legacy_ncx_resolves_encoded_links_and_fragments_to_human_chapter_names`
- `crates/epub-core/tests/boundaries.rs:encoded_and_external_chapter_references_never_escape_the_archive`
