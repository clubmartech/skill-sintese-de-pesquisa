# sintese-de-pesquisa

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Lê um volume grande de material qualitativo de uma vez — entrevistas, transcrições, comentários, mensagens, respostas de formulário, tickets, notas de call — e devolve os temas com a fonte exata de cada afirmação (arquivo + trecho), a frequência, as contradições entre fontes e o que o material não responde.

**Quando usar.** Use para "sintetiza esses comentários", "lê essas entrevistas", "o que sai desses tickets", "acha padrões nesse material", "agrupa esses feedbacks".

**Quando não usar.** NÃO use para nota de sentimento, roteiro de entrevista de discovery (`pesquisa-com-cliente`), coletar voz do cliente fora do material dado (`customer-research`), consultar acervo (`acervo-do-curso`) nem número em BI (`dados-e-metricas`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Reúna as fontes (transcrições, feeds, relatórios) e diga a pergunta a responder.
2. Peça a síntese; a skill registra o estado de cada fonte (completa, parcial, falhou).
3. Leia primeiro as seções de lacunas e contradições: dão a credibilidade.
4. Fonte que não abriu aparece como impedimento, nunca como 'nada encontrado'.

## Exemplo

**Pedido ao agente:**

> Aqui estão 12 transcrições de entrevistas com clientes de uma rede de academias. Sintetiza por que cancelam.

**O que você recebe:**

Achados por tema com a frase numerada de cada transcrição.
Quantas entrevistas sustentam cada achado e o que ficou sem resposta.
Contradições entre entrevistas, estado da fonte (12 de 12 lidas por inteiro) e próximos passos de checagem.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  estado-da-fonte.md
  interface.md
  leitura-por-plataforma.md
  onde-o-material-costuma-estar.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `publico.principal` | quem compra/usa, em uma frase |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `pesquisa.material_qualitativo` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.cobertura_do_material` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.vias_de_leitura` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.destino_do_material_novo` | ver `references/contexto-do-projeto.md` da skill |
| `pesquisa.fatos_ja_consolidados` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-sintese-de-pesquisa
cd skill-sintese-de-pesquisa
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
2. O agente deve carregar a skill `sintese-de-pesquisa` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`acervo-do-curso`](https://github.com/clubmartech/skill-acervo-do-curso)
- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
