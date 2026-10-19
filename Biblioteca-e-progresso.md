# Biblioteca e progresso

## Finalidade

Organizar capas, metadados, favoritos, avaliações, comentários pessoais e todas as leituras iniciadas ainda não concluídas.

## Atores

O leitor filtra a biblioteca, abre detalhes pelo lápis, avalia por estrelas e favorece os títulos pelo coração.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-R01, TL-R05, TL-R06.

## Fluxo principal

Exibir capas na largura disponível, aplicar busca e filtro, registrar avaliação e comentário, abrir o livro e atualizar o maior percentual atingido. Lendo ordena os iniciados abaixo de 100% pelo acesso mais recente.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Campos pessoais não alteram o EPUB. Releitura não reduz o progresso máximo; carregamento parcial ou posição inválida não conclui o livro. Histórico antigo permite apenas estimativa por capítulo.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `app/src/reader/reading_history/tests.rs:reading_lists_every_started_unfinished_book_in_recent_order`
- `app/src/reader/reading_history/tests.rs:closing_from_library_flushes_ratings_favorites_and_book_comments_without_a_reader`
- `app/src/reader/reading_history/tests.rs:partial_loading_and_invalid_positions_never_mark_a_book_as_finished`
