# Persistencia local

## Finalidade

Guardar pastas e preferências locais em SQLite, preservando dados existentes ao reabrir o schema atual.

## Atores

A interface compõe o adaptador; somente a conta local do sistema operacional acessa seus próprios arquivos de dados.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-R06, TL-D01.

## Fluxo principal

Preparar diretório, abrir tournepage.sqlite3, configurar WAL e foreign_keys, garantir tabelas schema1 e aplicar gravações parametrizadas. Preferências por prefixo não apagam chaves de outros recursos.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Falha de I/O ou SQLite é retornada ao chamador. O teste de reabertura verifica schema1 existente; ainda não representa migração entre versões publicadas com schemas distintos.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `crates/storage/tests/library_store.rs:persists_and_deduplicates_library_folders`
- `crates/storage/tests/library_store.rs:reads_only_the_requested_preference_prefix_and_preserves_other_data`
- `crates/storage/tests/library_store.rs:reopening_schema_one_preserves_existing_folders_and_preferences`
