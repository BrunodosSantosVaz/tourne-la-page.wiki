# Rastreabilidade

O manifesto `.bigbang-docs.json` fixa commit da Wiki, commit do código, hashes das fontes e testes reais por funcionalidade. `bb docs validate --published --community` verifica cobertura documental, navegação e publicação.

Na Fundação, a matriz cobre apenas a configuração da esteira, sem inventário fictício do aplicativo. A integração do leitor amplia as fontes e cenários com suas funções de teste existentes e as regressões de distribuição. Um teste citado ainda não executado não é resultado aprovado; consultar a CI do SHA indicado no PR e na release.
