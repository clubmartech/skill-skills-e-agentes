# skills-e-agentes

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Camada de IA**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Criar, adaptar, instalar, verificar e replicar skills e agentes: fonte de verdade única, instalador que replica em cada runtime, verificador de saúde, catálogo medido, registro de externas com licença, formato de agente e skill agnóstica + `references/`, nunca caminho absoluto.

**Quando usar.** Use para "cria uma skill", "transforma isso em skill", "atualiza a skill X", "a skill não dispara", "novo agente", "replica em outra máquina", "baixa essa skill do GitHub", "audita as skills".

**Quando não usar.** NÃO use para só executar uma skill, para o criador de skills nativo do assistente nem para só rodar o verificador (agente auditor).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Diga se quer criar, adaptar, instalar, auditar ou replicar uma skill ou agente, e descreva o trabalho repetido que ela cobre.
2. Peça primeiro a checagem 'vale criar?', para evitar skill que duplica outra.
3. Depois de criar, rode o instalador, o catálogo e o doctor do harness e leia o relatório.

## Exemplo

**Pedido ao agente:**

> Minha equipe de suporte em Bogotá responde sempre os mesmos 15 tipos de reclamação. Quero transformar isso numa skill.

**O que você recebe:**

Veredito de que vale criar (trabalho repetido, método estável). Esqueleto da skill: description de até 700 caracteres com gatilho e antigatilho, corpo agnóstico, tabela de reclamações em references/, bloco 'Conecta com'. Passos de instalação e checagem com o doctor, e a lista do que não foi testado.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `operacao.skills_fonte` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.skills_instalador` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.skills_verificador` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.skills_catalogo` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.runtimes` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.registro_decisoes_ia` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-skills-e-agentes
cd skill-skills-e-agentes
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `skills-e-agentes` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`engenharia-de-loop`](https://github.com/clubmartech/skill-engenharia-de-loop)
- [`ia-aplicada`](https://github.com/clubmartech/skill-ia-aplicada)
- [`negocio-loop`](https://github.com/clubmartech/skill-negocio-loop)
- [`organizacao-do-acervo`](https://github.com/clubmartech/skill-organizacao-do-acervo)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
