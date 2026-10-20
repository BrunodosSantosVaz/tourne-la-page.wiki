# 📥 Instalação e execução

<div align="center">

**Baixe · extraia · abra**<br>
Sem conta, sem instalação administrativa e sem alterar seus arquivos EPUB.

[⬇️ Baixar a versão estável](https://github.com/BrunodosSantosVaz/tourne-la-page/releases/latest) · [🏠 Voltar ao início](Home) · [✨ Conhecer os recursos](Funcionalidades)

</div>

---

## 1. Escolha seu pacote

Na página de [Releases](https://github.com/BrunodosSantosVaz/tourne-la-page/releases), baixe o arquivo que corresponde ao seu sistema e processador. A versão estável atual é **v0.1.0**. Confira o arquivo SHA-256 que acompanha o pacote se quiser validar o download.

| Sistema | Arquitetura | Arquivo da versão 0.1.0 | Requisito conhecido |
|---|---|---|---|
| 🐧 Linux | x64 ou ARM64 | `tourne-la-page-v0.1.0-linux-<arch>.tar.gz` | glibc 2.35 ou mais recente; servidor gráfico Wayland ou X11 |
| 🪟 Windows | x64 ou ARM64 | `tourne-la-page-v0.1.0-windows-<arch>.zip` | Extraia o arquivo antes de abrir o executável |
| 🍎 macOS | x64 (Intel) ou ARM64 (Apple Silicon) | `tourne-la-page-v0.1.0-macos-<arch>.zip` | macOS 12 ou mais recente |

O pacote é portátil. Ele não instala serviços ou atualizações automáticas. Os seis pacotes, checksums e SBOM estão na [release v0.1.0](https://github.com/BrunodosSantosVaz/tourne-la-page/releases/tag/v0.1.0).

## 2. Abra o aplicativo

<table>
<tr>
<td width="33%" valign="top">

### 🐧 Linux

1. Extraia o `.tar.gz`.
2. Abra a pasta `Tourne-la-page`.
3. Execute `./AppRun`.

Opcional: `python3 install.py` registra um atalho no menu do usuário. A instalação não move a pasta nem os dados.

</td>
<td width="33%" valign="top">

### 🪟 Windows

1. Extraia o `.zip` completamente.
2. Abra a pasta extraída.
3. Execute `tourne-la-page.exe`.

Não execute o aplicativo dentro da visualização compactada do ZIP.

</td>
<td width="33%" valign="top">

### 🍎 macOS

1. Extraia o `.zip`.
2. Mova `Tourne la page.app` para **Aplicativos**.
3. Abra o aplicativo.

O bundle tem assinatura ad hoc; não possui notarização comercial.

</td>
</tr>
</table>

> [!IMPORTANT]
> Os pacotes ainda não usam certificado comercial. O Windows ou macOS pode exibir um aviso na primeira abertura. Confira se o arquivo veio da release oficial e valide o SHA-256 antes de autorizar.

## 3. Adicione seus livros

Na biblioteca, use o botão de pasta para adicionar uma pasta com EPUBs ou o botão de arquivo para abrir um EPUB. Os livros aparecem com capa, título e autor quando esses dados existem no próprio arquivo. Você pode buscar, favoritar, avaliar e acompanhar o progresso pela biblioteca.

No leitor, use o índice para navegar pelo sumário e a barra de ferramentas para escolher fonte, tema, tamanho, alinhamento, largura, entrelinha, imagens e rolagem automática. Selecione um trecho com o mouse para criar uma marcação; o comentário é opcional e fica associado ao destaque.

Veja o catálogo completo em [[Funcionalidades]] e os temas e fontes em [[Design]].

## Onde ficam seus dados

O aplicativo mantém banco, preferências, progresso e anotações no diretório de dados do usuário. O ambiente de produção é isolado do teste local e da homologação. Desinstalar ou remover a pasta portátil não exclui esses dados.

Para localizar diretórios, definir as variáveis opcionais ou fazer cópias de segurança, consulte [[Operacao]]. Os EPUBs originais são abertos para leitura e não são modificados.

## Desenvolvimento e teste local

Para compilar a partir do código-fonte, instale [Rust via rustup](https://rustup.rs/) e Python 3, clone o repositório e execute:

```bash
git clone https://github.com/BrunodosSantosVaz/tourne-la-page.git
cd tourne-la-page
python3 local.py run
```

O launcher usa o perfil incremental e dados isolados em `.local/tournepage`. O desenvolvimento local não exige gerar release, assinar pacotes ou compilar para outras plataformas.

| Comando | Uso |
|---|---|
| `python3 local.py run` | Compila e abre o aplicativo local |
| `python3 local.py build` | Compila no perfil rápido de desenvolvimento |
| `python3 local.py check` | Verifica o workspace Cargo |
| `python3 local.py test [pacote]` | Executa os testes do workspace ou de um pacote |
| `python3 local.py clean` | Limpa o cache de compilação do Cargo |

Dependências nativas Linux, ambientes e validações estão em [[Teste-local]] e [[Validacao-local-Linux]].
