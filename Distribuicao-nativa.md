# Distribuicao nativa

## Finalidade

Gerar e verificar pacotes portáteis nativos com identidade, licenças, hashes e isolamento de homologação.

## Atores

A esteira compila em seis runners nativos; o dono decide a promoção e aprova o ambiente production na interface.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-D01, TL-F01.

## Fluxo principal

Compilar a plataforma, conferir glibc no Linux, criar bundle/ZIP/tar com licenças, assinar ad hoc no macOS, gerar manifesto, validar previamente todos os caminhos do ZIP (sem travessia nem links simbólicos), extrair o resultado e verificar hashes/permissões. Executar o launcher extraído com banco temporário e comparar versão do relatório.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Build, licença ausente, hash divergente, modo executável perdido, falha de assinatura ou inicialização abortam o pacote. Publicação promove os mesmos bytes da candidata; não há certificado comercial nem comprovação gráfica automática nas versões mínimas.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `scripts/test_package.py:test_linux_bundle_contains_launcher_binary_licenses_and_verified_manifest`
- `scripts/test_package.py:test_windows_and_mac_bundles_have_platform_layouts`
- `scripts/test_package.py:test_invalid_platform_or_version_never_creates_an_archive`
