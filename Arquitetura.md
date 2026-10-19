# Arquitetura

O workspace contém quatro crates atuais. `epub-core` valida e interpreta o arquivo; `app-core` valida o caso de uso de abertura; temas e preferências de leitura ainda ficam em `app`; `storage` adapta SQLite; `app` compõe interface e adaptadores. A verificação de arquitetura impede dependências internas contrárias a esse grafo. As oito crates da especificação não foram criadas artificialmente.

A abertura progressiva entrega capítulos ao leitor em segundo plano. O viewport retido em `reader/surface` mede e desenha a região visível e sua margem de pré-carregamento; somas prefixadas localizam posições e o cache é limitado. A rolagem não grava SQLite nem reconstrói a aplicação a cada frame. Diagnósticos sintéticos não constituem uma promessa de FPS em qualquer computador.

Preferências e anotações passam por uma fila serializada por chave, com versões e snapshots retidos em memória. Trocar de livro preserva a versão mais recente; fechar aguarda o flush de todas as chaves. Erro no flush mantém a janela aberta para nova tentativa; desligamento abrupto continua sujeito ao intervalo de gravação e à durabilidade do sistema de arquivos.

O EPUB não executa scripts, não consulta a rede e não é regravado. Dados de usuário são externos ao diretório de instalação e separados por ambiente. A biblioteca identifica arquivos por caminho nesta versão; renomear ou mover um EPUB pode romper associações antigas.
