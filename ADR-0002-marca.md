# ADR-0002 — Tourne la page

Decisão do dono em 19/10/2026: “mude o nome do sistema para Tourne la page em tudo que é visivel para o cliente, nome de repositorio e pasta local tambem(e tambem identidade visual)”.

A marca pública passa a **Tourne la page**. O slug é `tourne-la-page`; o repositório é `BrunodosSantosVaz/tourne-la-page`. As pastas do projeto usam `Tourne-la-page`, com sufixos `-local` e `-f0` nas worktrees. A identidade mantém a página dobrada, Literata, Inter e as paletas existentes; o HTML fornecido originalmente fica arquivado sem alteração.

A janela e a integração desktop usam o identificador `io.github.BrunodosSantosVaz.TourneLaPage`, com assets SVG/PNG/ICO/ICNS. Versão do modal vem do Cargo, sem declarar release ou homologação. Nenhuma dependência de execução foi adicionada.

Os identificadores internos de preferências, variáveis locais e diretório `.local/tournepage` são preservados para manter a biblioteca e as marcações existentes. A renomeação das pastas move esses dados junto com a worktree. O leitor mantém seus controles, layout e interação aprovados; as mudanças visuais são da biblioteca e da identidade global da janela.
