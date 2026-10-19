# Leitura e controles

## Finalidade

Oferecer leitura contínua com viewport retido, seleção natural e controles responsivos sem paginação por capítulos.

## Atores

O leitor usa índice, Play, velocidade, fontes, tamanho, alinhamento, largura, entrelinha, temas e lateral de comentários.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-R02, TL-R03, TL-R04.

## Fluxo principal

Receber capítulos progressivamente, preparar somente região visível e cache limitado, rolar sem escrita SQLite por frame e compactar controles medidos antes de colocá-los na bandeja. Configurações gerenciam temas; listas permanecem ancoradas ao gatilho.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

A renderização mantém fallback CPU e o backend adequado ao ambiente, sem forçar X11 no Wayland. Fonte e títulos escalam proporcionalmente; alças adaptativas compartilham geometria. A fidelidade semântica completa do HTML e a seleção por teclado permanecem pendentes.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `app/src/reader/transitions.rs:opening_epub_from_the_library_preserves_a_valid_widget_tree`
- `app/src/reader/diagnostics.rs:cpu_reader_review`
- `app/src/reader/diagnostics.rs:resizing_and_collapsing_cannot_leave_an_invisible_menu_open`
