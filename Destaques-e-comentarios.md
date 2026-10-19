# Destaques e comentarios

## Finalidade

Marcar uma seleção de texto e permitir comentário opcional no mesmo recurso, com gravação automática e edição em post-its.

## Atores

O leitor arrasta o mouse, escolhe a cor do tema, digita o comentário opcional e pode revisitar ou excluir o destaque.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-R04, TL-R06.

## Fluxo principal

Criar uma marcação ao soltar a seleção, focar o editor, preservar alterações em snapshots versionados, salvar ao trocar contexto e drenar todas as chaves no fechamento. A lateral permite escolher cor e editar textos longos.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Erro de gravação final mantém a janela aberta. Resposta antiga de outra gravação não desfaz o bloqueio de fechamento. Ao alternar A→B→A, a leitura usa o snapshot pendente mais recente.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `app/src/reader/diagnostics.rs:annotations_are_created_once_and_comments_are_optional`
- `app/src/reader/reading_history/tests.rs:switching_books_immediately_preserves_the_previous_books_last_comment`
- `app/src/reader/reading_history/tests.rs:returning_to_a_book_before_its_async_write_finishes_reads_the_pending_snapshot`
- `app/src/reader/reading_history/tests.rs:an_earlier_write_failure_cannot_unlock_the_closing_snapshot`
