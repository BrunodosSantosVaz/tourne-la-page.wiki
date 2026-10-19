# Teste local do Tourne la page

Este checkout executa a camada **local**: compilação incremental para sua máquina e dados isolados em `.local/tournepage/`. Não precisa de Docker, assinatura, instalador ou configuração de homologação/produção. O `.gitignore` exclui compilação e dados locais.

## Requisitos

- Linux, macOS ou Windows com suporte gráfico de desktop.
- Git, conexão com a internet na primeira compilação e Rust estável **1.99.1**, fixado em `rust-toolchain.toml` (rustfmt e clippy são instalados pelo rustup junto do toolchain).
- Bibliotecas nativas do Iced/WGPU e do seletor de arquivos. No Linux, instale as dependências de desenvolvimento GTK/Wayland/X11 da distribuição se a compilação pedir.

Instale o Rust pelo [rustup](https://rustup.rs/). Entre no diretório do projeto. O arquivo `rust-toolchain.toml` seleciona a versão necessária automaticamente.

## Comandos

Nesta máquina, o checkout de teste foi renomeado para `/home/brunovaz/Projetos/Tourne-la-page-local`. O atalho **Tourne la page** também está no menu de aplicativos do Linux.

```sh
python3 local.py check
python3 local.py test
python3 local.py build
python3 local.py run
```

No Windows, use `py local.py ...` no PowerShell. Para testar apenas uma crate, por exemplo `python3 local.py test epub-core`. `python3 local.py clean` remove somente o cache do Cargo (`target/`); livros e preferências em `.local/` são preservados.

As dependências gráficas usam otimização também no ambiente local. A primeira compilação demora mais; as seguintes reutilizam esse trabalho e compilam o aplicativo de forma incremental. Em uma sessão Wayland, o launcher preserva `WAYLAND_DISPLAY`: não precisa forçar X11.

## O que testar

1. Rode `python3 local.py run`. Em **Adicionar pasta**, escolha uma pasta de teste que contenha EPUBs (inclusive em subpastas). A lista guarda capas, título e autor; livros sem capa recebem uma capa tipográfica substituta.
2. Use o menu lateral para agrupar por autor, série, gênero, idioma ou editora. A busca procura título, autor, série, editora, sinopse, gênero e idioma. Alterne entre **Capas** e **Lista**, troque a ordenação e atualize a biblioteca. Sob o autor, as cinco estrelas à esquerda definem a nota; clicar novamente na nota atual limpa a avaliação. À direita, o coração favorita o livro e o lápis abre seus detalhes. **Nota** agrupa de cinco a uma estrela, com os livros sem nota ao final; **Favoritos** mostra só os corações selecionados. A seção **Marcações** foi retirada do menu da biblioteca por pedido do dono; os destaques e comentários do leitor continuam disponíveis.
3. Abra um livro. À esquerda ficam **Índice → Início**. O grupo **Play → Velocidade → controles de leitura → Tema → Configurações → Comentários → Bandeja** fica alinhado à direita. Os percentuais de velocidade e fonte ficam centralizados entre − e +; tamanho de fonte não tem label. Tema fica sempre como ícone, fixo antes da engrenagem. Fonte, alinhamento, largura, entrelinha e marca-texto ficam como ícones; imagem é um botão selecionável, com dica “Exibir imagem”, ícone riscado quando desligada e realce quando ligada. Largura e entrelinha abrem sliders verticais com o valor abaixo; alinhamento abre uma lista vertical. Tamanho ainda pode recolher para ícone. Ao faltar espaço, velocidade vai primeiro para a bandeja; depois os outros controles recolhem da direita para a esquerda. A bandeja só aparece quando tem conteúdo e expande a própria barra em mais linhas. Índice, play, tema, configurações, comentários, bandeja e início cabem na largura mínima de 284 unidades lógicas, com as margens. Impressão foi retirada desta versão por pedido do dono.
4. A engrenagem abre um modal de gerenciamento de temas. Os temas padrão, incluindo Dracula e as quatro versões Catppuccin, podem ser aplicados, editados e excluídos; também é possível criar temas, importar e exportar JSON. O formato aceito é uma lista com `id`, `name`, `background`, `foreground`, `muted`, `accent` e `marker_colors` (lista de cores), usando cores `#RRGGBB`. As listas de tema, fonte e marca-texto abrem junto ao campo e ficam limitadas ao espaço da janela; a lista de cores mostra somente quadradinhos.
5. Na tela inicial, a paleta abre a lista de temas; a engrenagem abre suas configurações; **Saiba mais** mostra versão, desenvolvedor e links do GitHub em um modal compacto, com X fixo no canto. Em uma janela de altura normal, as informações cabem sem rolagem; em janelas pequenas, apenas o conteúdo rola. Pasta e Abrir EPUB são ícones com dicas ao passar o mouse. O menu lateral começa abaixo do cabeçalho, que mantém sua largura; em janelas menores, a busca vai à segunda linha e o título é ocultado. A biblioteca usa uma grade fluida, sem limite de cinco colunas, com a rolagem na borda direita. As opções de fonte, tamanho, largura e demais controles permanecem na barra do livro aberto.
6. Ao abrir um EPUB, os metadados e o primeiro capítulo aparecem enquanto o restante é analisado em segundo plano. O livro mantém um fluxo vertical contínuo, sem paginação nem navegação obrigatória por capítulo; se você alcançar o fim do conteúdo já carregado, aparece um indicador de carregamento.
7. Arraste o mouse por uma frase ou vários parágrafos. Enquanto arrasta, há apenas uma seleção visual; ao soltar, ela vira marcação e o foco vai ao comentário na lateral. Digite e pressione Enter, ou deixe sem comentário: a marcação já é salva automaticamente. Selecionar outro trecho mantém a anterior. Na lateral, cada marcação aparece como um post-it na cor escolhida, com X no canto para excluir. Clique no cartão para mostrar trecho, comentário e seletor de cor no editor acima. O comentário inteiro quebra linhas dentro do post-it, incluindo links e palavras sem espaços. O editor é multilinha e cresce conforme o conteúdo; Enter salva e Shift+Enter insere uma quebra de linha. A lista reserva espaço para a rolagem, sem cobrir os cartões. Feche a lateral pelo X do painel ou pelo botão de comentários. Não existe botão separado para marcar.
8. Role usando mouse, barra vertical e play. O texto é medido e desenhado apenas perto da região visível; o tamanho do livro não multiplica o trabalho de cada rolagem. A alça vertical começa maior e diminui com o progresso. Velocidade usa −/+ em passos de 10% abaixo de 100% e de 100% acima: 80% ↔ 90% ↔ 100% ↔ 200% ↔ 300%. O tamanho da fonte continua em passos de 10%, incluindo os títulos.
Todas as áreas roláveis do aplicativo — biblioteca, temas, fontes, comentários, índice e modais — usam a mesma alça adaptativa do EPUB: maior no início e menor conforme o avanço. Clique na trilha e arraste para verificar a correspondência com o conteúdo. Não aparece barra quando o conteúdo cabe.

9. Use Tab/Shift+Tab para percorrer os controles, Enter/Espaço para ativar e as setas para percorrer opções das listas ou ajustar largura/entrelinha. Escape e clique fora fecham as listas. Reduza e amplie a janela verificando que os botões fixos permanecem acessíveis.
10. Feche e abra de novo para conferir que as pastas, temas, preferências, marcações e posição do capítulo foram salvos em `.local/tournepage/`. Abra `examples/amostra-tournepage.epub` pelo botão **Abrir EPUB** para testar a abertura direta.

O modal do lápis mostra capa, título, autor, idioma, editora, publicação, série, capítulos, gêneros, sinopse e caminho do arquivo, conforme os metadados disponíveis. Nele você pode alterar a nota e escrever/editar um comentário geral sobre o livro; o salvamento é automático. **Excluir comentário** limpa apenas o comentário. Feche e abra novamente para verificar a persistência. Estrelas, coração e lápis têm ações próprias e não abrem o EPUB.

Acima das estrelas, cada livro mostra uma barra e o percentual de leitura, tanto em **Capas** quanto em **Lista**. Livros ainda não abertos mostram 0%. **Lendo** reúne todos os livros abertos que ainda não chegaram a 100%, com os acessados mais recentemente primeiro; a busca também funciona nessa seção. Chegar ao final retira o livro de **Lendo**, mantendo-o na biblioteca com 100%. Voltar a um trecho anterior não apaga o avanço já alcançado. O destaque **Continuar lendo** da página Início continua apontando para o último livro aberto.

O histórico é gravado em segundo plano em intervalos de aproximadamente um segundo quando há mudanças, ao voltar para a biblioteca, ao trocar de livro e antes de fechar a janela. Se a gravação final falhar, o aplicativo permanece aberto e mostra o erro para permitir uma nova tentativa. O carregamento parcial de capítulos não registra conclusão prematura. Para leituras anteriores a esta atualização, recuperam-se os registros existentes por capítulo; o percentual antigo é aproximado pelo início do capítulo salvo, pois a versão anterior não guardava a porcentagem nem a data de acesso por livro.

Arquivos EPUB são lidos sem alteração. O leitor recusa DRM e caminhos inseguros no arquivo e ignora conteúdo executável/embutido. Esta ainda é uma versão local de prova: correção de metadados do arquivo, coleções, monitoramento automático e instaladores seguem pendentes. O modo de leitura é contínuo, em uma coluna. Relate erros com seu sistema operacional e o comando que os produziu.

## Verificação de desempenho reproduzível

```sh
cargo test -p app --locked cpu_reader_review -- --ignored --nocapture
```

Esse teste manual cria dados temporários isolados, envia 720 eventos de rolagem a um documento sintético de 100 mil parágrafos e mede separadamente preparação do texto/comandos de desenho e rasterização por CPU com leitura dos pixels. Uma segunda medição inclui 180 eventos com reconstrução e layout da tela completa do leitor. Também grava capturas em `/tmp/tournepage-review-*.png`, entre 284 e 1920 pixels, incluindo popups clean. Ele não mede o FPS do compositor Wayland nem substitui o teste com seus EPUBs. A suíte normal cobre seleção por arraste, conservação do conteúdo selecionado após mudança de fonte/largura, comentários opcionais, geometria das listas, teclado, passos da velocidade, limite mínimo da janela e barra adaptativa.

## Identidade e atalho local

O launcher registra o aplicativo em `~/.local/share/applications/io.github.BrunodosSantosVaz.TourneLaPage.desktop` e instala os ícones em `~/.local/share/icons/hicolor/`. A janela usa esse mesmo identificador, inclusive no Wayland. Os dados continuam em `.local/tournepage/` para preservar biblioteca, temas e marcações; não é necessário importar os livros de novo. Os originais EPUB não são modificados.
