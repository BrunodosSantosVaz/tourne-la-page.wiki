# Verificação local Linux — preparação 0.1.0

Em 19/10/2026, o código 70a71d0389f805702c76ea70d607e4290df1bff6 foi compilado no perfil de desenvolvimento otimizado, sem executar novamente a suíte automatizada. O binário abriu fora do diretório do projeto, com ambiente homologacao e XDG_DATA_HOME temporário. O relatório `--verify-install` identificou versão 0.1.0 e banco SQLite disponível.

A interface abriu na sessão Wayland do computador do dono. Dez cópias temporárias dos livros públicos do inventário da tarefa #26 foram carregadas; capas, títulos e controles da biblioteca foram conferidos na janela. O fechamento pela decoração nativa encerrou o processo normalmente. Os EPUBs e os dados pessoais originais foram preservados.

![Biblioteca com dez EPUBs no teste local](images/validacao-local-linux-0.1.0.png)

Este registro comprova essa inicialização local. Não mede FPS, não atesta ausência universal de travamentos e não substitui os seis builds nativos, extração dos pacotes, verificação de hashes e smoke de instalação da candidata. Windows e macOS ainda aguardam seus runners; não foi realizada navegação gráfica nessas plataformas.

## Pacote nativo Linux x64 — SHA 31f8b00

Em 19/10/2026, foi baixado o artifact Linux x64 real da tentativa 2 da candidata 39221120329. O tar tem SHA256 4f3be6e1156589331c1a32c151ec2283f0008a880df6342f57cd89a4cedd493b. O checksum externo e todos os hashes internos foram conferidos antes de executar. O AppRun extraído inicializou a versão 0.1.0 e SQLite fora do checkout, em XDG_DATA_HOME temporário e ambiente homologacao.

Foram abertas cópias dos dez EPUBs do manifesto de testes na sessão Wayland do dono. A biblioteca exibiu capas e controles, respondeu à mudança de largura da janela e passou de cinco para seis colunas na dimensão maior. O fechamento nativo encerrou o processo; o log permaneceu sem erros. Nenhum EPUB ou banco pessoal foi alterado.

![Biblioteca do pacote Linux nativo em janela larga](images/pacote-linux-x64-31f8b00.png)

Essa observação não mede FPS ou fluidez de rolagem em todos os livros, não prova GUI em Windows/macOS e não aprova uma candidata completa. A distribuição conjunta permanece bloqueada pelos problemas dos wrappers Windows/macOS descritos no histórico, até os novos builds corrigidos.
