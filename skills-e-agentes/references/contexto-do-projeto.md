# Contexto do projeto — manutenção de skills e agentes

A `SKILL.md` descreve o padrão: **fonte única → instalador → runtimes gerados → verificador → catálogo**.
Os nomes de pasta e de arquivo abaixo são sugestões; troque pelos do seu projeto e registre-os nos campos.
Nunca invente valores: se faltar, pergunte.

## Campos do contexto que a skill usa

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `operacao.skills_fonte` | pasta onde skills e agentes são editados (a fonte de verdade) | `ia/skills/`, `ia/agents/` | sim |
| `operacao.skills_instalador` | comando que replica a fonte nos runtimes (com modo de simulação) | `bash ia/scripts/instalar.sh --dry-run` | sim para publicar |
| `operacao.skills_verificador` | comando que confere saúde e divergência fonte × runtime | `bash ia/scripts/verificar.sh` | sim para declarar pronto |
| `operacao.skills_catalogo` | catálogo/inventário gerado | `ia/CATALOGO.md` | não |
| `operacao.runtimes` | assistentes e pastas geradas | Claude Code `.claude/skills/` · Codex `.agents/skills/` e `.codex/agents/` · Cursor `.cursor/` | sim |
| `operacao.registro_decisoes_ia` | decisões, recusas e remoções de skills, com data e motivo | `ia/decisoes.md` | recomendado |
| `operacao.regras_do_projeto` | guardrails que vencem a skill | `REGRAS.md` | não |

## O mínimo de cada peça (se o seu projeto ainda não tem)

**Fonte única.** Uma árvore versionada (Git) com `skills/<nome>/SKILL.md` (+ `references/`, `scripts/`) e
`agents/<nome>.md`. Declare num arquivo curto (ex.: `FONTE-DE-VERDADE.json`) o que é **original** e o que é
**derivado/gerado**, para que ninguém edite o derivado.

**Instalador.** Um script que, por skill, copia a fonte para cada runtime (`rsync -a --delete` por pasta de skill,
nunca da pasta pai), converte o formato do agente para os assistentes que leem outro formato, grava um arquivo
`_GERADO-NAO-EDITAR.txt` em cada pasta gerada e oferece **`--dry-run`**. Ele não apaga skills de terceiros que o
próprio usuário instalou fora da fonte.

**Verificador.** Um script que sai com código ≠ 0 se houver: skill sem `name` igual à pasta; `description` ausente,
curta demais ou acima do limite (sugestão: 700 caracteres) ou sem gatilho/antigatilho; caminho absoluto de usuário;
credencial ou token no texto; divergência fonte × runtime; referência `[texto](caminho)` quebrada; skill citada em
"conecta com" que não existe. Um modo `--rapido` basta para o dia a dia.

**Catálogo e inventário.** Gerados por script, nunca à mão: lista de skills com tamanho (peso) e número de
referências, e quais citam quais (grafo). Serve também para achar **skill órfã** (0 citações) e telemetria de
disparo (quais skills nunca foram ativadas).

**Sincronização em nuvem.** Em drive sincronizado (Google Drive, Dropbox, OneDrive), o disco local pode estar atrás
da nuvem: faça o instalador e o verificador começarem por uma guarda de sincronização (nada pendente) antes de
confiar no que vê.

## Fluxo de manutenção

1. Identifique a fonte e leia a versão atual. Antes de alterar governança compartilhada, confira conteúdo e data; outras sessões ou pessoas podem estar editando.
2. Corrija o método na fonte. Para skill de terceiros, registre a adaptação (ficha de origem) mantendo o original.
3. Se o seu projeto tem contratos entre skills (entradas, saídas, fronteiras, relações), atualize o contrato da skill.
4. Rode o instalador em simulação e confira as alterações; depois a instalação autorizada.
5. Rode o verificador e regere o catálogo.
6. Confira cenários de uso: seleção (a skill certa dispara?), preservação de fatos e autorização, referências, formato e passagem. YAML válido não prova uma boa decisão.

Não edite cache de plugin nem réplica para fazer uma correção persistente: a próxima instalação sobrescreve.

## Portabilidade e máquina nova

Skills específicas do projeto ficam no repositório do projeto; skills globais do usuário ficam no escopo do usuário
(ex.: `~/.claude/skills/`). Dependências executáveis (Node, Python, ffmpeg...) e OAuth são da máquina: documente-as
num `LEIA-ME` do projeto, não nas skills. Em máquina nova: clonar a fonte, rodar o instalador, rodar o verificador,
recarregar o assistente. Em pastas sem Git, ponte relativa de descoberta (symlink ou cópia leve) em vez de
instalar contexto de negócio no perfil global.

## Formatos por assistente

Não adapte as regras de um assistente a outro apenas trocando o nome do produto. Regras, hooks, agentes e configuração
têm esquemas próprios; use a documentação do alvo. Agentes executores partem de uma fonte única de agentes; a
conversão para o formato de cada runtime (por exemplo, TOML para o Codex) é feita pelo instalador, não por manutenção
manual de outra cópia.

## Recuperação

A declaração de fonte de verdade identifica originais e derivados. Backup preserva a versão anterior; regeneração
parte do canônico. Não escolha uma réplica como fonte pela data mais recente sem verificar a origem da mudança.

## Atualização isolada de uma skill

Quando a validação global apontar problemas em outras áreas, registre-os e atualize só a skill saudável com um
gerador parcial (se o instalador o tiver): simulação → gravação → comparação de paridade, sem apagar outras skills
nem declarar saúde global. A instalação completa e a auditoria global continuam pelos comandos de `operacao.skills_instalador`
e `operacao.skills_verificador`.
