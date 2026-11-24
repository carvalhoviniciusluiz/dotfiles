<!-- Guia carregado sob demanda: a linha "Inventário" do AGENTS.md global aponta para cá. Conteúdo movido sem mudança em 2026-11-24. -->

# Inventário

Use esta seção para responder "o que temos para X?" sem vasculhar o sistema.

## Linguagens (asdf, `~/.tool-versions`)

| Linguagem | Versão          | Observação                                                                                                                                                                                                                                                                                                                               |
| --------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node.js   | 26.13.0         | globais npm: pnpm, prettier, rea-agents, @openai/codex, @ast-grep/cli, ccusage, agent-desktop; a 26.12.0 continua instalada, com os globais antigos                                                                                                                                                                                      |
| Python    | 3.14.10         | 3.14.8 continua instalado (os `uv tool` cmake e specify usam ele); compilado com xz/zstd do brew (`lzma`, `compression.zstd` ok; sem `tkinter`). Para reinstalar: `CPPFLAGS="-I/opt/homebrew/opt/xz/include -I/opt/homebrew/opt/zstd/include" LDFLAGS="-L/opt/homebrew/opt/xz/lib -L/opt/homebrew/opt/zstd/lib" asdf install python <v>` |
| Java      | Temurin 21.0.13 | `JAVA_HOME` no `~/.zshrc` e no `env` do MCP do REA; a 21.0.12 continua instalada                                                                                                                                                                                                                                                         |
| Rust      | 1.99.1          | sem rustup; alvos `aarch64-apple-darwin` e `x86_64-apple-darwin` (rust-std oficial, SHA-256 em `versions.env`, instalado no mesmo `rustlib` pelo `install.sh` do pacote, 147 MB), para compilar para Intel: `cargo build --target x86_64-apple-darwin`                                                                                   |
| Lua       | 5.5.1           |                                                                                                                                                                                                                                                                                                                                          |
| PHP       | 8.5.8           | binário estático do static-php-cli (extensões "common": pdo_sqlite/mysql/pgsql, mbstring, curl, openssl, gd, zip, redis, bcmath; **sem** intl, sodium, xdebug), colocado no asdf; o plugin compilaria com o brew. Sem Composer.                                                                                                          |
| PHP       | 7.3.33          | legado (sem correções de segurança desde 2021), só desenvolvimento local; compilado por `php/build-legacy.sh` do dotfiles com OpenSSL 1.1 estático e bibliotecas do SDK. Sem iconv, intl, gd, sodium. Em um projeto: `asdf set php 7.3.33` (grava `.tool-versions`). Padrão global: 8.5.8.                                               |

## Ferramentas de linha de comando

