# Trilha AI: desenvolvimento assistido por IA com SDD e OpenSpec

**Versão do método:** 4.7.0, de 4 dez. 2026, para o OpenSpec 2.1 e 2.2.

O método é o [OpenSpec](https://openspec.dev) padrão, mais um arquivo de instruções com regras comuns para o Claude Code, o Codex e o Antigravity. Não há script nem programa a instalar além das ferramentas oficiais: tudo são arquivos de texto, nos lugares que cada ferramenta já lê.

| Arquivo | Para que serve |
| --- | --- |
| [AGENTS.md](AGENTS.md) | As regras: o ciclo do OpenSpec (no fim do propose, a IA lembra que a revisão humana do plano vem antes do commit do plano), a versão do OpenSpec (antes de cada propose, a IA confere a versão instalada e avisa em uma linha se houver versão nova), o contexto limpo, o modelo (a IA não sugere trocar para um modelo mais simples no meio de uma change), o git (a IA cria a branch da change antes do propose, faz o commit do plano quando você o aprova, cria o `.gitignore` antes do primeiro commit com código, faz um commit por grupo de tarefas no apply e, depois do seu "sim", o merge na `main`, a tag e apaga a branch; nunca faz push e, num projeto com remoto, mostra o comando do push pronto depois da integração), a versão (cada change arquivada vira uma versão no `CHANGELOG.md`, com tag) e a seção "Este projeto" (a IA preenche como rodar e testar) |
| [CLAUDE.md](CLAUDE.md) | Uma linha só, `@AGENTS.md`, que faz o Claude Code ler o `AGENTS.md` |
| [prompt-gerar-prd.md](prompt-gerar-prd.md) | O prompt que escreve o PRD de um produto novo e o plano de changes |
| [prompt-instalar-metodo.md](prompt-instalar-metodo.md) | O prompt que leva o método a um projeto que já existe, sem perder o que ele tem |
| [LICENSE](LICENSE) | A licença MIT do método |

---

## 1. As ferramentas (uma vez por máquina)

Num terminal: no Windows, o do WSL (Ubuntu); no Mac, o app Terminal.

1. **git**, já identificado.

   **No Windows (WSL):**

   ```bash
   sudo apt install -y git curl python3
   ```

   **No Mac:**

   ```bash
   xcode-select --install
   ```

   Instale também o **Python 3** pelo instalador oficial: em <https://www.python.org/downloads/macos/>, baixe o "macOS installer" da versão mais recente e abra o arquivo `.pkg`. O Python que vem com as ferramentas da Apple pode ser uma versão antiga.

   Depois, nos dois:

   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seu@email.com"
   git config --global init.defaultBranch main
   ```

2. **Pelo menos um assistente**, com o instalador oficial:

   | Assistente | Instalar |
   | --- | --- |
   | Claude Code | `curl -fsSL https://claude.ai/install.sh \| bash` |
   | Codex | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` |
   | Antigravity | `curl -fsSL https://antigravity.google/cli/install.sh \| bash` |

   Depois do Codex e do Antigravity, feche o terminal e abra um novo: os comandos `codex` e `agy` só aparecem nos terminais abertos depois do instalador. O modelo de raciocínio mais forte, que o OpenSpec recomenda, não está nos planos gratuitos: no Codex, fica do ChatGPT Plus para cima; no Antigravity, do Google AI Pro para cima.

3. **O OpenSpec**, com o `verify` ligado:

   ```bash
   curl -fsSL https://openspec.dev/cli/install.sh | sh
   openspec config profile
   ```

   No seletor do segundo comando: escolha configurar os workflows, deixe os seis já marcados e marque também o `verify`.

   Para atualizar o OpenSpec depois (antes de cada propose, a IA avisa quando sai versão nova), rode os dois, nesta ordem: `openspec install` baixa a versão nova e troca a que está em `~/.local/bin`; `openspec update` atualiza as skills da sua pasta pessoal (uma vez, em qualquer pasta). Se um assistente estiver aberto, feche e abra de novo.

## 2. Baixar o método

O jeito mais simples, sem configurar nada: no GitHub, abra este repositório, clique em **Code** e depois em **Download ZIP**. O arquivo se chama `trilha-ai-main.zip`.

**No Windows (WSL):** troque `SEU_USUARIO` pelo seu nome de usuário do Windows:

```bash
python3 -m zipfile -e /mnt/c/Users/SEU_USUARIO/Downloads/trilha-ai-main.zip ~
mv ~/trilha-ai-main ~/trilha-ai
```

**No Mac:**

```bash
python3 -m zipfile -e ~/Downloads/trilha-ai-main.zip ~
mv ~/trilha-ai-main ~/trilha-ai
```

Se o Safari já tiver descompactado o arquivo (em Downloads aparece a pasta `trilha-ai-main`), troque os dois comandos por `mv ~/Downloads/trilha-ai-main ~/trilha-ai`.

Se você já usa o git, pode clonar em vez de baixar: `git clone https://github.com/paulosrl/trilha-ai.git ~/trilha-ai`.

A pasta `~/trilha-ai` é só o molde: o projeto fica em outra pasta.

## 3. Num projeto novo

Na pasta do projeto, vazia:

```bash
git init
openspec init --tools claude,codex,antigravity --language pt-BR
cp ~/trilha-ai/AGENTS.md ~/trilha-ai/CLAUDE.md .
```

O `openspec init` cria no projeto só a pasta `openspec/`. As skills do OpenSpec ficam na sua pasta pessoal, uma vez só para todos os projetos da máquina: em `~/.agents/skills/` (o Codex lê dali), com links em `~/.claude/skills/` (Claude Code) e `~/.gemini/config/skills/` (Antigravity). Se um assistente estiver aberto, feche e abra de novo.

O `cp` traz as regras. Não apague a linha `@AGENTS.md` do `CLAUDE.md`: quando existe um `CLAUDE.md`, o Claude Code só lê o `AGENTS.md` por causa dela. As linhas "Rodar:" e "Testar:", no fim do `AGENTS.md`, a IA preenche no primeiro apply em que o projeto passa a rodar.

No Antigravity (`agy`), quando ele perguntar `Allow access to this file?` sobre uma skill na pasta pessoal, aprove: algumas skills leem outra (o archive lê a do sync), e sem isso a etapa termina sem fazer nada.

Para começar o produto, abra o assistente nessa pasta e cole o prompt de [prompt-gerar-prd.md](prompt-gerar-prd.md). O PRD aprovado fica em `docs/prd.md`, e o fim dele traz o pedido da primeira change.

## 4. Num projeto que já existe

Não copie os dois arquivos por cima: o `CLAUDE.md` ou o `AGENTS.md` do projeto seriam substituídos. Na pasta do projeto, com tudo já no commit, abra o assistente e cole o prompt de [prompt-instalar-metodo.md](prompt-instalar-metodo.md), sem mudar nada nele. O prompt acha o molde em `~/trilha-ai` sozinho. Quando o assistente pedir para ler essa pasta, aprove; no `agy`, aprove também o `openspec init`, que grava as skills na sua pasta pessoal.

A IA cria a branch `adota-metodo`, roda o `openspec init`, monta o `AGENTS.md` com as regras do método e leva para ele, com o mesmo texto, as regras que o projeto já tinha no `CLAUDE.md` e no `GEMINI.md`; o `GEMINI.md` fica como estava, e a IA pergunta o que fazer com ele. No fim, mostra um resumo do que mudou no projeto e na sua pasta pessoal e pergunta se pode fazer o commit e o merge da `adota-metodo` na branch de origem. Revise com `git status` e `git diff` e responda: ela só faz o commit e o merge depois do seu "sim". A primeira change continua da versão que o projeto já tem.

## 5. O dia a dia

Cada mudança é uma change, numa branch própria, que a IA cria antes do propose:

| Passo | Claude Code | Codex | Antigravity |
| --- | --- | --- | --- |
| Propor (o plano, sem código) | `/openspec-propose <nome>` | `$openspec-propose` | `/openspec-propose` |
| Corrigir o plano | `/openspec-update-change <nome>` | `$openspec-update-change` | `/openspec-update-change` |
| Implementar | `/openspec-apply-change <nome>` | `$openspec-apply-change` | `/openspec-apply-change` |
| Conferir | `/openspec-verify-change <nome>` | `$openspec-verify-change` | `/openspec-verify-change` |
| Arquivar | `/openspec-archive-change <nome>` | `$openspec-archive-change` | `/openspec-archive-change` |

Revise o plano antes do apply e aprove-o no assistente (por exemplo, `Aprovo o plano da change <nome>.`): a IA confere de novo e faz o commit do plano. No fim do apply, ela mostra os testes, o `git log` e o `git status`. Depois do archive, a IA anota a versão no `CHANGELOG.md` e pergunta se pode integrar a change; com o seu "sim", faz o commit, o merge na `main`, a tag e apaga a branch. A IA não faz push: num projeto com repositório remoto, ela mostra, depois da integração, o comando pronto para você enviar a `main` e a tag nova (por exemplo, `git push origin main v1.2.0`). O git da change fica com a IA: você aprova o plano e responde "sim" à integração. Depois do propose, do apply, do verify e do archive, a IA sugere limpar o contexto (no Claude Code, `/clear`): aceite, porque o estado da change fica no disco.

Use o modelo de raciocínio mais forte do assistente em todas as etapas, inclusive no archive, que funde o delta na spec viva: é a recomendação do OpenSpec. Não troque para um modelo mais simples no meio de uma change.

## 6. Atualizar o método

Baixe o ZIP de novo (ou rode `git pull` na pasta, se clonou) e compare com o que o projeto tem. O `AGENTS.md` de cada projeto é seu: leve só as regras que mudaram, sem apagar a seção "Este projeto".

### Projeto que já usa o método na 2.0 do OpenSpec

Na 2.1, o fluxo e o nome das skills não mudaram; mudou onde elas ficam. Num projeto da 2.0, elas estão dentro dele (`.agents/skills/`, com links em `.claude/skills/`). Não use o `prompt-instalar-metodo.md` para isso; os passos são estes:

1. Faça o commit do que estiver aberto. Guarde fora da pasta da skill qualquer edição feita numa skill do OpenSpec: o `update` substitui a pasta inteira de cada skill.
2. Instale a CLI 2.1 como no item 3 da seção 1.
3. Rode `openspec update` na pasta do projeto, **num terminal**. Ele pergunta onde guardar as skills:
   - **Keep in this project** (Enter): atualiza as skills no projeto e grava `skillsScope: project` no `openspec/config.yaml`;
   - **Switch to global**: apaga as skills e os links do projeto e instala as skills na sua pasta pessoal, como num projeto novo.
4. Faça o commit: do `config.yaml`, se manteve; das remoções, se passou para o global.
5. No `AGENTS.md` do projeto, troque as seções "OpenSpec" e "Modelo" pelas deste repositório e copie a primeira linha da seção "Este projeto". Rode `openspec validate --all --strict --no-interactive` e faça um commit à parte.

Se passou para o global, cada colega puxa o commit e roda `openspec update` num terminal (antes, atualize a CLI de todo o time: as versões anteriores só conhecem as skills no projeto). O agente do GitHub Copilot que roda no GitHub não enxerga a pasta pessoal de ninguém: se o time o usa, mantenha as skills no projeto.

Um projeto ainda na 1.x sobe primeiro pelo guia oficial "Upgrade to 2.0" (<https://openspec.dev/docs/upgrade-to-2>).

## Licença

O método é software livre, sob a licença MIT: veja o [LICENSE](LICENSE).

O método usa o [OpenSpec](https://github.com/Fission-AI/OpenSpec) (licença MIT), o Claude Code, o Codex e o Antigravity, cada um instalado pelo instalador oficial e com a sua própria licença. Este repositório não traz código nem texto dessas ferramentas: os arquivos que o `openspec init` cria no seu projeto vêm do próprio OpenSpec.
