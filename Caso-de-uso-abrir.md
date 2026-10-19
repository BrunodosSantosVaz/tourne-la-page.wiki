# Caso de uso abrir

## Finalidade

Validar o formato solicitado antes de delegar a leitura do arquivo ao adaptador EPUB.

## Atores

O usuário solicita abertura; o caso de uso coordena a validação da extensão e a chamada ao leitor de arquivos.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-R01.

## Fluxo principal

Conferir extensão EPUB sem distinção entre maiúsculas e minúsculas, chamar o BookReader fornecido e devolver livro ou erro preservado à interface.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Extensões diferentes são rejeitadas antes do adaptador. Erros do parser não são transformados em sucesso nem descartados pela camada de aplicação.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `crates/app-core/tests/open_book.rs:opening_rejects_other_formats_before_reaching_the_reader`
- `crates/app-core/tests/open_book.rs:opening_accepts_epub_extension_without_case_sensitivity`
