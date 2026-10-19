# Instalação e execução

Baixe o pacote correspondente ao sistema e à arquitetura em [Releases](https://github.com/BrunodosSantosVaz/tourne-la-page/releases). Verifique o SHA-256 publicado antes de extrair. Uma tag `-rc.N` indica homologação; a versão sem sufixo indica produção após promoção aprovada.

| Sistema | Execução |
|---|---|
| Linux x64/ARM64 | Extraia, entre em Tourne-la-page e execute `./AppRun`. Requer glibc 2.35+, bibliotecas gráficas Fontconfig/XKB/Wayland ou X11 e driver compatível. `python3 install.py` registra um atalho opcional sem copiar dados. |
| Windows x64/ARM64 | Extraia completamente o ZIP e abra `tourne-la-page.exe`. Não execute de dentro do ZIP. |
| macOS Intel/Apple Silicon | Extraia e mova `Tourne la page.app` para Aplicativos. Alvo mínimo macOS 12; o pacote tem assinatura ad hoc, sem notarização comercial. |

Windows e macOS podem solicitar autorização porque esta distribuição inicial não possui certificado comercial de assinatura/notarização. Consulte a procedência e hashes; não há atualização automática nem instalador administrativo.

Abra um EPUB pelo ícone de arquivo, ou adicione uma pasta pelo ícone de pasta. As preferências, favoritos, notas e progresso ficam no seu usuário. EPUBs não são alterados. Excluir a pasta do programa não apaga seus dados pessoais.

## Teste local do desenvolvedor

No checkout com Rust e dependências nativas: `python3 local.py run`. O launcher local isola dados em `.local/tournepage`; o binário instalado usa dados de produção por padrão. Veja [[Operacao]] para ambientes e backup. O modo headless `tourne-la-page --verify-install` verifica inicialização do banco sem abrir uma janela e não valida leitura gráfica.
