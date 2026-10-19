# Limites conhecidos e backlog

A primeira versão distribui a implementação local aprovada, sem afirmar cumprimento integral da especificação original. Os itens abaixo exigem entregas próprias com testes e aceite:

- Renderização semântica completa de imagens internas, links, notas de rodapé e estilos de EPUB. O conteúdo principal atual é convertido em texto; o botão de imagem não garante fidelidade a todo HTML do livro.
- Retomada exata por posição/EPUB CFI, reancoragem de marcações após mudanças no arquivo e identidade independente do caminho.
- Busca integral no texto do livro, coleções personalizadas e observação automática de pastas; deduplicação e edição completa de metadados.
- Seleção/acessibilidade completas por teclado e tecnologias assistivas em todos os sistemas.
- Exportação/importação W3C/Markdown de anotações, backup online e restauração guiados, evolução de schema e sincronização opcional.
- Instaladores MSI/DMG/DEB/RPM, certificados comerciais/notarização e atualizações automáticas.
- Matriz de desempenho com centenas de livros, EPUBs reais adversariais e fuzzing contínuo. Diagnósticos sintéticos locais não comprovam todas essas condições.

O dono retirou **colunas** e **impressão** do escopo atual; não são bugs de ausência. A antiga seção vazia Marcações da biblioteca também foi retirada, preservando destaques/comentários no leitor.

Há também débito de manutenção COD-09: o módulo principal do leitor e algumas funções excedem os limites de tamanho. A CI atual confere rustfmt/Clippy, sem declarar conformidade integral a esses limites. A separação por responsabilidade ficou registrada como tarefa própria para preservar os fluxos locais aprovados durante a distribuição.

A importação de temas ainda não limita o tamanho do arquivo JSON. A inicialização gráfica pode usar valores padrão em falhas de leitura do banco; o modo headless de verificação propaga erros de abertura. Ambas as melhorias foram registradas, sem alegação de que já estão implementadas.
