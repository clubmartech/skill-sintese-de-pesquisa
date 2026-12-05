# Contexto do projeto — campos usados por `sintese-de-pesquisa`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. Não grave credencial, chave de API nem dado pessoal aqui.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.idioma` | idioma das transcrições e das citações (não traduza a citação literal) | pt-PT, es-MX | recomendado |
| `mercado.jurisdicao_privacidade` | regra para anonimizar e guardar dado pessoal do material | GDPR; LGPD | recomendado |
| `publico.principal` | contra quem comparar o que o material diz (voz de cliente × fala de quem ensina) | "donos de pequenas lojas" | recomendado |
| `canais.ativos` | de onde pode vir material (comentários, DMs, tickets, e-mails) | blog, Instagram, suporte | opcional |
| `operacao.regras_do_projeto` | guardrails de leitura, login e envio | `regras.md` | opcional |
| `pesquisa.material_qualitativo` | mapa do que existe e onde: transcrições, formulários, comentários, tickets, relatórios, estudos de terceiros | tabela abaixo | **sim** |
| `pesquisa.cobertura_do_material` | o que o material cobre e o que não cobre (camadas, período, arquivos truncados) | "só a camada conceitual está gravada" | recomendado |
| `pesquisa.vias_de_leitura` | ferramentas disponíveis e testadas para ler cada plataforma, com data do teste | `yt-dlp` ok em 2026-12-03 | opcional |
| `pesquisa.destino_do_material_novo` | onde salvar entrevista ou export novo | `pesquisa/material/` | recomendado |
| `pesquisa.fatos_ja_consolidados` | onde estão as decisões e fatos já registrados (contradição com o material vai na síntese) | `contexto/decisoes.md` | opcional |

## Sem o campo

- Sem `pesquisa.material_qualitativo`: pergunte onde está o material **antes** de concluir que ele não existe; liste o que encontrar e confirme.
- Sem `pesquisa.cobertura_do_material`: declare em "Material lido" qual camada e qual período o material cobre; **ausência de um termo não prova que o assunto não é tratado**.
- Sem `pesquisa.destino_do_material_novo`: peça o destino; sem resposta, entregue na conversa e proponha um lugar.
- Comentários, mensagens e tickets não mapeados: `[PENDENTE DE CONFIRMAÇÃO]`, perguntar onde estão.

## Mapa do material (preencha)

| Material | Onde | Cuidado conhecido |
| --- | --- | --- |
| Transcrições de aula, call ou entrevista (por arquivo) | | arquivo corrido em uma linha: cite por frase numerada ou minuto do `.vtt`. Reconhecimento automático erra nome próprio e termo técnico: anote os erros conhecidos e **não cite nome a partir da transcrição sem conferir** |
| Qualidade das transcrições | | se a retranscrição já foi feita, leia o relatório antes de propor outra |
| Arquivos truncados ou curtos | | não conclua "o material não fala disso" a partir deles |
| Camada coberta | | se só uma camada está registrada (por exemplo conceitual, sem a prática), toda lacuna vale só para ela |
| Respostas de formulário | | dado pessoal: exporte só os campos de texto livre, anonimize, conte sem expor nomes |
| Fatos já consolidados do negócio | | contradição entre o material e uma decisão registrada vai na síntese; corrigir o registro é outro trabalho |
| Estudos de terceiros | | cite autor e ano |
| Comentários, mensagens, tickets | | mapear antes de concluir que não existem |

**Fala de quem ensina não é voz de cliente.** Material de aula mostra o que a fala promete e afirma sobre o público; para saber o que o público sente, falta voz de cliente. Declare isso na seção de lacunas.

## Vias de leitura (teste e date)

Ferramentas do projeto para as vias de [`leitura-por-plataforma.md`](leitura-por-plataforma.md). Teste de novo antes de afirmar que uma via quebrou; registre data e versão.

| Via | Estado (data) | Cuidado |
| --- | --- | --- |
| Legenda do YouTube (`yt-dlp`) | | peça só a faixa original (`--sub-langs en` ou o idioma do vídeo); **nunca curinga** de idiomas: pode levar 429 na primeira faixa traduzida |
| Transcrição local (Whisper ou equivalente) | | roda na máquina, nada sai dela; a primeira execução carrega um modelo grande |
| Raspagem (Firecrawl ou similar) | | não use opção de proxy furtivo (`stealth`) que a ferramenta ofereça: é contorno de bloqueio |
| Reddit sem login | costuma falhar (JSON público 403, RSS 404, redirecionamentos, raspador bloqueado) | só a API oficial com app registrado resolve; **a pessoa cria o app e guarda a credencial no gerenciador de segredos**; sem isso, marque a fonte `falhou`, não "ninguém fala disso" |
| Comentários do YouTube | | exigem chave da API de dados do YouTube, guardada pela pessoa no gerenciador de segredos |
| GitHub (`gh`) | | só repositórios e contas autorizados |
| Menções às marcas próprias | | ferramenta de escuta social, só para contas e marcas cadastradas nela |

## Registro do primeiro uso (exemplo de lição a procurar)

Uma síntese de aulas introdutórias pode mostrar a fala convidando o iniciante enquanto a marca diz que o público "já bateu no teto", e prometendo uma parte prática que ainda não foi gravada. Material de aula serve para achar o que a fala **promete**; procure o equivalente no seu material.
