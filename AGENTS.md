# AGENTS.md

Regras comuns de projeto com OpenSpec. Valem para o Claude Code, o Codex e o Antigravity.
O `CLAUDE.md` começa com a linha `@AGENTS.md`: não apague essa linha.

## Como responder

- Em pt-BR, com acentos, em linguagem simples.
- Nunca acrescente regras que eu não mandei, nem inclua conclusões que você mesmo tirou.

## OpenSpec

- O trabalho anda em changes. Caminho padrão: explore (opcional) → propose → revisão humana do plano → apply → verify → archive.
- Não escreva código antes de o plano ser revisado.
- Ao terminar o propose, diga que o próximo passo é a revisão humana do plano e que o commit do plano vem depois dela, não antes.
- A spec viva (`openspec/specs/`) só muda pelo delta de uma change, aplicado pelo sync ou pelo archive. Não a edite à mão; a exceção é o `## Purpose`, que o OpenSpec manda mudar direto na spec.
- O `context` do `openspec/config.yaml` diz onde está o PRD e qual é a stack. Antes de cada propose, confira: se faltar um dos dois, acrescente-o no fim do `context`, sem mudar o resto do arquivo, e diga o que acrescentou. A linha do PRD é a que o Handoff do PRD traz; a stack vem do briefing ou da conversa. Se não achar a stack, pergunte antes de seguir.
- Para conferir specs e changes: `openspec validate --all --strict --no-interactive`. Rode no fim do propose, antes do commit do plano e antes do archive, mostre o resultado e não siga com ele reprovando: o que reprova na change em andamento corrige-se na hora. Se o que reprova estiver na spec viva ou numa change antiga, pare e avise: isso não vira exceção documentada.

## Versão do OpenSpec

- Antes de cada propose, rode `openspec version --check`. Se a saída não disser `OpenSpec is up to date.`, avise em uma linha.

## Contexto limpo

- O OpenSpec rende mais com o contexto limpo, e o estado da change fica no disco: uma conversa nova continua o trabalho.
- Ao terminar uma etapa, diga o próximo comando e sugira limpar o contexto antes dele: no terminal, `/clear`; no editor do Antigravity, uma conversa nova (o botão `+`, "New Conversation", no topo do painel da IA). Dê o texto pronto para colar, com o comando da ferramenta em uso, por exemplo: "`/clear` e depois `/openspec-apply-change <nome>`".
- Faça isso sempre depois do propose (antes do apply), do apply, do verify e do archive. Se a conversa já estiver longa e chegar um pedido sem relação com ela, sugira limpar antes de começar.
- Se a pessoa responder só "ok" ou "pode seguir", lembre em uma linha e espere. Siga na mesma conversa só se ela pedir isso.

## Modelo

- Não sugira trocar para um modelo mais simples no meio de uma change: o OpenSpec recomenda o modelo de raciocínio mais forte do assistente em todas as etapas.

## Git

- O OpenSpec não usa o git. Convenção: uma branch por change, e `openspec/` vai no commit junto com o código.
- Antes de cada propose, crie a branch `change/<nome>` a partir da `main`.
- Quando eu aprovar o plano, rode a conferência de novo e faça o commit do plano.
- Antes do primeiro commit com código, crie o `.gitignore` (ou complete o que existir) com os arquivos de dados e os que a stack gera, e diga o que pôs nele.
- No apply, ao terminar cada grupo de tarefas do `tasks.md`, faça um commit com o código e o `tasks.md`.
- No fim do apply, rode os testes, faça o commit do que sobrou, para o `git status` ficar limpo, e mostre o resultado dos testes, o `git log --oneline` da change e o `git status`.
- Depois do archive e do `CHANGELOG.md`, pergunte se pode integrar a change e espere o meu "sim". Com ele, faça o commit, o merge da branch na `main`, a tag da versão e apague a branch com `git branch -d`.
- Antes de criar a branch e antes do merge, se o `git status` não estiver limpo ou se não houver a `main`, pare e avise.
- Nunca faça push nem `git reset --hard`. Depois da integração, se o projeto tiver um repositório remoto, mostre o comando pronto para eu enviar a `main` e a tag nova (por exemplo, `git push origin main v1.2.0`); sem remoto, não fale do push.
- Nunca faça commit de segredos (`.env`, chaves, tokens). Se aparecer um, pare e avise.

## Versão e changelog

- Convenção deste projeto, não do OpenSpec, que não cuida de versão: cada change arquivada vira uma versão, no padrão SemVer 2.0.0 (`MAJOR.MINOR.PATCH`). Num projeto sem versão, a primeira é a `1.0.0`; num que já tem (no `CHANGELOG.md` ou em tags `vX.Y.Z`), continue da última.
- O número sai do delta da change, comparado com a última versão do `CHANGELOG.md`:
  - MAJOR: quebra o uso ou os dados de antes (requisito removido, ou mudado sem compatibilidade);
  - MINOR: acrescenta comportamento e mantém funcionando o que existia;
  - PATCH: só corrige um defeito, sem requisito novo.
- Logo depois do archive, ainda na branch da change e antes de sugerir limpar o contexto, acrescente a versão no topo do `CHANGELOG.md` (crie o arquivo na primeira vez), no formato Keep a Changelog 1.1.0: `## [X.Y.Z] - AAAA-MM-DD`, uma linha com o nome da change e as seções que couberem (Adicionado, Modificado, Removido, Corrigido), na língua do negócio, a partir do `proposal.md`. Diga o número escolhido e por quê.
- A tag nasce na `main`, depois do merge: `git tag -a vX.Y.Z -m "<nome da change>"`. Nunca mude nem apague uma tag que já existe.

## Este projeto

- No primeiro apply em que o projeto passar a rodar, preencha as linhas "Rodar:" e "Testar:" abaixo com os comandos de verdade, entre crases, e diga o que escreveu. Se um apply depois mudar esses comandos, atualize as linhas e diga o que mudou.
- Rodar:
- Testar:
