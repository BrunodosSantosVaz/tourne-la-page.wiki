# Checklist de produção

O contrato executável revisado fica em `.bigbang-producao.json`; a Wiki explica a verificação, sem fornecer comandos dinâmicos à publicação. O checklist é uma declaração dos portões exigidos, não um recibo de que já passaram. Publicação aguarda CI/candidata válidas e nenhuma issue blocks-production aberta.

A primeira versão usa schema SQLite 1. A suíte verifica criação de banco vazio e reabertura de um banco schema 1 preservando pastas e preferências. Não há versão publicada anterior com outro schema; não se declara uma migração destrutiva testada. Futuras mudanças exigem expandir os cenários.

- O backend sobe sem erro — verificação: `nao-se-aplica: Aplicativo desktop local sem servidor/backend remoto; inicialização nativa e SQLite verificadas na candidata.`
- O front compila — verificação: `portao: ci`
- As migrações rodam do zero e a partir da versão anterior — verificação: `portao: testes`
- O ambiente sobe pelo método de deploy do alvo — verificação: `portao: candidata`
- Nenhum segredo no pacote do front — verificação: `portao: seguranca`
- Rotas privadas exigem autenticação — verificação: `nao-se-aplica: Não há rotas HTTP, conta ou serviço multiusuário; os dados pertencem ao usuário do sistema operacional.`
- CORS de produção configurado por ambiente — verificação: `nao-se-aplica: Interface nativa sem webview ou servidor HTTP; não há requisições browser/API.`
- Testes de limite de requisições presentes e passando — verificação: `nao-se-aplica: Não existem endpoints de autenticação ou API. Os limites de ZIP/spine/leitura são testados no parser.`
- /api/health responde sem autenticação — verificação: `nao-se-aplica: Desktop sem servidor HTTP; a candidata executa --verify-install com banco temporário fora do checkout.`
- O README documenta as variáveis de ambiente sem valores — verificação: `portao: builtin`
- A auditoria de segurança não tem achado crítico ou alto aberto — verificação: `portao: builtin`
