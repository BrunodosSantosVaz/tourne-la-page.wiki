# Operação e ambientes

Três ambientes usam o mesmo código: **local → homologação → produção**. O launcher local define `TOURNEPAGE_ENV=local` e usa o checkout. O binário distribuído usa `production` por padrão; para homologar a mesma candidata sem tocar na biblioteca de produção, defina **`TOURNEPAGE_ENV=homologacao`** antes de executar.

| Sistema | Diretório base dos dados instalados |
|---|---|
| Linux | `$XDG_DATA_HOME/tourne-la-page/<ambiente>` ou `~/.local/share/tourne-la-page/<ambiente>` |
| Windows | `%LOCALAPPDATA%/tourne-la-page/<ambiente>`, com APPDATA como alternativa |
| macOS | `~/Library/Application Support/tourne-la-page/<ambiente>` |

Não há cópia automática da biblioteca de desenvolvimento para produção. Para preservar sua biblioteca anterior, feche o aplicativo e faça backup da pasta de dados inteira antes de uma migração manual. Nunca copie apenas o banco de uma sessão aberta. A primeira versão usa schema SQLite 1; migrações futuras exigem teste com banco existente e backup/restauração antes de mudança destrutiva.

## Publicação

A Fundação configura o perfil compilado sem artefato. O código do leitor entra por tarefa/PR para develop. Cut release cria release/x.y.z; CI da candidata executa a suíte e a candidata reutiliza o resultado do mesmo SHA no Flash. Os seis builds são nativos, com smoke headless em diretório temporário fora do checkout. Linux compila em Ubuntu 22.04 pinado e verifica símbolos glibc; macOS define deployment target 12.

A candidata inclui arquivos, hashes, SBOM e procedência. Publish valida os portões, espera o dono aprovar o ambiente **production** na interface do GitHub e promove os mesmos bytes, sem recompilar. A sincronização de main para develop acontece pelo fluxo de PR. A autorização na conversa não é convertida em clique automático de ambiente.

## Recuperação

Em falha de escrita, preserve os arquivos e a janela de erro; não exclua o banco. Para voltar de versão, reinstale os bytes de uma release anterior e restaure um backup compatível dos dados se necessário. Não há downgrade automático de schema. Falta de assinatura comercial e testes gráficos nativos limitados devem aparecer nas notas da versão.

Variáveis opcionais: TOURNEPAGE_ENV escolhe local, homologacao ou production; TOURNEPAGE_DATA_DIR só é aceito no modo local e permanece confinado ao checkout. Não são segredos e não precisam de arquivo .env. A flag --verify-install aceita um caminho de relatório JSON opcional para o smoke nativo, sem abrir a interface.
