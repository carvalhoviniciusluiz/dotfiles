<!-- Guia carregado sob demanda: o índice "Guias de ferramentas" do AGENTS.md global aponta para cá. Conteúdo movido sem mudança em 2026-11-24. -->

# `agent-desktop`: testar a interface de apps de desktop

Para quê: ver e operar apps nativos (macOS) pela árvore de acessibilidade, para
testes de ponta a ponta de interface (clicar, digitar, alternar, rolar, ler
estado, capturar a janela). Cada comando imprime um JSON com refs (`@<snapshot>:eN`).
Versão fixada 1.2.0 (`versions.env`).

- Comece com `agent-desktop status` e `agent-desktop skills get desktop` (guia do
  ciclo snapshot → ação → verificação); `agent-desktop skills get platform` para o macOS.
- **Só modo headless (padrão)**: ações semânticas, sem mover o mouse nem tomar o
  foco. **Nunca use `--headed`** (mouse/teclado físicos) sem o usuário permitir
  naquele momento: ele estaria usando a máquina.
- Requer Acessibilidade para o app que o executa (iTerm) em Ajustes do Sistema →
  Privacidade e Segurança → Acessibilidade; quem concede é o usuário. Se
  `agent-desktop permissions` disser `denied`, peça — não tente contornar.
- Use só em apps do próprio projeto (builds de desenvolvimento), nunca em apps
  pessoais do usuário (e-mail, navegador, mensagens).
- Não mede tempo de quadro nem fluidez: performance se mede de dentro do app
  (gates do projeto).
