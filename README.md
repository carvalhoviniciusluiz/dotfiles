# dotfiles

Ambiente de desenvolvimento para trabalho com agentes de IA (Claude Code e Codex)
num Mac Apple Silicon (M1/M2…). Um `install.sh` recria tudo: ferramentas,
configurações, apps, fontes, terminal e integrações dos agentes.

## Instalar num Mac novo

```bash
xcode-select --install          # Command Line Tools (aceite a janela)
git clone https://github.com/carvalhoviniciusluiz/dotfiles.git ~/Development/dotfiles
cd ~/Development/dotfiles
./install.sh                    # pode rodar de novo quando quiser (idempotente)
```

O repositório é público: o `git clone` funciona sem login. O `install.sh` pede
o `gh auth login` no fim, para os agentes poderem usar o GitHub.

Opções:

| Opção            | O que faz                                                             |
| ---------------- | --------------------------------------------------------------------- |
| `--list`         | lista as etapas                                                       |
| `--only <etapa>` | roda uma etapa só (ex.: `--only links`)                               |
| `--with-bin`     | clona `carvalhoviniciusluiz/dotfiles-bin` em `~/bin`                  |
| `--macos-tweaks` | desliga no login: agente do Teams, Microsoft AutoUpdate, DockerHelper |

Arquivos que já existiam são movidos para `~/.dotfiles-backup/<data>/`.

## Depois do install.sh (manual)

1. **Terminal novo** (ou `exec zsh`).
2. **iTerm** → Ajustes → Perfis → selecione **Dotfiles** → _Outras ações… →
   Definir como padrão_ (o script faz isso sozinho se o iTerm estiver fechado).
3. **Codex**: abra, rode `/hooks` e escolha **Trust all** (hooks do ai-memory).
   Opcional: `codex mcp login context7`.
4. **Sublime Text**: abra uma vez; o Package Control instala os pacotes sozinho
   (Dracula, LSP, LSP-typescript, LSP-pyright, Terminus, A File Icon,
   SideBarEnhancements, EditorConfig, JsPrettier).
5. **Ajustes do Sistema**:
   - Privacidade e Segurança → **FileVault** (guarde a chave de recuperação)
   - Rede → **Firewall**
   - Siri e Spotlight → **Privacidade do Spotlight…** → `+` → ⌘⇧G →
     `~/.asdf` e `~/.local`
6. **Chrome** → Configurações → Desempenho → Economia de memória: **Máximo**.
7. Apps não instalados pelo script: **iTerm2**, **VS Code**, **Docker Desktop**
   (não deixar abrir no login), **Hopper** (opcional, para o REA). Depois de
   instalar o iTerm/VS Code: `./install.sh --only iterm` / `--only vscode`.
8. Apps de uso pessoal, instalados à mão pelo site ou pela loja oficial (o
   script não instala nem configura): **Google Chrome**, **ChatGPT** (traz o
   app do Codex), **Kap** (gravação de tela), **Postico 2** (PostgreSQL),
   **DevCleaner** (limpeza do Xcode), **Iriun Webcam**, **Microsoft Teams**.
   Depois do Mister Download Manager, adicione a extensão dele ao navegador:
   Chrome Web Store ou Safari → Ajustes → Extensões.

## O que é instalado

