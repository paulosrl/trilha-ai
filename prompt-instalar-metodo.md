# PROMPT: instalar o método Trilha AI num projeto que já existe

> Versão 1.5 · 28/11/2026
> Uso: dentro da pasta do projeto, abra o assistente e cole o bloco abaixo como primeira mensagem de uma conversa nova, sem mudar nada nele. O molde do método (o `AGENTS.md` e o `CLAUDE.md`) precisa estar numa destas pastas: `~/trilha-ai`, onde fica o método baixado do GitHub, ou `~/curso-dev-sdd-openspec/modelo`, onde o pacote do curso o deixa. Quando o assistente pedir para ler essa pasta, que fica fora do projeto, aprove. Aprove também o `openspec init`, quando o assistente pedir: ele grava as skills do OpenSpec na sua pasta pessoal. No fim, a IA mostra o resumo e pergunta se pode fazer o commit e o merge: ela só faz depois da sua resposta.

---

```text
Instale o método neste projeto, que já existe. O molde do método, com dois arquivos (`AGENTS.md` e `CLAUDE.md`), está numa destas pastas, nesta ordem: `~/trilha-ai` ou `~/curso-dev-sdd-openspec/modelo`. Use a primeira que tiver os dois arquivos. Se nenhuma das duas os tiver, pare e me pergunte onde está o molde.

Regras: não apague conteúdo do projeto (mover para outro arquivo, com o mesmo texto, pode); não mude código, testes nem arquivos globais (`~/.claude`, `~/.codex`, `~/.gemini`), fora o que o `openspec init` do passo 3 grava neles; não faça commit nem merge antes de eu autorizar, no passo 10. Siga os passos na ordem.

1. Rode `git status`. Se não for um repositório git, ou se houver mudanças sem commit, pare e diga o que fazer. Guarde o nome da branch atual: é a branch de origem.
2. Crie a branch `adota-metodo` a partir da branch atual.
3. Rode `openspec init --tools claude,codex,antigravity --language pt-BR`. Se o `openspec/` já existir, o init só atualiza.
4. Monte o `AGENTS.md`, que os três assistentes leem:
   - se o projeto não tem `AGENTS.md`, copie o do molde;
   - se tem, mantenha o conteúdo e acrescente, do molde, a linha do topo sobre o `@AGENTS.md` e as seções que faltarem ("Como responder", "OpenSpec", "Versão do OpenSpec", "Contexto limpo", "Modelo", "Git" e "Versão e changelog"), com o texto igual ao do molde.
5. Leve para a seção "Este projeto", no fim do `AGENTS.md`, as regras próprias do projeto que estão em outros arquivos de instruções na raiz (`CLAUDE.md`, `GEMINI.md`): o mesmo texto, sem resumir. Depois:
   - o `CLAUDE.md` fica só com a linha `@AGENTS.md`;
   - o `GEMINI.md` fica como está, mesmo com as regras dele já copiadas para o `AGENTS.md`: não o apague nem o mude, e pergunte no resumo o que fazer com ele.
   Preencha "Rodar" e "Testar" dessa seção com o que o projeto já diz (README, instruções). Não invente comandos.
6. Se uma regra do projeto contradiz uma do molde, não escolha: deixe as duas, liste-as no resumo e pergunte qual vale.
7. No `context` do `openspec/config.yaml`, acrescente no fim, sem mudar o resto: a stack (do manifesto ou do README) e a linha do material de origem. Se houver um documento de requisitos, aponte-o como material de origem; se não houver, escreva que o sistema já existia e que o comportamento atual está no código.
8. Rode `openspec validate --all --strict --no-interactive`.
9. Mostre o resumo: os arquivos criados, alterados e apagados, no projeto e fora dele (inclusive o que o `openspec init` gravou na pasta pessoal); o que foi movido, de onde para onde; as contradições; o resultado do validate; a versão atual do projeto (a última do `CHANGELOG.md` ou a última tag `vX.Y.Z`), da qual a próxima change continua. Termine com a pergunta: "Posso fazer o commit e juntar a `adota-metodo` na branch de origem?", com o nome da branch de origem.
10. Espere a minha resposta. Se eu disser que sim, faça o commit de tudo o que mudou no projeto, na `adota-metodo`; volte para a branch de origem; rode `git merge adota-metodo`; e mostre o `git log --oneline -3`. Se eu disser que não, ou pedir uma mudança, não faça o commit: faça o que eu pedir, mostre o que mudou e pergunte de novo.
```

---

## Notas de uso

| Situação | O que fazer |
| --- | --- |
| Você ainda não rodou o `openspec config profile` (Passo 7 do guia do curso; seção 1 do `README.md` do método) | Rode antes: ele vale para a máquina toda. Sem ele, o `openspec init` instala só sete skills, sem o `verify`. |
| O projeto já tem o método instalado na 2.0 do OpenSpec (existe `.agents/skills/openspec-propose/`) | Este prompt não é para ele: siga a seção "Subir para a 2.1" da referência do OpenSpec (`referencia-openspec.html`, no pacote do curso) ou a seção 6 do `README.md` do método. |
| Projeto novo, sem nada | Este prompt não é para ele: copie os dois arquivos do molde, como no Passo 8 do guia do curso ou na seção 3 do `README.md` do método. |
| O projeto tem mudanças sem commit, ou não está no git | O prompt para no passo 1, e a IA diz o que fazer. Responda, na mesma conversa, "faça o commit do que está aberto" (ou "rode o git init e faça o primeiro commit com o que já existe"): ela faz isso e continua a instalação sozinha, sem você colar o prompt de novo. |
| Depois do resumo | Leia o resumo e responda às perguntas da IA (as regras que se contradizem, o `GEMINI.md`). Se estiver de acordo, responda "sim": a IA faz o commit e o merge da `adota-metodo` na branch em que você estava. Se quiser mudar algo, diga o quê: ela muda e pergunta de novo. Depois do merge, a branch `adota-metodo` continua existindo; se quiser apagá-la, peça à IA. A partir daí, cada mudança é uma change: `/openspec-propose <nome>`. |
| A IA pergunta onde está o molde | Nenhuma das duas pastas que o prompt procura, `~/trilha-ai` e `~/curso-dev-sdd-openspec/modelo`, tem o `AGENTS.md` e o `CLAUDE.md` do método. Ponha o molde numa delas: baixe o método do GitHub para `~/trilha-ai` (seção 2 do `README.md` do método), ou descompacte o pacote do curso em `~/curso-dev-sdd-openspec` (Passo 8 do guia do curso). Depois responda com a pasta, por exemplo "está em ~/trilha-ai", ou com a pasta onde estão os dois arquivos: a IA continua de onde parou. |
| Arquivos globais (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/`) | Continuam valendo como antes: o prompt não mexe neles. Só o `openspec init` grava fora do projeto: as oito skills em `~/.agents/skills/` e os links delas em `~/.claude/skills/` e `~/.gemini/config/skills/`. Se a máquina já as tem, nada muda. |
| Comandos e skills próprios (`.claude/commands/`, `.agents/skills/`) | Ficam como estão. O `openspec init` não grava skills no projeto: ele só cria a pasta `openspec/`. |
| No Antigravity, o `agy` pede para aprovar o `openspec init` | Aprove: o comando grava as skills na sua pasta pessoal, e por isso o `agy` pede confirmação. Sem a aprovação, o `init` não roda, e a IA para com a branch `adota-metodo` já criada. |
| O projeto tem um `GEMINI.md` | O texto dele vai para o `AGENTS.md`, e o arquivo fica como estava. A IA pergunta no resumo o que fazer com ele. |
