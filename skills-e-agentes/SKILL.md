---
name: skills-e-agentes
description: >-
  Criar, adaptar, instalar, verificar e replicar skills e agentes: fonte de verdade única,
  instalador que replica em cada runtime, verificador de saúde, catálogo medido, registro de
  externas com licença, formato de agente e skill agnóstica + `references/`, nunca caminho
  absoluto. Use para "cria uma skill", "transforma isso em skill", "atualiza a skill X", "a skill
  não dispara", "novo agente", "replica em outra máquina", "baixa essa skill do GitHub", "audita as
  skills". NÃO use para só executar uma skill, para o criador de skills nativo do assistente nem
  para só rodar o verificador (agente auditor).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu projeto pelo arquivo de contexto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto,
ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `operacao.skills_fonte`, `operacao.skills_instalador`,
`operacao.skills_verificador`, `operacao.skills_catalogo`, `operacao.runtimes`, `operacao.registro_decisoes_ia`,
`operacao.regras_do_projeto`. Os nomes de arquivo são **sugestões** (a pasta-fonte, o instalador e o verificador
podem ter outro nome no seu projeto).
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Skills e agentes — fonte única, instalador, verificador

```
fonte de verdade (skills próprias e externas, agentes)       ex.: skills/, agents/
        │  instalador (cópia por skill, simulação antes)     ex.: instalar.sh
        ▼
runtimes gerados (um por assistente) ← nunca editar aqui; o próximo install sobrescreve
        ex.: .claude/skills/, .agents/skills/, .cursor/, .codex/agents/
espelho do agente para o runtime que lê outro formato
        │
verificador de saúde (compara fonte × runtime, descrição, caminhos, credenciais)   ex.: verificar.sh
        │
catálogo e inventário medidos (gerados, nunca à mão)       ex.: CATALOGO.md
```

O padrão serve a qualquer projeto: **uma fonte editável, um instalador que replica, um verificador que acusa divergência**. Se o seu projeto ainda não tem os três, [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) descreve o mínimo de cada um.

## Antes de criar: vale?

Três perguntas, todas "sim": a tarefa repete? existe um jeito certo que o modelo não adivinha? explicar de novo custa mais que escrever uma vez? Pedido único → resolva e siga. Antes de escrever, procure o nome e o tema no registro de decisões da camada de IA (`operacao.registro_decisoes_ia`) e no registro de skills externas: se já houve recusa ou remoção registrada, recriar exige dizer o que mudou desde então. Sem registro? Crie um de uma página (data, skill, decisão, motivo) na primeira recusa ou remoção. **Skill ensina** (formato, regra, caminho); **agente executa** trabalho isolado com ferramentas restritas. Na dúvida, skill.

## A forma: agnóstica em cima, específica embaixo

- **`SKILL.md` descreve a habilidade** — o que faz, quando dispara, o método, os erros que evita — sem nome de empresa ou pessoa, sem caminho de acervo, sem dado do negócio fixo no texto. O que muda por projeto entra como **campo de contexto** (`grupo.campo`) ou variável de ambiente.
- **`references/` carrega o aprofundamento**: documentos longos, tabelas, e o `contexto-do-projeto.md` com a lista de campos que a skill lê e o que ela faz quando faltam. Skill pública e portável não carrega fato de uma empresa; skill privada de um projeto pode carregar, mas isso fica em `references/`, nunca no `SKILL.md`.
- **Seção de contexto:** toda skill que depende de dado do negócio abre com "Antes de começar: contexto do projeto", lista os campos de que precisa e manda perguntar só o que faltar, sem inventar.
- Uma skill nova se justifica pelo **gatilho distinto**, não pelo documento longo: cada `description` é carregada em toda sessão. Skill longa vira `references/`, não sub-skill.

## Criar uma skill

1. Nome em `kebab-case`, sem acento, sem marca. Confira que não existe skill vizinha (própria, externa, plugin).
2. Frontmatter `name` = nome da pasta; **`description` é o roteador**: o que faz **e** quando usar, em terceira pessoa, com gatilhos entre aspas e antigatilho ("NÃO use para X — isso é `y`"). Curta demais o verificador rejeita; genérica demais nunca dispara.
3. Corpo: por que existe, método, tabela para decisão, índice de referências, "conecta com" pelas skills irmãs, guard-rails.
4. **Nunca fixe caminho absoluto de usuário.** Em script, ache a raiz subindo até o arquivo-âncora; em Markdown, caminho relativo à raiz. Scripts que rodam do acervo não gravam bytecode.
5. Publique e verifique: instalador (simulação antes) → verificador → catálogo → inventário. Reinicie o assistente (ou recarregue as skills) para que ela apareça na sessão.

