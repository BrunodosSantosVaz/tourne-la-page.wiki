# Fundação e esteira compilada

## Finalidade

TL-F01 liga o repositório público aos controles de revisão e à futura distribuição compilada do leitor.

## Atores

O dono autoriza decisões e produção; a IA prepara alterações; um revisor independente confere evidências do SHA.

## Pré-condições

Wiki inicializada, acesso ao repositório, stack já escolhida e autorização de distribuição registrada na tarefa de entrega.

## Fluxo principal

Gerar a esteira pelo Big Bang, verificar integridade, publicar documentação canônica, integrar infraestrutura por PR e só então introduzir o artefato do aplicativo.

## Validações

bb verify confere arquivos gerados e framework; scanner executa sem token no código da branch; regras de proteção exigem gate e PR.

## Alternativas e erros

Sem credencial adequada, preservar propostas e corrigir o acesso sem revelar tokens ou enfraquecer checks. Workflow falho permanece visível no histórico.

## Permissões

O quadro é público somente para leitura; colaboradores conservam permissões de edição existentes. Production exige aprovação humana, sem bypass administrativo.

## Resultados

Configuração versionada e documentação rastreável constituem a Fundação; não constituem release do aplicativo nem comprovam builds multiplataforma.