| Camada                                          | Itens                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Homebrew (mínimo)                               | `asdf`, `git`, `xz`, `zstd` — `Brewfile`                                                                                                                                                                                                                                                                                                                                                                          |
| asdf (`tool-versions`)                          | Node 26, Python 3.14, PHP 8.5 (binário estático) e 7.3 (compilado, `php/build-legacy.sh`), Java Temurin 21, Rust, Lua, gh, ripgrep, fd, jq, uv, direnv, lefthook, gitleaks, shellcheck, delta, lazygit, just, fzf, starship, eza, bat, xh, dust, bottom (btm)                                                                                                                                                     |
| npm global                                      | pnpm, prettier, Codex CLI, ast-grep, ccusage, agent-desktop, rea-agents                                                                                                                                                                                                                                                                                                                                           |
| uv tool                                         | Spec Kit (`specify`), cmake, Indra OCR (`indra-ocr`)                                                                                                                                                                                                                                                                                                                                                              |
| Binários oficiais (`~/.local/opt`, com SHA-256) | watchexec, zoxide, tldr (tlrc), atuin, ipsw, iSMC, macmon, Craft Anything, Ghidra 12.1.4 (+ natives mac_arm_64)                                                                                                                                                                                                                                                                                                   |
| Fontes                                          | Fira Code, FiraCode Nerd Font Mono                                                                                                                                                                                                                                                                                                                                                                                |
| Apps                                            | Sublime Text 4, Sublime Merge (assinatura verificada), Mister Download Manager (SHA-256 fixado; CLI `mdm`)                                                                                                                                                                                                                                                                                                        |
| Agentes                                         | Claude Code + Codex: skills /commit /pr /review-changes /agent-desktop /machine-installs /video-to-skill (`vts-extract` compilado do fonte no macOS 14), MCPs ai-memory, rea, playwright, context7, mister-download-manager, craft-anything (só Claude Code; alfa, em observação); plugin swift-lsp no Claude Code; notificações; `AGENTS.md` global enxuto; guias de ferramentas e inventário em `docs/agentes/` |
| zsh                                             | autosuggestions, syntax-highlighting, histórico 50k, fzf, zoxide, starship, aliases                                                                                                                                                                                                                                                                                                                               |
| Scripts (`~/.local/bin`)                        | `new-project`, `lefthook-init`, `agent-notify` + comandos para agentes: `ctx`, `check`, `bgrun`, `ports`, `dk`, `wt`, `ci-logs`, `sysload`, `agents-restore`, `updates-check`, `agent-usage`; travas (hooks): `agent-guard-kill`, `agent-guard-rm`                                                                                                                                                                |

Versões e checksums ficam em `versions.env`; atualize os dois juntos.

## Estrutura

```
home/            espelho de ~ (linkado: editar em ~ edita aqui)
skills/          /commit, /pr, /review-changes (linkados no Claude Code e no Codex)
docs/            ai-memory entre máquinas e protocolos (instalação, atualização, recuperação,
                 incidentes); docs/agentes/: guias de ferramentas e inventário
apps/            iTerm2 (perfil dinâmico + Dracula), VS Code, Sublime Text/Merge
claude/          patch de ~/.claude/settings.json (permissões e hooks)
codex/           ajuste de ~/.codex/config.toml (notificações)
macos/tweaks.sh  serviços desligados no login
Brewfile, tool-versions, asdf-plugins.txt, versions.env
install.sh
```

## Depois de um travamento

`agents-restore` lista as conversas do Claude Code e do Codex com atividade nas
últimas 6 horas (id, pasta, assunto) e reabre as escolhidas, cada uma numa aba do
iTerm já retomando a conversa. Sessões ainda abertas aparecem como `[rodando]`
e não são duplicadas.

## Manter atualizado

Os arquivos de `home/` são links: mudanças feitas em `~/.zshrc`,
`~/.config/starship.toml`, `~/.codex/AGENTS.md` etc. já aparecem no `git status`
deste repositório. Ao instalar algo novo, registre aqui (`tool-versions`,
`versions.env`, `install.sh`) e commite:

```bash
cd ~/Development/dotfiles && gitleaks git --staged && git commit -am "..." && git push
```

**Nunca** coloque aqui tokens, chaves ou `.env`: o lefthook roda o gitleaks a
cada commit.

### Codex e autenticação local do ai-memory

O lançador `~/.local/bin/codex` carrega o token existente de
`~/Library/Application Support/ai-memory/auth-tokens/default` somente no
processo filho do Codex e delega ao shim do asdf. Mantém a configuração HTTP
`bearer_token_env_var = "AI_MEMORY_AUTH_TOKEN"`; não desativa autenticação.
O segredo permanece fora dos dotfiles e não deve ser copiado para este repositório.
Uma variável já fornecida pelo operador tem prioridade. O passo `codex` do
`install.sh` instala o link; requer ai-memory configurado antes.
Após adicionar o lançador, use `rehash` no zsh se houver caminho antigo em cache
e reabra o Codex. Apps GUI que iniciem o executável diretamente pelo shim não
passam por este lançador.
