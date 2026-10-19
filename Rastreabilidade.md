# Rastreabilidade

O manifesto `.bigbang-docs.json` fixa o commit do código, o commit da Wiki e os hashes das fontes, ligando requisitos a páginas e cenários reais. A Fundação cobre configuração/contrato/CI. A integração cobre crates, scripts, empacotamento, fixture EPUB e recursos próprios da marca/fontes/ícones.

Avisos de terceiros copiados em assets/licenses/rust e referências visuais originais não são módulos executáveis do sistema; seus diretórios ficam fora do inventário de módulos. Os pacotes verificam hashes de todos os arquivos distribuídos, incluindo licenças. O índice de dependências registra versão e fonte original de cada notice.

A matriz demonstra cobertura documental por módulo e cenário citado; não declara cada caminho de execução testado nem toda a especificação entregue. Consulte a CI do SHA para resultados. Mínimo de 80% de linhas se aplica ao domínio/aplicação, sem UI, adaptador SQL ou harness de testes. Os testes de UI/persistência continuam executados, mesmo fora dessa métrica.

Os registros retrospectivos #11–#27 foram abertos após a implementação, por pedido do dono. Eles consolidam histórico e validação da integração, sem alegar TDD retroativo ou aprovação de candidata ainda inexistente.
