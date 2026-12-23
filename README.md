# macOS Setup

Script interativo para configurar um Mac do zero: aplicativos, ferramentas de
linha de comando, runtimes e extensões de editor, instalados via [Homebrew](https://brew.sh).

## Por que

A maioria dos scripts de setup de Mac instala tudo de uma vez, sem chance de
revisão. Este script usa uma interface interativa (via [gum](https://github.com/charmbracelet/gum))
que permite selecionar exatamente o que instalar em cada categoria, e termina
com um resumo claro do que foi instalado, do que foi pulado e do que precisa de
ação manual.

## Pré-requisitos

- macOS (testado no Sequoia com Apple Silicon)
- Conexão com a internet
- Acesso de administrador

O script instala automaticamente o [Homebrew](https://brew.sh) e o
[`gum`](https://github.com/charmbracelet/gum) (interface interativa) caso
ainda não estejam presentes, pedindo confirmação antes de cada um.

## Uso

```bash
git clone https://github.com/robertosousa1/dotfiles.git
cd dotfiles
chmod +x setup.sh
./setup.sh
```

O script abre um menu com categorias. Em cada uma, você seleciona os itens que
quer instalar (espaço para marcar, enter para confirmar).

Antes de instalar, o script avisa o que exige atenção: downloads grandes,
pré-requisitos que faltam (como Java para o Maestro) e instaladores que pedem a
senha do Mac. Instaladores administrativos executam em primeiro plano, com
saída visível e solicitação de senha nativa quando necessário. Os demais itens
mostram um indicador animado, o tempo decorrido e a última linha de saída do
instalador (por exemplo, o percentual do download). Ambos registram a saída
no log de instalação.

Ao final, exibe um resumo:

- ✅ itens instalados com sucesso
- ⏭️ itens pulados
- ❌ itens que falharam
- 📋 itens que exigem instalação manual

## O que é instalado

| Categoria | Exemplos |
|---|---|
| Navegadores | Chrome, Brave |
| Comunicação | WhatsApp, Slack, Discord, Zoom, Teams |
| Produtividade | Word, Excel, PowerPoint, Outlook, OneDrive, Notion, Obsidian |
| Mídia e entretenimento | Spotify, PS Remote Play |
| IA / Assistentes | Claude, ChatGPT, Gemini, Grok Bot |
| Editores / IDEs | VS Code, Android Studio, DataGrip |
| Ferramentas de dev | Docker, Chainguard CLI, Postman, Insomnia, MongoDB Compass, DevToys |
| CLIs de cloud/infra | AWS CLI, Azure CLI, Terraform, Doppler, Helm, kubectl, Argo CD, Railway |
| Linguagens / runtimes | nvm, yarn, pnpm, OpenJDK, CocoaPods |
| Testes mobile | Maestro (E2E para iOS/Android) |
| Terminal | Git, GitHub CLI, Oh My Zsh + Spaceship |
| VS Code | ESLint, Prettier, GitLens, Dracula, Snyk, etc. |

A lista completa está no próprio script, organizada em seções comentadas.

### Cloudflare (Workers e R2)

Selecione **Cloudflare CLI (cf)** em **Global NPM Packages** para instalar a CLI
globalmente via `npm install -g cf`. É necessário ter Node.js/npm disponível no terminal; o setup oferece
nvm e Node.js LTS em **Node.js Ecosystem**.

Após instalar, autentique sua conta e consulte recursos de diferentes projetos
sem adicionar dependências aos repositórios:

```bash
cf auth login
cf r2 buckets list
cf r2 buckets get NOME_DO_BUCKET
cf workers deployments list --worker NOME_DO_WORKER
```

Com nvm, os pacotes globais ficam associados à versão ativa do Node; ao trocar
de versão, pode ser necessário instalar o `cf` novamente.

O `cf` exige autenticação própria, mesmo se você já fez login no Wrangler.
Se não precisar mais da instalação global do Wrangler, remova-a com
`npm uninstall -g wrangler` na versão do Node em que ela foi instalada.

Referências: [instalação e autenticação](https://developers.cloudflare.com/cf/get-started/),
[comandos R2](https://developers.cloudflare.com/r2/reference/cli-commands/) e
[deployments de Workers](https://developers.cloudflare.com/api/workers/deployments/methods/list/).

### Chainguard

Selecione **Chainguard CLI** na categoria **Applications**, junto do Docker no bloco **Dev Tools**, para instalar
a CLI pelo cask oficial `chainguard-dev/tap/chainctl` do Homebrew.
Após instalar, autentique sua conta:

```bash
chainctl auth login
```

Referências: [primeiros passos com chainctl](https://www.chainguard.dev/docs/get-started/getting-started-with-chainctl)
e [changelog oficial](https://www.chainguard.dev/docs/chainguard/changelog).

## O que exige ação manual

Alguns itens não podem ser automatizados e aparecem no resumo final como
pendências:

- **Xcode** — App Store (10 GB+), melhor baixar direto no Mac novo
- **Microsoft To Do** — exclusivo da App Store
- **TestFlight / Transporter** — exclusivos da App Store
- **Waterllama / Friendly Streaming Browser** — App Store ou sem cask
- **Perplexity** — sem cask disponível; baixar em [perplexity.ai](https://perplexity.ai)
- **DevDocs** — cask desativado no Homebrew (falha no Gatekeeper); usar
  [devdocs.io](https://devdocs.io) ou baixar em
  [dteoh/devdocs-macos](https://github.com/dteoh/devdocs-macos/releases)
- **GitHub Copilot** — built-in no VS Code 1.99+; basta fazer login com sua
  conta GitHub pelo menu de contas (canto inferior esquerdo do VS Code)
- **Zinit e plugins zsh** — instalação manual conforme preferência

## Dotfiles

O repositório também inclui arquivos de configuração de referência:

| Arquivo | O que é |
|---|---|
| `vscode.settings.json` | Configurações do VS Code (copiar para `~/Library/Application Support/Code/User/settings.json`) |
| `.gitconfig` | Aliases e configurações do Git (copiar para `~/.gitconfig`) |
| `.zshrc` | Configuração do shell zsh (copiar para `~/.zshrc`) |

> Esses arquivos são referências — não são aplicados automaticamente pelo
> script. Revise e adapte antes de usar.

## Personalizando

Para adaptar o script ao seu ambiente, edite os arrays dentro de `setup.sh`.
Os itens seguem o formato `"Nome Exibido|tipo|nome-do-pacote"`:

```bash
"Git|brew|git"                        # instala via: brew install git
"Google Chrome|cask|google-chrome"    # instala via: brew install --cask google-chrome
"Slack|cask|slack"                    # instala via: brew install --cask slack
```

O "Nome Exibido" é o que aparece no menu interativo. O "tipo" é `brew` para
ferramentas de linha de comando ou `cask` para aplicativos com interface gráfica.
O "nome-do-pacote" é o identificador do Homebrew — para encontrar o nome correto,
use `brew search <nome>` ou consulte [formulae.brew.sh](https://formulae.brew.sh).

Adicionar, remover ou comentar linhas é o suficiente para personalizar a lista.

## Observações técnicas

**Terraform** é instalado pelo tap oficial `hashicorp/tap/terraform`, conforme a
[documentação da HashiCorp](https://developer.hashicorp.com/terraform/install).
A fórmula simples `terraform` não está disponível no Homebrew.

**Doppler CLI** é instalado pelo tap oficial `dopplerhq/cli/doppler`, com
`gnupg` para verificação de assinaturas, conforme a
[documentação oficial](https://docs.doppler.com/docs/install-cli).

**CocoaPods** é instalado via `brew install cocoapods` em vez do método oficial
(`gem install cocoapods`). O Ruby incluído no macOS Sequoia (2.6) é antigo
demais para as dependências atuais do CocoaPods, que exigem Ruby >= 3.0.
O Homebrew usa seu próprio Ruby internamente, contornando o problema sem
interferir no Ruby do sistema. Ver detalhes em [CONTEXT.md](CONTEXT.md).

**GitHub Copilot** não pode ser instalado via `code --install-extension` porque
a extensão `github.copilot` foi depreciada e a `github.copilot-chat` (atual)
já vem built-in no VS Code 1.99+. Qualquer tentativa de instalação via CLI
resulta em erro de conflito de versão. A solução é fazer login pelo próprio
VS Code.

## Licença

MIT