| Para quê                                       | Ferramenta                                                                                                                                                  | Origem                                                        |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Buscar texto em código                         | `rg` (ripgrep)                                                                                                                                              | asdf                                                          |
| Achar arquivos/pastas                          | `fd`                                                                                                                                                        | asdf                                                          |
| Ler/filtrar JSON                               | `jq`                                                                                                                                                        | asdf                                                          |
| Busca/refatoração estrutural (AST)             | `ast-grep` / `sg` — prefira a regex em mudanças em massa                                                                                                    | npm                                                           |
| Comandos padronizados do projeto               | `just` — se houver `justfile`, use `just <receita>`                                                                                                         | asdf                                                          |
| Rodar algo a cada mudança de arquivo           | `watchexec` (ex.: `watchexec -e ts -- pnpm test`)                                                                                                           | binário, `~/.local/opt`                                       |
| Spec → plano → tarefas                         | `specify` (GitHub Spec Kit)                                                                                                                                 | `uv tool`                                                     |
| GitHub (PRs, issues, CI)                       | `gh` (logado como `carvalhoviniciusluiz`, HTTPS)                                                                                                            | asdf                                                          |
| Python moderno                                 | `uv`                                                                                                                                                        | asdf                                                          |
| Variáveis por projeto                          | `direnv` (`.envrc`; nunca commitar segredos, use `.envrc.example`)                                                                                          | asdf                                                          |
| Hooks de commit                                | `lefthook` + `lefthook-init` (copia `~/.config/lefthook/lefthook.yml`: gitleaks, prettier, shellcheck)                                                      | asdf / `~/.local/bin`                                         |
| Detectar segredos                              | `gitleaks` (`gitleaks git --staged` antes de commitar)                                                                                                      | asdf                                                          |
| Lint de shell                                  | `shellcheck`                                                                                                                                                | asdf                                                          |
| Formatar JS/TS/JSON/MD/YAML                    | `prettier`                                                                                                                                                  | npm                                                           |
| Diffs do Git legíveis                          | `delta` (pager do git, tema Dracula)                                                                                                                        | asdf                                                          |
| Interface Git no terminal                      | `lazygit` (alias `lg`)                                                                                                                                      | asdf                                                          |
| Busca interativa                               | `fzf` (Ctrl+R histórico, Ctrl+T arquivos)                                                                                                                   | asdf                                                          |
| Pular para pastas frequentes                   | `zoxide` (`z <parte>`, `zi`)                                                                                                                                | binário, `~/.local/opt`                                       |
| Prompt                                         | `starship` (`~/.config/starship.toml`)                                                                                                                      | asdf                                                          |
| `ls`/`cat` melhores                            | `eza` (`l`, `ll`, `la`, `lt`, com ícones), `bat`                                                                                                            | asdf                                                          |
| Exemplos práticos de comandos                  | `tldr <comando>` (tlrc; páginas em português)                                                                                                               | binário, `~/.local/opt`                                       |
| Criar projeto no padrão                        | `new-project <nome> [pasta]` (git main, AGENTS.md + CLAUDE.md, justfile, lefthook, .editorconfig, .envrc.example; modelos em `~/.config/project-template/`) | `~/.local/bin`                                                |
| Notificação do macOS                           | `agent-notify <título> [msg]` (usado pelos hooks Stop/Notification do Claude Code)                                                                          | `~/.local/bin`                                                |
| Testar APIs HTTP                               | `xh` (ex.: `xh :3000/api/users`, `xh POST :3000/login email=a@b.c`)                                                                                         | asdf                                                          |
| Espaço em disco por pasta                      | `dust [pasta]`                                                                                                                                              | asdf                                                          |
| Monitor de processos/memória                   | `btm` (bottom; interativo, para o usuário) — agentes usem `sysload`                                                                                         | asdf                                                          |
| Histórico de comandos                          | `atuin` (Ctrl+R; SQLite em `~/.atuin`; sincronização desligada)                                                                                             | binário, `~/.local/opt`                                       |
| Testar/operar apps de desktop (E2E)            | `agent-desktop` (ver `docs/agentes/agent-desktop.md`)                                                                                                       | npm                                                           |
| Entender vídeos (gravações de tela, tutoriais) | `vts-extract` + skill `/video-to-skill` (ver `docs/agentes/video.md`)                                                                                       | fonte (cargo), `~/Library/Application Support/video-to-skill` |
| Capturar e comparar sites (design, responsivo) | `craft-anything-cli` / MCP `craft-anything` no Claude Code (alfa, 0.6.0; ver `docs/agentes/craft-anything.md`)                                              | binário, `~/.local/opt`                                       |
| Ler o dyld shared cache do macOS (RE)          | `ipsw dyld disass/xref/objc/symaddr <cache>` (blacktop, 3.1.745; só leitura; complementa REA/Ghidra)                                                        | binário, `~/.local/opt`                                       |
| Ler sensores SMC/HID com nome (só leitura)     | `iSMC temp\|power\|all -o json` (dkorunic, 0.17.4; ver `docs/agentes/macos-por-dentro.md`)                                                                  | binário, `~/.local/opt`                                       |
| Frequência/potência via IOReport sem root      | `macmon` (vladkens, 0.11.0; `macmon pipe` para JSON); medição independente, não prova semântica                                                             | binário, `~/.local/opt`                                       |
| OCR de PDFs e imagens (local, CPU)             | `indra-ocr` (1.1.2; ver `docs/agentes/indra-ocr.md`; pesos com licença comercial limitada)                                                                  | `uv tool`                                                     |
| Compilar projetos CMake                        | `cmake`                                                                                                                                                     | `uv tool`                                                     |
| Custo de uso do Claude Code                    | `ccusage daily` / `ccusage monthly`                                                                                                                         | npm                                                           |
| Git                                            | 2.56 do brew (`/opt/homebrew/bin/git`); 2.39 do Xcode em `/usr/bin/git`                                                                                     | brew                                                          |

