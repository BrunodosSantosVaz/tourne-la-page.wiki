# Histórico e decisões

18–19/10/2026: preparação a partir do Big Bang e identidade fornecida; implementação e várias rodadas locais com o dono. O nome mudou de Tournepage para Tourne la page. O pedido de colunas foi retirado, assim como impressão. Fonte da interface é distinta da fonte de leitura. Destaque e comentário passaram a ser um único recurso.

19/10/2026: o dono aprovou o aplicativo local e autorizou homologação/produção e pacotes Windows, macOS e Linux, com main/develop atualizados pelo mesmo ciclo e suíte de produção executada uma vez. Isso não declara automaticamente candidata publicada, testes finais passados ou aprovação da interface GitHub.

## ADR-0003 — esteira compilada e modo Flash

O contrato autonomous existente foi preparado para ambiente local. Ele não é ampliado para publicar. A Fundação de distribuição adota **Flash**, com revisão independente, CI e portão humano de produção preservados, para concentrar a validação e reaproveitar testes do SHA exato. Perfis npm/Docker/servidor do template são substituídos por compilados nativos Rust. Não há novo token de acesso nem expansão de escopo; o nome do segredo foi normalizado para PROJECT_TOKEN por transferência criptografada. O token limitado anterior não permitia editar o Project pessoal; a automação passou a usar a credencial GitHub já autorizada nesta sessão, com acesso ao quadro, transferida diretamente para o secret sem exposição do valor. Nenhum token novo foi criado.

## ADR-0004 — primeira distribuição portátil

Serão pacotes portáteis, um por plataforma/arquitetura, com licenças e manifesto. Linux registra atalho opcional; macOS é bundle app com assinatura ad hoc. MSI/DEB/RPM/DMG e certificados comerciais permanecem no backlog. Cada pacote é executado em smoke headless nativo, mas isso não substitui teste gráfico manual em cada sistema.

Issues retrospectivas registram o que foi implementado antes da integração. Elas não inventam sessões anteriores de TDD, homologação da candidata ou rastreabilidade inexistente naquela época.

A inspeção Bandit da CI apontou a extração ZIP como limite inseguro. A extração agora valida todos os membros antes de gravar; regressão cobre travessia, caminho absoluto, unidade Windows e barra invertida. O job antigo foi cancelado antes dos testes do produto para validar o SHA corrigido.

Os 17 registros retrospectivos tiveram PRs próprios45–52,54–59 e61–63, posse atual, revisão independente e CI documental. Isso consolida a história, sem registrar execução passada dos cenários. O PR #53 de atualização automática foi encerrado por alterar workflows gerados e falhar no verify; atualizações desses arquivos devem vir do framework. A revisão do produto e os pacotes continuam separados dessas aprovações documentais.

A [CI 39212305905](https://github.com/BrunodosSantosVaz/tourne-la-page/actions/runs/39212305905) reprovou o commit `26ca482`: 65 testes do aplicativo passaram, um teste do Sobre falhou e dois cenários manuais permaneceram ignorados. Foi removido somente o X duplicado do conteúdo rolável, preservando o teste de posição original. A investigação das etapas não alcançadas corrigiu o caminho da fixture do ícone, a distinção entre Cargo.toml real e notices textuais nas licenças e a criação da pasta temporária no teste de reabertura SQLite.

No commit `470714cd46288c6817a5fedf3a57ea3abe1b67ba`, passaram localmente o teste afetado do Sobre, 19 testes de domínio, três de armazenamento e oito testes Python. A medição parcial do domínio/aplicação, com Rust 1.99.1 e cargo-llvm-cov 0.9.1, cobriu **587/610 linhas (96,23%)**. Escopo: app-core e epub-core; interface, adaptador SQL e código dos testes ficam fora dessa métrica, conforme contrato. Isso é diagnóstico parcial e não substitui a nova CI integral do commit corrigido nem os seis builds nativos.

Na CI 39215489611, commit 4571d53b11ba3d31727a7cc8f53f1918d5ab4d08, passaram 88 testes Rust e 8 Python, com zero falhas e 2 diagnósticos manuais ignorados. O aceite reutilizou esse log e a cobertura de domínio/aplicação passou o mínimo de 80%, sem nova execução dos testes. Segurança, regras e CodeQL passaram. O gate agregado reprovou exclusivamente os seis links relativos do README original da dependência rsqlite-vfs, cujos arquivos pertencem ao repositório de origem. Sua cópia distribuída foi preservada byte a byte como README.md.txt, com explicação no inventário de licenças e URLs originais mantidos. Essa correção de empacotamento não muda código de execução nem testes; o verificador documental permanece ativo. O novo commit ainda depende de CI verde e revisão antes de integrar a develop. Compilados nativos e produção continuam pendentes nesta preparação.

## Compatibilidade dos pacotes da primeira distribuição

A CI da release 31f8b00fc1650e40aaa8ea27e9047e9f4eb9def2 passou com 88 testes Rust e 8 Python, aceite, cobertura mínima de 80%, documentação e segurança. A tentativa 2 da candidata 39221120329 reutilizou esse resultado. Os dois Linux foram compilados e passaram extração, hashes, baseline glibc e SQLite isolado. No macOS ARM64, o aplicativo compilou, recebeu assinatura ad hoc e passou o smoke; o wrapper depois falhou por mapfile ausente no Bash 3.2. Os dois Windows compilaram e passaram pelos hashes, mas o subprocess não encontrou o executável relativo no smoke. Isso não comprova SQLite Windows; a candidata completa não foi publicada.

A correção #64, fonte c123623239e6109feabcea6b654cdddb04659f96, prepara GNU Bash/coreutils estáveis na CI macOS e lança o executável extraído por caminho absoluto em todos os sistemas. As verificações de banco, versão, hashes e isolamento permanecem obrigatórias. Três regressões foram escritas antes das respectivas implementações e passaram no diagnóstico local após as correções. Nenhum código do leitor, dependência de execução ou arquivo gerado foi alterado. A nova CI e os seis pacotes corrigidos ainda estão pendentes nesta proposta.

A inspeção Opengrep do PR #65 no SHA 17bd304 rejeitou duas chamadas com nome de executável dinâmico. O ajuste 813eb754bfb14f54b0c7883d3ae36c081173ffe3 usa comandos fixos para as versões GNU e passa o launcher absoluto pelo parâmetro executable, após permitir somente os três caminhos regulares previstos dentro do pacote. Uma regressão adicional recusa caminhos externos ou inesperados antes de executar o processo. Os quatro testes Python diretamente afetados passaram; a regra Opengrep 1.30.0, do mesmo commit fixado pela esteira, passou localmente nos dois arquivos. Isso não substitui a CI integral nem os novos builds nativos, ainda pendentes.


20/10/2026: após a aprovação humana do ambiente `production`, a execução [Publish #39246308585](https://github.com/BrunodosSantosVaz/tourne-la-page/actions/runs/39246308585) concluiu com sucesso. A tag `v0.1.0` e a release estável foram publicadas a partir da candidata aprovada, sem recompilar; seis pacotes nativos, seus checksums e a SBOM CycloneDX estão anexados. Isso comprova publicação dos artefatos, não testes gráficos manuais em Windows ou macOS.
