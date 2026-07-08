# Guia de Instalação do RTK no Windows (Git Bash)

**RTK (Rust Token Killer)** — CLI proxy que reduz o consumo de tokens LLM em 60-90%.

> Testado no Windows 10/11 com Git Bash.

---

## Pré-requisitos

- [Git for Windows](https://git-scm.com/download/win) (com Git Bash)
- Conexão com internet

---

## Passo 1 — Baixar o binário

**Link direto (v0.42.4 — latest):**
https://github.com/rtk-ai/rtk/releases/download/v0.42.4/rtk-x86_64-pc-windows-msvc.zip

**Página de releases** (para versões futuras):
https://github.com/rtk-ai/rtk/releases

---

## Passo 2 — Extrair para o PATH

Extraia o conteúdo do `.zip` para:

```
C:\Users\<SEU_USUARIO>\.local\bin\
```

Se a pasta `~/.local/bin` não existir, crie-a no Git Bash:

```bash
mkdir -p ~/.local/bin
```

O resultado deve ser:

```
~/.local/bin/rtk.exe
```

> ⚠️ Não execute o `.exe` com duplo clique. Ele é uma ferramenta de terminal.

---

## Passo 3 — Configurar o PATH no Git Bash

Edite o arquivo `~/.bashrc`:

```bash
nano ~/.bashrc
```

Adicione a linha:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Recarregue o arquivo:

```bash
source ~/.bashrc
```

Verifique se o `rtk` está acessível:

```bash
rtk --version
```

Deverá exibir algo como:

```
rtk 0.42.4
```

> Se aparecer "command not found", feche e reabra o Git Bash.

---

## Passo 4 — Inicializar o RTK

```bash
rtk init -g
```

Esse comando configura:

- **Hook do Claude Code** (se estiver instalado)
- **Plugin do OpenCode** (se estiver instalado)
- **Arquivo `~/.claude/RTK.md`** com instruções de uso
- **Referência `@RTK.md`** no `~/.claude/CLAUDE.md`

> No Windows nativo, o hook auto-rewrite **não funciona** (requer shell Unix). O RTK opera em **modo CLAUDE.md injection** — o agente recebe as instruções mas os comandos não são reescritos automaticamente.

---

## Passo 5 — Verificar a instalação

```bash
rtk gain
```

Mostra as estatísticas de economia de tokens. Se funcionar, a instalação está correta.

Teste manualmente um comando:

```bash
rtk git status
```

---

## (Opcional) Plugin OpenCode

Se você usa OpenCode, verifique se o plugin foi instalado:

```bash
ls ~/.config/opencode/plugins/rtk.ts
```

Se não existir, instale manualmente:

```bash
rtk init -g --opencode
```

---

## (Opcional) Configuração

Crie o arquivo de configuração:

```bash
mkdir -p ~/.config/rtk
```

Exemplo de `~/.config/rtk/config.toml`:

```toml
[hooks]
exclude_commands = ["curl", "playwright"]

[tee]
enabled = true
mode = "failures"
```

---

## Resumo

| Etapa | Comando |
|---|---|
| Baixar | `rtk-x86_64-pc-windows-msvc.zip` do GitHub Releases |
| Extrair | Para `~/.local/bin/` |
| PATH | `export PATH="$HOME/.local/bin:$PATH"` no `~/.bashrc` |
| Inicializar | `rtk init -g` |
| Verificar | `rtk --version` e `rtk gain` |

---

## Links

- [GitHub](https://github.com/rtk-ai/rtk)
- [Documentação oficial](https://www.rtk-ai.app/guide)
- [Releases](https://github.com/rtk-ai/rtk/releases)

