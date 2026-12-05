# Interface — sintese-de-pesquisa

**Quando entra:** Lê um volume grande de material qualitativo de uma vez — entrevistas, transcrições, comentários, mensagens, respostas de formulário, tickets, notas de call — e devolve os temas com a fonte exata de cada afirmação (arquivo + trecho), a frequência, as contradições entre fontes e o que o material não responde. Use para "sintetiza esses comentários", "lê essas entrevistas", "o que sai desses tickets", "acha padrões nesse material", "agrupa esses feedbacks". NÃO use para nota de sentimento, roteiro de entrevista de discovery (`pesquisa-com-cliente`), coletar voz do cliente fora do material dado (`customer-research`), consultar acervo (`acervo-do-curso`) nem número em BI (`dados-e-metricas`).

**Recebe:** corpus, pergunta, critérios e fontes

**Entrega:** temas, contradições e conclusões rastreáveis ao material

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter síntese de mercado com método, fontes e lacunas → pesquisa-de-mercado** (`propria:pesquisa-de-mercado`). Entregue: temas, contradições e conclusões rastreáveis ao material; decisões, fontes, restrições e pendências preservadas. Localização: `../pesquisa-de-mercado/SKILL.md`.
- **Se for preciso avaliar inferência ou causalidade → pensamento-critico** (`propria:pensamento-critico`). Entregue: temas, contradições e conclusões rastreáveis ao material; decisões, fontes, restrições e pendências preservadas. Localização: `../pensamento-critico/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Manter fonte por afirmação, data, método e limitações; ausência em um acervo não prova inexistência.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
