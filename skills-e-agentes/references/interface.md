# Interface — skills-e-agentes

**Quando entra:** Criar, adaptar, instalar, verificar e replicar skills e agentes: fonte de verdade única, instalador que replica em cada runtime, verificador de saúde, catálogo medido, registro de externas com licença, formato de agente e skill agnóstica + `references/`, nunca caminho absoluto. Use para "cria uma skill", "transforma isso em skill", "atualiza a skill X", "a skill não dispara", "novo agente", "replica em outra máquina", "baixa essa skill do GitHub", "audita as skills". NÃO use para só executar uma skill, para o criador de skills nativo do assistente nem para só rodar o verificador (agente auditor).

**Recebe:** tarefa repetida ou falha, skill existente e ambiente

**Entrega:** skill ou agente coerente com as fontes, interfaces e instalação

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Aprendizados e memória** — `../roteador-de-skills/references/interfaces/aprendizado.md`. Quando uma descoberta puder alterar memória, documentação ou skill.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter rota mínima com responsabilidades e passagens definidas → roteador-de-skills** (`propria:roteador-de-skills`). Entregue: skill ou agente coerente com as fontes, interfaces e instalação; decisões, fontes, restrições e pendências preservadas. Localização: `../roteador-de-skills/SKILL.md`.
- **Se surgir aprendizado durável do negócio → negocio-loop** (`propria:negocio-loop`). Entregue: skill ou agente coerente com as fontes, interfaces e instalação; decisões, fontes, restrições e pendências preservadas. Localização: `../negocio-loop/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir nome, descrição, referências, fronteiras, idempotência da geração e cenários de uso; preservar originais de terceiros.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