## Adaptar

Edite a fonte, nunca o runtime. Regra que mudou no mundo muda na skill **no mesmo dia**. Se alguém editou o runtime por engano, o verificador mostra — traga a mudança para a fonte antes de instalar.

## Skill de terceiros

**Licença antes de conteúdo**: sem arquivo de licença = todos os direitos reservados; licenças não comerciais são incompatíveis com operação paga. Repositório bem-formado e inteiro útil → plugin; só parte útil, sobreposição de gatilho ou credencial embutida → cópia seletiva com nome original. Ficha de origem com fonte, commit, licença, data, **o que ficou de fora e por quê** — evita reavaliar em seis meses. A externa adaptada para uso interno pode ser editada, desde que a licença permita; a procedência fica na ficha de origem e os arquivos de licença (`LICENSE`) permanecem. Respeite exigências de atribuição da licença: se ela exige crédito, mantenha-o. Repositório com centenas de MB de mídia não entra em acervo sincronizado em nuvem. Instalar plugin ou suíte é dependência: audite hooks e instalador antes.

## Criar um agente

Frontmatter com `name`, `description` (quando acionar e quando não), **`tools` explícito** (menor privilégio), `model` opcional. Corpo em segunda pessoa: fontes de verdade, passos, limites, critério de parada, formato exato da entrega. Ação externa nunca é do agente. Espelho para o runtime que lê outro formato.

## Auditoria periódica do conjunto

Descrição com gatilho e antigatilho · nenhum caminho absoluto · nenhuma credencial · nenhum nome de empresa ou pessoa no corpo de skill portável · específico em `references/` · estado (`firme`/`prova`) com data de revisão · skill órfã (0 citações) é candidata a aposentar · plugins na última versão · verificador limpo.

## Evidência para código produzido com IA

Classifique a mudança antes de aceitar o diff: ajuste de comportamento, refatoração ou operação sensível. Declare o contrato observável e o limite do escopo. Revise o diff completo, inclusive dependências, permissões e tratamento de erros; encaminhe mudança sensível ao responsável e não use credenciais ou dados reais como entrada de teste. Para regressão, execute a mesma asserção com e sem a correção (ou com falha controlada em cópia descartável): a versão defeituosa precisa falhar pela razão esperada e a íntegra passar. Para refatoração, compare o comportamento antes e depois. Registre comandos, versões, evidências e o que não rodou; teste que não falhou no caso errado não prova a correção.

## Compatibilidade de integrações

Antes de firmar uma integração executável, registre em referência própria: fornecedor e fonte oficial, data de validação, versão ou identificador, esquema e campos obrigatórios, limites, exemplo mínimo sem segredo, resultado esperado e prova obtida. Distinga validação de esquema, simulação e execução real. Preço e saldo exigem consulta atual antes de gasto; não promova valores de tutorial a configuração.

Mudança de versão exige revalidar o exemplo mínimo e os consumidores afetados. Teste pago ou envio de mídia só ocorre dentro da autorização existente. Falha de acesso é inconclusiva; sucesso de sintaxe não comprova compatibilidade. Preserve a externa e faça adaptação na própria. O verificador estrutural não substitui esse teste.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| campos de contexto; o mínimo de fonte única, instalador e verificador; fluxo de manutenção; máquina nova; formatos por assistente; recuperação | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Saber qual skill cobre um tema | [`roteador-de-skills`](../roteador-de-skills/SKILL.md) |
| Onde um arquivo novo mora | [`organizacao-do-acervo`](../organizacao-do-acervo/SKILL.md) |
| Propor mudança em skill a partir do trabalho | [`negocio-loop`](../negocio-loop/SKILL.md) |
| Skill que roda sozinha (loop, agendamento) | [`engenharia-de-loop`](../engenharia-de-loop/SKILL.md) |
| Avaliar IA que a skill orquestra | [`ia-aplicada`](../ia-aplicada/SKILL.md) |

## Checklist de saída

`name` = pasta · description com gatilhos e antigatilho · sem caminho absoluto de usuário · sem credencial · sem empresa/pessoa no corpo (skill portável) · específico em `references/` · instalador rodado, verificador limpo · catálogo e estado atualizados · relato honesto do que ficou pendente.

Skill ou agente da suíte não instalado? Siga o método desta skill e diga ao usuário qual apoio ficou de fora.
