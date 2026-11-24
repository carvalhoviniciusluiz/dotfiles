<!-- Guia carregado sob demanda: o índice "Guias de ferramentas" do AGENTS.md global aponta para cá. Conteúdo movido sem mudança em 2026-11-24. -->

# `ipsw`, `iSMC` e `macmon`: macOS por dentro, junto com o REA/Ghidra

Para quê: o REA/Ghidra lê o código de um app. Estes três completam o que ele
não alcança sozinho: as bibliotecas do próprio macOS e os valores reais do
hardware. Todos são só leitura e não precisam de sudo.

- **Bibliotecas do sistema (`ipsw`).** Desde o macOS 11, Foundation, AppKit,
  IOKit, `libsystem_*` etc. não existem como arquivo. Elas ficam no dyld
  shared cache
  (`/System/Volumes/Preboot/Cryptexes/OS/System/Library/dyld/dyld_shared_cache_arm64e`,
  2,4 GB).
  - Perguntas pontuais, sem Ghidra: `ipsw dyld symaddr <cache> <símbolo>
--image <dylib>`, `a2s <cache> <endereço>` (endereço → símbolo),
    `disass <cache> --vaddr <endereço>`, `str` (busca texto), `objc`,
    `swift`. Cada uma leva cerca de 0,5 s e chega a uns 500 MB de pico.
  - Para decompilar uma biblioteca do sistema no REA:
    `ipsw dyld extract <cache> <dylib> --output <scratchpad>`, e depois abrir
    o arquivo extraído com `open_binary`. **Nunca abra o cache inteiro no
    Ghidra**: são 2,4 GB, e a análise estoura os 8 GB de RAM.
  - Uso típico: o app chama `IOServiceGetMatchingServices`,
    `host_processor_info` ou um método ObjC do sistema, e você precisa saber
    o que a função faz ou a quem um endereço pertence.
- **Sensores (`iSMC`).** `iSMC temp|power|fans|volt|curr|batt|all -o json`
  lê as chaves SMC/HID com nome, chave de 4 letras, unidade e valor.
- **Uso e potência (`macmon`).** `macmon pipe -s 1 -i 500` devolve uma
  amostra JSON do IOReport: uso e frequência por cluster de CPU, GPU, ANE,
  potência e memória. Sem root.
- **Como combinar:** levante uma hipótese no código (REA), confirme o símbolo
  ou a chave com `ipsw`/`iSMC`, e compare o valor do app com uma medição
  independente (`iSMC`/`macmon`). Uma medição igual confirma o valor, não
  prova como o outro programa o calcula.
- Não use `macmon` em modo interativo (sem `pipe`): ele abre uma tela
  cheia.