Em shells de agentes (sem TTY ou com `CLAUDECODE`), `ls` e `cat` são os
originais do sistema; os aliases `eza`/`bat` só valem no terminal do usuário.

## Agentes, MCP e engenharia reversa

| Item                     | Situação                                                                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code              | MCPs: ai-memory, rea (pede aprovação: `ask`), playwright, context7, mister-download-manager, craft-anything; plugin `swift-lsp`; hooks Stop/Notification → `agent-notify` |
| Codex CLI 0.167          | MCPs: ai-memory, rea, playwright, context7 (OAuth), mister-download-manager; notificações `[tui]` via OSC 9 quando a aba não está em foco                                 |
| ai-memory 3.4.5          | memória compartilhada entre Claude e Codex; serviço LaunchAgent, web em http://127.0.0.1:49374/web                                                                        |
| REA (`rea-agents@6.8.0`) | engenharia reversa via MCP; Ghidra 12.1.4 em `~/.local/opt/ghidra_12.1.4_PUBLIC` (natives mac_arm_64 compilados), Hopper em `~/Applications`                              |

## Apps e editores

| App                     | CLI      | Observação                                                                                                                                                                                           |
| ----------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| iTerm2                  | —        | Dracula, FiraCode Nerd Font Mono, "Edição de texto natural" (⌥⌫ apaga palavra); janela Hotkey com ⌃\` (perfil Hotkey); sem integração de shell (o usuário não quer a barra de comando nem as marcas) |
| VS Code                 | `code`   | Dracula, Fira Code; extensões Swift (swift-vscode, lldb-dap) e Python (python, pylance, debugpy)                                                                                                     |
| Sublime Text 4          | `subl`   | Dracula, Fira Code, LSP (TS/Python), Terminus, JsPrettier                                                                                                                                            |
| Sublime Merge           | `smerge` | cliente Git gráfico                                                                                                                                                                                  |
| Mister Download Manager | `mdm`    | Gerenciador de downloads (GPL-3.0); MCP `mister-download-manager`; dados em `~/Library/Application Support/misterdownloadmanager` (ver `docs/agentes/mister-download-manager.md`)                    |
| Docker Desktop          | `docker` | **não inicia com o sistema**; use `dk up` / `dk down`                                                                                                                                                |

Serviços desligados no login (desempenho, `macos/tweaks.sh`): agente do Teams,
Microsoft AutoUpdate, DockerHelper. Spotlight ignora `~/.asdf` e `~/.local`.

## Terminal (zsh, `~/.zshrc`)

- Sugestões do histórico (zsh-autosuggestions), destaque de sintaxe
  (zsh-syntax-highlighting), ↑/↓ filtram histórico pelo que foi digitado,
  Tab com menu e sem diferenciar maiúsculas, histórico de 50.000 comandos.
- Plugins em `~/.local/share/zsh/plugins/`.
- Prompt starship em uma linha (` ~/pasta on  main❯`), símbolos Nerd Font.
- atuin (Ctrl+R), fzf (Ctrl+T), zoxide (`z`, `zi`), aliases Git (`gs`, `gl`, `gd`,
  `gds`, `gco`, `gsw`, `gp`, `lg`) e navegação (`..`, `...`, `dev`).
