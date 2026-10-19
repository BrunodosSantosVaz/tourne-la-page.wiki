# Instalacao e fontes

## Finalidade

Executar o aplicativo fora do checkout, com identidade nativa, fontes disponíveis e dados separados por ambiente.

## Atores

O leitor instala ou extrai o pacote correspondente ao seu sistema; o desenvolvedor mantém o launcher local separado.

## Pré-condições

Utilizar a implementação da distribuição 0.x e o ambiente correto, com arquivos EPUB próprios e dados preservados. Os requisitos associados são TL-D01, TL-R03.

## Fluxo principal

Iniciar o binário, preparar o diretório do usuário, abrir SQLite e compor a janela com ícones e fontes. O catálogo lista sugestões e famílias locais; Georgia usa alternativa quando ausente.

## Validações

Os cenários de teste abaixo identificam comportamentos concretos e suas fontes. A execução aprovada deve ser consultada na CI do SHA da candidata; esta página não inventa resultados de testes ainda pendentes.

## Alternativas e erros

Ambiente inválido ou caminho inseguro interrompe a inicialização. O smoke headless propaga falha de abertura do banco. A inicialização gráfica atual ainda usa valores padrão em algumas falhas de leitura; a sinalização explícita dessas falhas é uma pendência conhecida, não uma garantia entregue. Um pacote não deve requerer caminho do computador de desenvolvimento.

## Permissões

O aplicativo opera nos arquivos da conta local e não exige acesso a servidor ou cadastro. EPUBs não são regravados; publicar exige os portões da esteira e aprovação humana do ambiente.

## Resultados

O comportamento descrito é o escopo implementado da versão 0.x. As limitações permanecem em [[Limites-e-backlog]] e os hashes/rastreabilidade no manifesto do repositório.

- `app/src/runtime_tests.rs:installed_builds_use_platform_data_without_requiring_a_checkout`
- `app/src/brand_tests.rs:bundled_icon_is_valid_and_the_same_id_is_used_for_linux_desktop_integration`
- `app/src/fonts_tests.rs:uses_georgia_when_installed_and_literata_as_the_fallback`
