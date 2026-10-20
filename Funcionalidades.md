# ✨ Funcionalidades

O catálogo abaixo descreve o que está disponível na versão estável **v0.1.0**. Os limites conhecidos estão separados para que uma opção planejada não pareça já entregue.

| 📚 Biblioteca | 📖 Leitura |
|---|---|
| Capas e informações básicas do EPUB | Fluxo contínuo em uma única rolagem |
| Pastas, busca e filtros da biblioteca | Índice com títulos de capítulos |
| Favoritos, avaliação de uma a cinco estrelas e comentário por livro | Fontes instaladas no computador e quatro fontes sugeridas |
| Progresso percentual e seção **Lendo** com todos os livros em andamento | Temas integrados, editáveis e importáveis/exportáveis em JSON |
| Detalhes do livro em uma janela própria | Seleção de texto com marcação de cor e comentário opcional |
| Dados locais sem conta | Controles responsivos, largura, entrelinha, alinhamento e rolagem automática |

## 📚 Biblioteca

- **Organização:** livros adicionados por pasta, capas reais ou substitutas, busca e categorias disponíveis na biblioteca.
- **Acompanhamento:** favoritos, nota de uma a cinco estrelas e comentário pessoal por livro.
- **Progresso:** cada livro mostra a maior porcentagem alcançada; a seção **Lendo** reúne todos os livros iniciados que ainda não chegaram a 100%, do mais recente para o mais antigo.
- **Detalhes:** a janela do livro exibe a capa e os metadados disponíveis no EPUB, além da nota e do comentário pessoal.

## 📖 Leitor

- **Leitura contínua:** o conteúdo é apresentado em uma superfície vertical única; a navegação não exige avançar página por página.
- **Índice:** os títulos do sumário do EPUB aparecem como nomes de capítulo, quando fornecidos pelo livro.
- **Aparência:** escolha uma das fontes sugeridas ou outra instalada no computador; ajuste o tamanho relativo do texto, alinhamento, largura, entrelinha e exibição de imagens.
- **Rolagem automática:** o botão Play inicia e pausa a rolagem; a velocidade pode ser ajustada em porcentagem.
- **Barra adaptável:** controles mantêm uma linha quando há espaço, compactam-se gradualmente e podem ser expandidos em telas menores.

## 🖍️ Marcações e comentários

Selecione um trecho do texto com o mouse para criar uma marcação. O destaque é salvo automaticamente; o campo de comentário recebe foco logo após a seleção, mas pode ficar vazio. Pressionar Enter salva; Shift+Enter insere uma nova linha.

O painel lateral mostra o trecho, o comentário e a cor. É possível trocar a cor ou editar/excluir a anotação ali. As cores são definidas pelo tema ativo, que pode oferecer várias opções de destaque.

## 🎨 Temas

Os temas integrados são **Automático**, Claro, Papel, Sépia, Escuro, Grafite, Noite, Dracula, Catppuccin Latte, Catppuccin Frappé, Catppuccin Macchiato e Catppuccin Mocha. Automático acompanha o modo claro/escuro do sistema.

No modal de configurações, temas podem ser criados, editados, excluídos, exportados e importados por JSON. Os temas padrões também podem ser editados ou removidos. Cada tema define sua paleta de marcação.

## 🔒 Dados e privacidade

O aplicativo não exige conta ou serviço remoto para ler. Biblioteca, preferências, avaliações, comentários e progresso ficam em um banco SQLite local. Os EPUBs são abertos para leitura e não são alterados; remover o aplicativo não apaga os dados pessoais.

Veja os diretórios e instruções de backup em [[Operacao]] e a descrição dos ambientes em [[Teste-local]].

## 🧭 O que ainda não está incluído

O escopo atual não oferece posição textual exata com EPUB CFI, busca integral dentro do texto, coleções personalizadas, exportação de marcações, sincronização, atualizações automáticas ou instaladores assinados. A renderização também não cobre integralmente todo HTML/CSS de EPUB.

Consulte [[Limites-e-backlog]] para a relação completa de limitações e próximos passos. Colunas e impressão foram retiradas do escopo pelo dono.

---

[⬅️ Instalação e execução](Uso) · [🧱 Arquitetura](Arquitetura) · [🏠 Início](Home)
