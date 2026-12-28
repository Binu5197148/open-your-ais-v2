# 5 Week Skills, ledger

Uma linha por peca publicada. Sem este arquivo preenchido, a edicao seguinte nao pode ser
escrita: as travas da secao 4.4 de `internal/formato-5-week-skills.md` sao todas por janela
deslizante e nao tem como serem conferidas de cabeca.

Criado em 2026-08-22 com tres linhas semente. **Fechado com dados reais em 2026-08-24**, depois
de abrir a lista de posts publicados do Blotato e a URL do artigo em producao. As linhas semente
tinham data planejada e contagem estimada nos dois posts. As duas coisas estavam erradas e foram
substituidas. Detalhe nas notas.

Formato da linha, igual ao da secao 5 da especificacao:

```
| ed | canal | data | A? | F? | P? | chars | link? | vicios usados |
```

Legenda das colunas: `A` e a abertura do artigo (tabela 4.1), `F` o fecho do artigo (4.2), `P` o
formato do post (4.3). `chars` e contagem real do texto final, com a URL ja no lugar do
placeholder, nunca estimativa. `vicios usados` lista os itens da tabela 3.1 que a peca gastou.

---

## Linhas

```
| 01 | artigo   | 2026-08-22 | A2 | F2 | -   | -     | 1 axenworks | nenhum |
| 01 | linkedin | 2026-08-22 | -  | -  | P4  | 1450  | sim         | nenhum |
| 01 | x        | 2026-08-22 | -  | -  | P11 | 718   | sim         | nenhum |
| 02 | artigo   | 2026-08-31 | A10| F4 | -   | -     | 0 axenworks | nenhum |
| 03 | artigo   | 2026-09-07 | A9 | F1 | -   | -     | 1 axenworks | nenhum |
| 04 | artigo   | 2026-09-17 | A3 | F3 | -   | -     | 1 axenworks | nenhum |
| 05 | artigo   | 2026-09-21 | A4 | F4 | -   | -     | 1 axenworks | nao X mas Y (1x, fecho) |
```

Pecas da edicao 4 escritas e travadas em `internal/posts-edicao-04.md`, esperando
o OK dele. Linhas previstas, com contagem a fazer no texto que de fato subir:

```
| 04 | linkedin | AAAA-MM-DD | -  | -  | P3  | 476   | NAO         | nenhum |
| 04 | x        | AAAA-MM-DD | -  | -  | P8  | 442   | sim         | nenhum |
```

Pecas da edicao 2 ainda nao publicadas, escritas e travadas em
`internal/posts-edicao-02.md`, esperando o OK dele. Nao entram na tabela acima ate irem ao ar.
Quando forem, as linhas sao estas, com a data real no lugar da planejada:

```
| 02 | linkedin | AAAA-MM-DD | -  | -  | P2  | 245   | sim         | nenhum |
| 02 | x        | AAAA-MM-DD | -  | -  | P6  | 694   | sim         | nenhum |
| 02 | x        | 2026-09-11 | -  | -  | P6  | 694   | sim         | nenhum | PUBLICADO, conferido 21/09
| 03 | linkedin | AAAA-MM-DD | -  | -  | P7  | 1426  | sim         | segmentacao do leitor | BLOQUEADO
```

**Atualizado em 2026-09-08.** Ele aprovou a fila neste dia. O que de fato
aconteceu, e o ledger so registra o que aconteceu:

```
| 03 | x        | 2026-09-08 | -  | -  | P9  | 178   | NAO         | nenhum |
```

Publicado as 12h47 UTC, URL confirmada 200:
https://x.com/ulissesbalbino/status/2097305943562236369

O post de X da edicao 2 ficou agendado para 2026-09-11 as 17h00 UTC, com 694
caracteres depois da acentuacao e do desdobramento das linhas (o arquivo dizia
707 porque contava a versao sem acento e com quebra rigida). Entra na tabela
quando sair.

**Os dois posts de LinkedIn das edicoes 2 e 3 nao sairam.** A conta 13743 esta
com a conexao expirada no Blotato e recusou tanto publicacao imediata quanto
agendamento, testado duas vezes em 08/09. Nao e problema de texto. Estado
completo da fila, com os textos finais, em `internal/FILA-POSTS-08-09.md`.

Consequencia para as travas, e ela e chata: a **trava 5 continua devendo o post
de LinkedIn sem link**, e agora com uma edicao a menos de folga. O X pagou a
dele hoje. A **trava 4 do X esta paga** com os 178 caracteres.

As duas linhas da edicao 3 estao em `internal/posts-edicao-03.md`, tambem
esperando o OK dele. Contagem feita no texto final: o LinkedIn leva a URL real
dentro dos 1.426 caracteres, o X nao leva link nenhum.

Notas da edicao 1, escritas em 2026-08-24 com as pecas ja no ar:

- **As tres pecas sairam no mesmo dia, 22/08, e nao no calendario planejado.** O artigo tem
  `pubDate: 2026-08-22`. O post de LinkedIn foi publicado as 22h52m18s UTC e o de X as 22h52m38s
  UTC do mesmo dia. Lido na lista de posts publicados do Blotato as 23h10 UTC de 2026-08-24.
- **Vinte segundos de intervalo entre os dois posts.** A secao 1 da especificacao pede LinkedIn na
  segunda e X na terca, e o arquivo `internal/posts-edicao-01.md` explica o porque: quem segue os
  dois canais nao deve receber a mesma coisa duas vezes. Isso nao foi cumprido. A trava 3 da
  secao 4.4 foi cumprida (formatos e assuntos diferentes), a separacao de dia nao foi.
- **Contagem de caracteres corrigida.** As linhas semente diziam 1.445 e 713. O erro estava numa
  premissa: a semente assumia uma URL final de 81 caracteres. A URL real tem 86. Os numeros
  certos, contados no texto exato que subiu, sao **1.450** e **718**. Travessao longo, meia risca
  e hashtag: zero nos dois, conferido no texto publicado.
- O X publicou o BLOCO 2 inteiro, de 718 caracteres, e nao a versao 2B de 280. Nao houve resposta
  encadeada. A leitura da trava 4 usa 718.
- O artigo leva um unico link para axenworks.com, dentro da ficha 1, conforme a secao 6.
  Nem o LinkedIn nem o X levam esse link. Conferido no texto dos dois.
- Ressalva de contagem para a trava 6: o post de LinkedIn contem "Honestly?" e "Let's be honest",
  entre aspas, como nome dos gatilhos do padrao 33 da humanizer. E citacao da ferramenta, nao uso
  do tique, mas a trava conta ocorrencia e nao intencao. Vale como gasto.
- **O artigo recebeu correcao publica em 2026-08-24**, com `updatedDate` e nota de correcao no
  fim. Ver a secao seguinte, porque isso muda a abertura obrigatoria da edicao 2.

---

## O erro da edicao 1, corrigido em publico em 2026-08-24

O artigo e o post de LinkedIn afirmavam: *"oito posts seguidos, em julho"*. A conta foi feita em
24/08, arquivo por arquivo, sobre a lista de posts publicados do Blotato. Deu outra coisa:

- **19 posts** carregam "Minha reacao honesta", nao oito.
- A maior sequencia ininterrupta e de **12 posts**, de 25/07 a 03/08.
- A serie vai de **25 de julho a 12 de agosto**, e nao cabe dentro de julho.
- O postmortem interno tambem estava errado, com uma terceira resposta: "8 posts consecutivos,
  6 a 14 de agosto".

Apuracao completa, com metodo e limites, em `internal/pesquisa/humanizer-auditoria-corpus.md`.
Corpus em `internal/pesquisa/corpus-linkedin-formula/`, 38 arquivos.

---

## Notas da edicao 2, escritas em 2026-08-31

- **O artigo saiu no dia certo**, 31/08, e nao no mesmo dia do anterior como aconteceu na
  edicao 1. URL confirmada em producao com HTTP 200 as 12h26 UTC.
- **Abertura A10, obrigatoria**, e ela pagou a divida em publico: a edicao 1 prometeu contar
  quantos dos 35 padroes da humanizer aparecem no corpus de julho, e a conta entrou no primeiro
  bloco do artigo. Quinze de 35, com o limite do metodo declarado antes do numero.
- **Nenhum link para axenworks nesta edicao, e isso foi decisao, nao esquecimento.** Nenhuma das
  cinco skills cria a pergunta que uma das calculadoras responde. A unica que chegou perto foi a
  OpenMontage, e o encaixe seria o mesmo `prores-file-size-calculator` com a mesma frase da
  edicao 1, duas edicoes seguidas. A secao 6 da especificacao diz que zero e um numero valido e
  que forcar uma vez e o comeco de virar propaganda. Ficou zero.
- **Nenhum vicio da tabela 3.1 foi gasto.** Os nove tetos continuam inteiros depois de duas
  edicoes.
- Snapshot unico do artigo: 2026-08-31, entre 12h17 e 12h22 UTC, `gh` CLI autenticado e `curl`.
- Tom das cinco pegadinhas, para a trava 8: licenca (OpenMontage), contradicao interna entre
  duas secoes do mesmo README (book-to-skill), risco de conta e de sigilo do cliente
  (last30days), limite de capacidade declarado (Archify) e default permissivo mais aritmetica de
  custo (dublagem). Cinco tons diferentes, nenhum repetido.

---

## Decisao pendente da edicao 1, resolvida

A edicao 1 deixou uma pergunta em aberto: se o padrao 27 da humanizer, "pretending to reveal a
deeper truth", entra na tabela 3.1 com teto proprio. **Entra.** Foi o padrao mais denso do corpus
de julho, mais denso que o 33, que era o unico que ele tinha percebido sozinho, e nenhuma das
cinco travas escritas em julho o nomeava. Uma formula com seis elementos vigiada por cinco travas
volta pelo elemento que ninguem contou. Linha acrescentada a secao 3.1 da especificacao em
2026-08-31, com teto de 1 a cada 5 posts.

---

## Notas da edicao 3, escritas em 2026-09-07

- **O artigo saiu no dia certo**, 07/09, o terceiro do calendario da secao 1.
  URL confirmada em producao com HTTP 200 as 15h21 UTC, no segundo teste
  (o primeiro, as 15h21m13s, ainda deu 404 porque o deploy nao tinha terminado).
- **Abertura A9, a entrada fria, e ela estava vencendo.** A especificacao pede
  A9 pelo menos uma vez a cada 6 edicoes e ela nao tinha aparecido. Sai agora,
  na 3, com tres linhas antes do bloco "Como eu checei". Fecho F1, a duvida que
  ficou, sobre o exportador de video do Pixel2Motion.
- **Um link para axenworks nesta edicao**, dentro da ficha 5, na
  `video-bitrate-calculator`. A pergunta e real e nasce da propria skill: o
  scroll-world entrega 2N-1 clipes de video que o navegador do visitante baixa
  antes do heroi se mexer, e a aritmetica de peso e a que a calculadora resolve.
  Pagina diferente da usada na edicao 1, que foi a de ProRes. A frase descreve o
  problema e nao a ferramenta, como manda a regra 4 da secao 6, e nao ha
  autobiografia de "ferramenta que eu construi" em lugar nenhum do artigo.
- **Nenhum vicio da tabela 3.1 foi gasto no artigo.** No LinkedIn foi gasto um,
  a segmentacao do leitor, que e a forma natural do formato P7. Primeiro gasto
  em tres edicoes.
- Snapshot unico do artigo: 2026-09-07, entre 15h16 e 15h17 UTC, `gh` CLI
  autenticado e `curl`. As oito URLs do artigo responderam 200 as 15h16m16s.
- **Indexacao solicitada no Search Console** as 15h27 UTC, propriedade
  `sc-domain:openyourais.com`, e confirmada: o painel passou a exibir
  "Indexacao solicitada" com o botao "Solicitar novamente" ao lado. Uma
  solicitacao gasta do limite diario da propriedade.
- Tom das cinco pegadinhas, para a trava 8: entregavel que nao existe no manual
  (Pixel2Motion), lacuna de capacidade declarada e um conjunto de caracteres que
  nao cobre o portugues (draw-your-font), procedencia e atribuicao das
  referencias visuais (mono-color), permissao desligada num agente agendado mais
  gasto sem teto (obsidian-second-brain) e peso do que o visitante baixa
  (scroll-world). Cinco tons diferentes, nenhum repetido dentro da edicao e
  nenhum repetido das edicoes 1 e 2.
- **Regra do contador, nesta edicao ela bateu tres vezes e desmentiu uma.**
  Contei o `commands/` da obsidian-second-brain: 47 arquivos markdown, igual ao
  que o README afirma em tres pontos, contra os 45 da descricao do repositorio
  no GitHub. O README esta certo e a vitrine e que envelheceu. Contei as doze
  linhas de `REFERENCES.md` da mono-color e as tres marcadas como sem origem
  preservada. E contei zero ocorrencias de `export_claude` e de `ffmpeg` no
  README da Pixel2Motion, e zero de gif, mp4, webm, video e ffmpeg no
  `SKILL.md` dela, que e a pegadinha da ficha 1 inteira.
- **A frase "Not measured" saiu de circulacao.** O ledger da edicao 2 avisou que
  ela tinha aparecido nas cinco fichas de duas edicoes seguidas e viraria formula
  se aparecesse de novo nas cinco. Nesta edicao as cinco linhas de "What it
  saves" estao escritas de cinco formas diferentes e nenhuma usa a expressao.
  O gatilho de cooldown da secao 3.1 foi evitado por um fio.

---

## Uma divergencia de arquivo, aberta e nao resolvida nesta sessao

A secao 9 da especificacao diz que a `gauntlet-loop` **nao esta** em
`public/skills/` nem na pagina `/skills`, de proposito, e que so sai na edicao 5.
Ela esta nos dois: `public/skills/gauntlet-loop.zip` existe desde 22/08 e
`src/pages/skills.astro` traz o cartao dela. O artigo da edicao 1 tambem nao diz
que ela e ininstalavel, diz que ela ainda precisa de licenca e de traducao.

Ou seja, quem esta desatualizada e a especificacao, nao o site. Nada foi mudado
nesta sessao porque a edicao 3 nao cita a gauntlet-loop em lugar nenhum e o
checklist so proibe artigo e site dizerem coisas opostas **sobre a mesma skill
na mesma semana**. Fica registrado para quem escrever a edicao 4: ou a secao 9
da especificacao e corrigida, ou a promessa da edicao 5 e revista.

---

## Leitura das travas para a edicao 4

Calculado a partir das linhas acima, em 2026-09-07. Vale para o artigo ja; para
os posts, vale so depois que os das edicoes 2 e 3 forem publicados.

- **A9** acabou de ser gasta e fica fora ate a edicao 7. **A10** fica fora ate a
  edicao 6, **A2** ate a edicao 5. A abertura da edicao 4 sai de A1, A3, A4, A5,
  A6, A7 ou A8. A obrigacao das 6 edicoes de A9 esta cumprida e zera aqui.
- **F1** acabou de ser gasto e fica fora ate a edicao 6. **F4** fica fora ate a
  edicao 5. **F2** esta liberado de novo a partir desta edicao. O fecho da
  edicao 4 sai de F2, F3, F5 ou F6. Se sair F5, gasta o teto de aforismo.
- **P7** e **P9** ficam fora ate a edicao 6, contados a partir do dia em que
  forem publicados. **P2** e **P6** ficam fora ate a edicao 5. **P4** e **P11**
  voltam a ficar livres na edicao 4. Formatos disponiveis para a 4: P1, P3, P4,
  P5, P8, P10, P11, P12.
- **Vicios da 3.1.** Um unico gasto em tres edicoes: a segmentacao do leitor, no
  LinkedIn da edicao 3, teto de 1 a cada 5 posts. Ela fica fora do LinkedIn ate
  a edicao 8 (quinto post do canal contado a partir dela). Todos os outros nove
  tetos continuam inteiros.
- **Trava 4, LinkedIn: nada devido.** 1.450 na edicao 1, 245 na 2 e 1.426 na 3,
  as duas pontas cumpridas. A janela recomeca na edicao 6.
- **Trava 4, X: paga.** 178 caracteres na edicao 3, abaixo do teto de 200, depois
  de 718 e 707. Nada devido ate a edicao 8.
- **Trava 5: metade paga.** O X da edicao 3 sai em P9, sem link nenhum, e e o
  primeiro da serie. **O LinkedIn ainda deve um post sem link**, em P3 ou P9, e
  so restam as edicoes 4 e 5. Isso agora e a divida mais urgente do ledger.
- **Trava 7.** No LinkedIn as aberturas gastas sao verbo (ed 1), sintagma nominal
  (ed 2) e sintagma preposicionado (ed 3). No X sao bloco de comando (ed 1),
  oracao declarativa (ed 2) e pergunta (ed 3). A edicao 4 precisa de uma quarta
  classe em cada canal.
- **Gatilho de cooldown da secao 3.1.** Nada estrutural apareceu em tres edicoes
  seguidas. O candidato que estava sob vigilancia, o "Not measured" nas cinco
  fichas, foi quebrado nesta edicao e sai da lista. O novo candidato a vigiar e o
  proprio bloco de contagem com `grep` dentro da pegadinha: apareceu como prova
  central na edicao 2 (OpenMontage) e na edicao 3 (Pixel2Motion). Se a edicao 4
  fechar a pegadinha principal com contagem de ocorrencias de novo, sao tres
  seguidas e entra em cooldown de cinco edicoes, mesmo sendo verdade.

---

## Como preencher depois de publicar

1. Copiar a linha para a tabela acima com a data real, nao a planejada.
2. Contar os caracteres no texto que de fato subiu, com a URL final dentro. Contar a URL, nao
   estimar: a da edicao 1 tinha 86 caracteres e a estimativa dizia 81.
3. Anotar os vicios da 3.1 que a peca gastou, mesmo os gastos entre aspas.
4. Rodar a leitura das travas de novo para a edicao seguinte, e reescrever a secao acima.
5. So entao comecar a escrever a proxima edicao.

---

## Notas da edicao 4, escritas em 2026-09-17

- **O artigo saiu tres dias depois do calendario** (planejado 14/09, publicado
  17/09, quinta). A rotina agendada rodou neste dia. URL confirmada em producao
  com HTTP 200 as 13h33m49s UTC, no primeiro teste.
- **Abertura A3, o numero que eu conferi**: o 503 do `source.unsplash.com`, nove
  requisicoes em tres rodadas entre 13h25m07s e 13h25m49s UTC. Fecho **F3**, sem
  fecho: a ultima ficha termina, vem o bloco "What I did not verify" e a linha de
  semana que vem.
- **As cinco skills**: Hallmark (web), wjs-syncing-multicam + wjs-editing-multicam
  com o motor polysync (video, automacao), Frontend Slides (documento, deck de
  tratamento), shuohao-skills (pre producao de microdrama) e world-film (acervo).
- **Um link para axenworks**, na ficha 2, pagina
  `how-many-hours-of-video-can-1tb-hold`. Pagina diferente das edicoes 1 (ProRes)
  e 3 (bitrate). A pergunta nasce da skill: o SKILL.md diz que 75 minutos de 4K
  em tres cameras sao "60+ GB" e o README do polysync, mesmo autor, diz "250+ GB".
- **Nenhum vicio da 3.1 gasto no artigo nem nos posts.**
- Snapshot unico: 2026-09-17, 13h30m22s a 13h30m40s UTC, `gh` autenticado e `curl`.
- **Indexacao solicitada no Search Console** entre 13h34 e 13h36 UTC, propriedade
  `sc-domain:openyourais.com`. O painel exibiu "Indexacao solicitada". Uma
  solicitacao gasta do limite diario.
- Tom das cinco pegadinhas, para a trava 8: dependencia externa fora do ar
  (Hallmark), modo padrao que contradiz a primeira linha, com duracao de plano
  sorteada (multicam), o que "compartilhar" significa, URL publica e PDF feito de
  prints (Frontend Slides), galeria feita com outro agente, codex, e prompt preso
  a um modelo, MiniMax H3 (shuohao), regras da casa e handoff para skill privada
  dentro do zip (world-film). Cinco tons diferentes.
- **Gatilho de cooldown do grep: evitado.** Nenhuma pegadinha principal desta
  edicao fecha com contagem de ocorrencias. As provas centrais sao um `curl` ao
  vivo, a leitura de um `default=` no codigo, dois scripts lidos e flags de CLI.
- **Candidato novo a vigiar:** a palavra "default" / "padrao" como eixo da semana.
  O dublagem da edicao 2 ja teve pegadinha de default. Se a edicao 5 fizer do
  padrao o angulo de novo, sao duas proximas e a terceira dispara o cooldown.
- **Trava 5 do LinkedIn: paga, se ele aprovar o P3 sem link.** Se ele recusar, a
  divida vai inteira para a edicao 5.

### Problema de direitos achado no acervo publicado, NAO resolvido nesta sessao

Ao escolher a skill do acervo, abri os zips de `public/skills/`:

- **`video-prompt-builder`**: existe no GitHub `sheldonivish/video-prompt-builder`,
  criado em 2026-05-16, com a mesma estrutura de quatro secoes, o mesmo
  `references/effects-breakdown-reference.txt` (Hoka, 21,2 s) e tamanhos quase
  iguais (SKILL.md 7.317 contra 7.257 bytes, referencia 7.172 contra 6.995). A
  busca de codigo por "EFFECTS DENSITY MAP" devolve 59 resultados em outros repos.
  O zip publicado diz "From the working skill library of Ulisses Balbino" e "What
  changed before release: Nothing". Nao sei quem copiou de quem; o repositorio de
  terceiro e anterior ao lancamento no site (22/08). **Decisao dele.** Nada foi
  mexido no site, que e mantido pelo Codex.
- **`roteiros-virais`**: o proprio SKILL.md diz que e baseado na metodologia "4
  blockers + 5 hooks + 7 winning story structures", sem dizer de quem. Pela regra
  da ETAPA 2, tecnica de outra pessoa exige credito no README, no SKILL.md e na
  ficha. Nao encontrei o autor nesta sessao.

### Divergencia da secao 9, ainda aberta

A secao 9 da especificacao continua dizendo que a gauntlet-loop nao esta no site.
Ela esta. Nao corrigi a especificacao nesta sessao.

---

## Leitura das travas para a edicao 5

- **Aberturas.** A3 acabou de ser gasta: fora ate a edicao 8, e nunca duas
  seguidas. A9 fora ate a 7, A10 ate a 6. **A2 volta na edicao 5.** A abertura da
  5 sai de A1, A2, A4, A5, A6, A7 ou A8.
- **Fechos.** F3 fora ate a edicao 7, F1 ate a 6. F4 e F2 livres na 5. A 5 sai de
  F2, F4, F5 ou F6.
- **Formatos de post** (contados a partir do dia em que forem publicados): P3 e P8
  fora ate a edicao 7 se sairem. P7 e P9 fora ate a 6. P2 e P6 voltam na 5.
- **Trava 4, X:** 442 nesta edicao, nada devido.
- **Trava 7:** LinkedIn gastou pergunta, X gastou numeral. A edicao 5 precisa de
  classe diferente da edicao 4 em cada canal.
- **Travas dependem dos posts das edicoes 2 a 4 irem ao ar.** O LinkedIn 13743
  estava com conexao expirada no Blotato em 08/09; nao testei de novo hoje porque
  nada foi publicado.

---

## Correcao de 2026-09-21: a conexao do LinkedIn NAO esta expirada

Lido na lista de posts publicados do Blotato em 21/09, com `blotato_list_posts`
filtrando linkedin e twitter desde 05/09. As afirmacoes de 08/09 nas secoes
acima estao superadas. O que de fato foi publicado, com URL confirmada na
resposta da API:

```
| 03 | linkedin | 2026-09-09 | -  | -  | ?   | ?     | sim | ? | PUBLICADO 13h14 UTC
| 02 | x        | 2026-09-11 | -  | -  | P6  | 694   | sim | nenhum | PUBLICADO 17h00 UTC
| 02 | linkedin | 2026-09-13 | -  | -  | ?   | ?     | sim | ? | PUBLICADO 11h30 UTC
```

- Edicao 3, LinkedIn: o post do Pixel2Motion, leva a URL de
  `5-week-skills-03-the-file-that-actually-lands`.
  https://linkedin.com/feed/update/urn:li:share:7503440652781772801
- Edicao 2, X: o post da skill de pesquisa que usa a sessao do navegador, leva a
  URL de `5-week-skills-02-the-readme-line-that-changes-the-answer`.
  https://x.com/ulissesbalbino/status/2098456539539370017
- Edicao 2, LinkedIn: o post do "direitos aparece zero vez no README", mesma URL
  da edicao 2. https://linkedin.com/feed/update/urn:li:share:7504863955899551744

**A conta 13743 publicou seis vezes entre 09/09 e 14/09.** O ultimo post de
LinkedIn e de 14/09 as 11h30 UTC, e o ultimo de X e de 13/09 as 17h00 UTC.
A recusa testada em 08/09 era real naquele dia e deixou de valer depois.
Confirmado por ele em 21/09: "ta conectado o blotato".

**Consequencia para as travas:** as colunas A, F, P, chars e vicios das tres
linhas acima ficam com `?` de proposito. Eu tenho o texto publicado e a data,
mas classificar formato contra a tabela 4.3 e contar vicios exige a leitura da
especificacao peca por peca, e inventar codigo de formato aqui estragaria a
janela deslizante inteira. Isso precisa ser fechado antes da edicao 5.

**O que eu errei, registrado para nao repetir:** no relatorio de 21/09 eu disse
que a conexao estava vencida e que isso travava a fila. Eu li esta nota de 08/09
como se fosse estado atual em vez de checar a API. A regra do Portao 2 vale para
arquivo interno tambem, nao so para ferramenta de fora.

---

## Notas da edicao 5, escritas em 2026-09-21

- **O artigo saiu no dia do calendario**, 21/09, o quinto da secao 1. URL
  confirmada em producao com HTTP 200 as 14h28m17s UTC, no segundo teste (o
  primeiro, as 14h27m52s, deu 404 porque o deploy ainda nao tinha terminado).
  https://openyourais.com/blog/5-week-skills-05-the-check-the-install-skips/
- **Abertura A4, a pergunta sem resposta**, liberada e ainda nao gasta em quatro
  edicoes: o que o numero de vulnerabilidade da NVIDIA cobre de uma skill escrita
  em portugues, sendo que a secao de limitacoes do proprio scanner diz que ele
  pode nao pegar padroes fora do ingles. Ele nao sabe, e o artigo termina sem
  saber. Fecho **F4**, a regra pratica: listar o diretorio e contar os arquivos
  depois de instalar.
- **As cinco skills**: huashu-design (web e design), reference-video-director
  (video), SkillSpector da NVIDIA (automacao e seguranca), Distilly (organizacao)
  e ugc-avatar-builder (acervo, prompt de imagem). Cinco tipos diferentes, e a do
  acervo fecha a edicao como manda a secao 7.
- **Um link para axenworks**, na ficha 2, pagina `hours-per-card`. Quarta pagina
  diferente em cinco edicoes, depois de ProRes (1), bitrate (3) e 1tb-hold (4). A
  pergunta nasce da skill: antes de rodar o FFmpeg, ela copia o arquivo de origem
  inteiro para um diretorio de staging, com teto de 8 GiB e quatro horas, entao a
  pergunta real e quanto pesa uma hora do seu formato. Nenhuma autobiografia de
  "ferramenta que eu construi" no artigo.
- **Um vicio da 3.1 gasto no artigo**, e esta registrado: a construcao "nao X,
  X" do padrao 9, uma vez, no fecho ("voce nao instalou a skill, instalou o
  indice dela"). Teto de 1 a cada 5, e era o primeiro gasto do artigo em cinco
  edicoes. Nenhum vicio nos dois posts.
- Snapshot unico: 2026-09-21, de 13h02m56s a 14h22m13s UTC, `gh` autenticado e
  `curl`. As nove URLs testadas responderam 200 as 14h21m55s, sem excecao nesta
  semana.
- **Indexacao solicitada no Search Console** as 14h31 UTC, propriedade
  `sc-domain:openyourais.com`, pelo Chrome logado. O painel confirmou
  "Indexacao solicitada". Uma solicitacao gasta do limite diario.
- Tom das cinco pegadinhas, para a trava 8: instalacao que chega incompleta sem
  dar erro, por bug de versao do instalador (huashu-design), o que fica no disco,
  uma copia inteira do material de origem mais o diretorio orfao depois de um
  crash (reference-video-director), o ponto cego do proprio verificador, idioma
  fora do ingles, mais o envio do conteudo dos arquivos no modo padrao
  (SkillSpector), a fonte que depende de admin de outra pessoa e de uma janela de
  90 dias de retencao (Distilly) e a ausencia total de qualquer orientacao de
  rotulagem numa skill desenhada para nao parecer IA (ugc-avatar-builder). Cinco
  tons diferentes, e nenhum repetido das edicoes 1 a 4.
- **Regra do contador, duas vezes.** Bateu na SkillSpector: o README promete 71
  padroes em 17 categorias, contei 17 cabecalhos exatos e 72 linhas de tabela,
  com a unica diferenca na categoria escrita como "9+" que lista 8. Nao bateu na
  huashu-design: o README diz 99 recipes, scripts e assets referenciados nos
  quatro subdiretorios, e tres contagens deram 181 arquivos na arvore, 64 caminhos
  distintos citados no SKILL.md, 58 deles existindo mesmo, e 138 mencoes brutas.
  Nenhuma e 99 e o README nao define a unidade. O metodo foi publicado, nao a
  acusacao.
- **Gatilho de cooldown do grep: evitado de novo.** A contagem de ocorrencias
  aparece uma vez, na ficha 5, e nao e a pegadinha principal de nenhuma das
  cinco. As provas centrais sao um bloco citado do README, uma secao de nota de
  dados locais, uma secao de limitacoes e uma celula de tabela.
- **Candidato a vigiar que sai da lista:** "default" / "padrao" como eixo da
  semana. A edicao 5 nao fez do padrao o angulo, entao a sequencia parou em uma.
- **Candidato novo a vigiar:** o verbo "check" como palavra-eixo do titulo e do
  fecho. Apareceu no titulo da edicao 3 ("check this file") e agora no da 5
  ("the check the install command skips"). Se a edicao 6 puser check no titulo de
  novo, sao tres e entra em cooldown de cinco edicoes.

### Travas dos posts, e uma divida paga

Os posts das edicoes 2, 3 e 4 continuam sem sair, entao os cooldowns de formato
que contam a partir da publicacao nao correram. No LinkedIn, o unico post
publicado da serie continua sendo o da edicao 1, em P4, com link.

```
| 05 | linkedin | AAAA-MM-DD | -  | -  | P9  | 1397  | NAO         | nenhum |
| 05 | x        | AAAA-MM-DD | -  | -  | P10 | 518   | sim         | nenhum |
```

- **Trava 5, paga no LinkedIn.** Era a divida mais urgente do ledger e so restava
  esta edicao. O post de LinkedIn da 5 sai em P9, sem link nenhum. Se ele quiser
  trafego, o lugar do link e o primeiro comentario, que o formato permite.
- **Trava 3 cumprida.** P9 num canal e P10 no outro, e assuntos de entrada
  diferentes: o numero da NVIDIA e o ponto cego de idioma no LinkedIn, o habito de
  conferir o diretorio depois de instalar no X.
- **Trava 7 cumprida.** LinkedIn: verbo (1), sintagma nominal (2), sintagma
  preposicionado (3), pergunta (4), numeral (5). X: bloco de comando (1), oracao
  declarativa (2), pergunta (3), numeral (4), imperativo (5).
- **Trava 4.** Nada devido nos dois canais. Os 1.397 do LinkedIn ficam acima do
  piso de 1.200 e os 518 do X nao precisam de nada nesta janela.
- Textos completos em `internal/posts-edicao-05.md`.

### Divergencia da secao 9, ainda aberta na terceira edicao seguida

A secao 9 da especificacao continua dizendo que a gauntlet-loop nao esta em
`public/skills/` nem na pagina `/skills`. Ela esta nos dois, e esta desde 22/08.
Registrado na edicao 3, repetido na 4, nao corrigido aqui tambem, porque a
edicao 5 nao cita a gauntlet-loop e o site e mantido pelo Codex desde 11/09.
Quem escrever a edicao 6 corrige a especificacao ou o assunto some do registro.

### Problema de direitos do acervo, ainda aberto

As duas pendencias abertas pela edicao 4 continuam de pe e por isso nenhuma das
duas skills foi considerada para a ficha do acervo desta semana:
`video-prompt-builder`, pela existencia de um repositorio de terceiro anterior ao
lancamento com a mesma estrutura, e `roteiros-virais`, pela metodologia de autor
nao identificado. Decisao dele.

### O que ficou sem verificar nesta edicao

- Nenhuma das quatro skills do GitHub foi instalada ou executada.
- O check da humanizer da secao 3.3 nao foi rodado. A copia local continua na
  2.5.1, que e a versao que nao pega quatro dos vicios da tabela, e atualizar a
  pasta de skills da maquina dele nao cabe numa rotina agendada sem ele por
  perto. Conferencia feita a mao contra a tabela 3.1, com um gasto registrado.
- Os zips de `public/skills/` foram varridos por travessao e meia risca, os doze,
  resultado zero em todos. Nenhum zip foi alterado nesta sessao.

---

## Leitura das travas para a edicao 6

- **Aberturas.** A4 acabou de ser gasta: fora ate a edicao 9. A3 fora ate a 8, A9
  ate a 7, A10 ate a 6, e A2 continua livre porque voltou na 5 e nao foi usada. A
  abertura da 6 sai de A1, A2, A5, A6, A7 ou A8.
- **Fechos.** F4 acabou de ser gasto: fora ate a edicao 8. F3 fora ate a 7, F1 ate
  a 6. O fecho da 6 sai de F1, F2, F5 ou F6. Se sair F5, gasta o teto de aforismo.
- **Formatos de post.** Contados a partir do dia em que cada um for publicado. Se
  os da edicao 5 sairem: P9 e P10 fora ate a edicao 8, P3 e P8 da edicao 4 fora
  ate a 7, P7 fora ate a 6. Livres para a 6: P1, P2, P4, P5, P6, P11, P12.
- **Trava 5 zerada.** O LinkedIn pagou o post sem link na edicao 5 e o X pagou o
  dele na 3. A janela recomeca, e a proxima cobranca cai na edicao 10.
- **Trava 4.** Janela nova a partir da edicao 6 nos dois canais. Faltam de novo um
  LinkedIn abaixo de 400 e um X abaixo de 200 dentro das cinco proximas.
- **Trava 7.** A edicao 6 precisa de uma classe gramatical de abertura diferente de
  numeral no LinkedIn e diferente de imperativo no X.
- **Vicios da 3.1.** Dois gastos em cinco edicoes: a segmentacao do leitor, no
  LinkedIn da edicao 3, fora daquele canal ate a edicao 8, e o "nao X, X" do
  padrao 9, no artigo da edicao 5, fora ate a edicao 10. Os outros oito tetos
  continuam inteiros.
- **Cooldown em vigilancia.** O verbo "check" no titulo, duas edicoes de cinco.
  Terceira dispara.

---

## Notas da edicao 6, escritas em 2026-09-28

```
| 06 | artigo   | 2026-09-28 | A7 | F1 | -   | -     | 1 axenworks | nenhum |
| 06 | linkedin | AAAA-MM-DD | -  | -  | P6  | 1123  | sim         | nenhum |
| 06 | x        | AAAA-MM-DD | -  | -  | P2  | 245   | sim         | nenhum |
```

- **O artigo NAO foi para a main.** Desde 27/09 a regra dele e: branch, PR, revisao do
  GPT/Codex, merge. A tarefa agendada ainda manda "commit e push para main"; segui a regra
  mais nova. Branch `5ws-edicao-06`. A data da linha acima e a do `pubDate`; se o merge
  sair em outro dia, corrigir aqui e no frontmatter. Sem merge nao ha URL 200, entao a
  indexacao no Search Console NAO foi pedida nesta sessao.
- **Abertura A7, o corte**: Rope, de Hitchcock, e os cortes escondidos, ligados a onetake,
  a skill que ficou de fora pela licenca PolyForm Noncommercial. Fecho **F1**, a duvida que
  ficou: onde termina pegar o clima de uma referencia e comeca pegar o trabalho.
- **As cinco skills**: docx-cli (documento), design-dna (web e design), ComfyUI-Agent-Kit
  (automacao e video), notebooklm-py (organizacao e pesquisa) e seedance-lab-starter
  (acervo, video). A do acervo fecha a edicao.
- **Um link para axenworks**, na ficha 3, pagina `prores-file-size-calculator`. A pergunta
  nasce da skill: o kit escreve ProRes pelos nos OCIO. A mesma pagina saiu na edicao 1,
  cinco edicoes atras; as outras quatro paginas ja usadas foram evitadas.
- **Nenhum vicio da 3.1 gasto.** Duas frases que repetiam a edicao 5 foram reescritas antes
  de publicar ("a permission in a sentence, not a licence in a folder" e "a photograph, not a
  fact"): as duas estavam virando fecho fixo de ficha e de bloco 5.
- Snapshot unico: 2026-09-28, 12h57 a 13h05m17s UTC, `gh` autenticado. Oito URLs testadas
  com `curl` as 13h05m20s, todas 200.
- Tom das cinco pegadinhas, para a trava 8: sobrescreve no lugar sem desfazer, e le as
  alteracoes pendentes como aceitas (docx-cli); baixa o asset real do site de referencia
  (design-dna); peso de modelo nao comercial recomendado pela regra geral sem o aviso
  (ComfyUI-Agent-Kit); credencial da conta inteira recomendada antes do aviso (notebooklm-py);
  exemplo que nao e geracao registrada e escopo so de plano mudo (seedance-lab-starter).
  Cinco tons diferentes.
- **Titulo trocado antes de publicar.** O primeiro era "the Permission Nobody Asks For", que
  encosta no padrao 27 (prometer o bastidor de algo que esta a vista nos arquivos). Saiu
  "What They Take for Granted". Sem "check" no titulo: o cooldown vigiado da edicao 5 nao
  disparou.
- **Descartadas**: onetake (PolyForm Noncommercial, proibe uso comercial),
  PleasePrompto/notebooklm-skill (arquivado em setembro de 2026), e tres skills do acervo por
  duvida de direitos (abaixo).

### Acervo: tres skills fora por duvida de direitos

`vox-skill`, `vox-motion-graphics` e `nanobanana-prompt-builder` nao foram consideradas para a
ficha do acervo desta semana. As tres tem pergunta de credito ou de procedencia em aberto. O
detalhe foi para o relatorio da sessao de 28/09, direto para ele, e nao para este arquivo,
porque este repositorio e publico. Decisao dele. Nada foi mexido no site nem nos zips.
A ficha do acervo e a `seedance-lab-starter`, que o README assina como dele.

### Divergencia da secao 9, fechada

Corrigida na especificacao nesta sessao, com nota de data.

---

## Leitura das travas para a edicao 7

- **Aberturas.** A7 acabou de ser gasta: fora ate a edicao 11. A4 fora ate a 10, A3 ate a 9.
  **A9 e obrigatoria ate a edicao 9** (ultima na 3, regra de uma a cada 6). A10 e A2 livres.
  A abertura da 7 sai de A1, A2, A5, A6, A8, A9 ou A10.
- **Fechos.** F1 acabou de ser gasto: fora ate a 9. F4 fora ate a 8. F3 volta na 7.
  O fecho da 7 sai de F2, F3, F5 ou F6.
- **Formatos de post.** Se os da 6 sairem: P6 e P2 fora ate a 9. P9 e P10 fora ate a 8.
  Livres para a 7: P1, P4, P5, P11, P12 (P3, P7 e P8 dependem de a edicao 4 ter saido; conferir
  no Blotato antes).
- **Trava 4.** X ainda deve um post abaixo de 200 caracteres nesta janela (edicoes 6 a 10).
  LinkedIn deve um abaixo de 400 e um acima de 1.200.
- **Trava 7.** A 7 precisa de classe diferente de conjuncao no LinkedIn e de oracao existencial
  no X.
- **Vicios da 3.1.** Sem gasto novo. Segmentacao do leitor fora do LinkedIn ate a 8; "nao X, X"
  fora do artigo ate a 10.
- **Candidato novo a vigiar:** fechar a ficha do acervo com "nao ha LICENSE no zip". Apareceu
  na 5 e na 6. A terceira seguida dispara cooldown, e a solucao real e ele decidir por um
  arquivo de licenca nos zips.

### Revisao da edicao 6, 2026-09-29 (observacoes do Codex em REVISAO-PR-2.md)

- **Ficha 5 trocada.** `seedance-lab-starter` saiu: o README assinado nao comprova a autoria do
  kit (observacao 7) e a regra de 28/09 permite pular a ficha do acervo sem direitos comprovados.
  Entrou `jtydhr88/screenwriting-skills` (MIT com NOTICE, commit 357d134), categoria escrita.
  Esta edicao fica SEM ficha do acervo. O zip continua publicado pelo artigo do Toninho; nada
  foi mexido nele.
- A pegadinha nova (NOTICE: MIT nao cobre as citacoes; corpo da skill em chines, sem auditoria
  pelo leitor) e de tom diferente das outras quatro.
- O fecho "nao ha LICENSE no zip" saiu junto com a ficha: o cooldown vigiado nao dispara.
- SUPIR, ADR do notebooklm-py e SKILL.md agora linkados em commit fixo. Renomeacao para Gemini
  Notebook confirmada no blog oficial do Google (16/07/2026).
- "How I checked" e fontes sem bastidor de maquina (sem CLI, rate limit, curl, segundos).

---

## Notas da edicao 7, escritas em 2026-10-12

```
| 07 | artigo   | 2026-10-12 | A9 | F3 | -   | -     | 1 axenworks | nenhum |
| 07 | linkedin | AAAA-MM-DD | -  | -  | P11 | 1146  | sim         | nenhum |
| 07 | x        | AAAA-MM-DD | -  | -  | P5  | 572   | sim         | nenhum |
```

- **Nao foi para a main.** Branch `5ws-edicao-07`, criada em cima de `5ws-edicao-06` (PR 2,
  aprovado pelo Codex em 08/10 e ainda sem merge), para o ledger continuar a mesma sequencia.
  PR aberto contra a branch da edicao 6. A data acima e o `pubDate`; se o merge sair em outro
  dia, corrigir aqui e no frontmatter. Sem URL 200, indexacao no Search Console NAO pedida.
- **Abertura A9, a entrada fria.** Era obrigatoria ate a edicao 9 (ultima na 3). Tres linhas e
  a ficha 1. Fecho **F3**, sem fecho: a ficha 5 termina, vem "What I did not verify" e a linha
  da semana que vem. Sem bloco "What I still do not know" desta vez.
- **As cinco skills**: lemo-opuscar (video, filme feito em codigo), ffmpeg-skill (automacao),
  dissect (pesquisa e organizacao de referencia), podcast-to-article (documento) e Scrolline
  (web e apresentacao). **Nenhuma do acervo**: as que sobram na classe A tem duvida de
  direitos ou de credito em aberto (ver edicoes 4 e 6), e a regra de 28/09 permite pular.
- **Descartadas**: artemchuikin/youtube-skills (funil de API paga por creditos),
  cclank/lanshu-create-ai-presenter-video (boa, guardada para outra semana; video de novo
  pesaria a edicao), Vincentwei1021/video-talkcraft (licenca NOASSERTION, nao li).
- **Um link para axenworks**, na ficha 2, pagina `timecode-calculator`, primeira vez usada.
  A pergunta nasce da skill: toda flag de tempo aceita timecode SMPTE com `@fps`, e a taxa
  digitada decide em que quadro o corte cai. Sem autobiografia.
- **Nenhum vicio da 3.1 gasto** no artigo nem nos posts.
- Snapshot unico: 2026-10-12, 12h55 a 12h59 UTC, `gh` autenticado. Doze URLs com `curl` as
  12h58m53s a 12h59m04s, todas 200 (cinco repositorios, galeria do opuscar, a pagina da
  axenworks e cinco arquivos em commit fixo).
- Tom das cinco pegadinhas, para a trava 8: obrigacao de credito CC BY escondida num arquivo
  em chines (opuscar); diagnostico que diz ok com a ferramenta de legenda quebrada
  (ffmpeg-skill); decisao automatica de se passar pelo Chrome quando o site bloqueia
  (dissect); verificador que so mede texto em chines (podcast-to-article); a skill e o
  repositorio inteiro, 143 MiB e 4.321 imagens, com SKILL.md em coreano (Scrolline).
  Cinco tons diferentes.
- **Regra do contador, duas vezes, bateu nas duas.** 43 estilos no opuscar (44 pastas, uma e
  o `_template`) e 42 ferramentas na ffmpeg-skill (42 scripts publicos). A Scrolline nao
  anuncia numero de arquivos; a contagem publicada e minha, pela arvore.
- **Candidato a vigiar:** idioma da skill como pegadinha. Edicao 6 (screenwriting, corpo em
  chines) e edicao 7 (podcast-to-article, verificador em chines; Scrolline, SKILL.md em
  coreano, como segunda linha). Se a edicao 8 fechar uma pegadinha principal com idioma, sao
  tres seguidas e entra em cooldown.
- **Comunidade:** busca no Reddit e no Hacker News pelos cinco nomes, ultimos 60 dias, sem
  resultado. Registrado no bloco 5 do artigo.
- **Capa:** a primeira sorteada (palco, homem de bracos abertos, plateia) foi descartada por
  encostar em stand-up, que e alegacao banida. A segunda ja era a capa da edicao 6: o `--pick`
  rodado na main nao enxerga a branch da 6. A usada e a terceira, conferida em todas as branches
  abertas.

## Leitura das travas para a edicao 8

- **Aberturas.** A9 acabou de ser gasta: fora ate a 12 (obrigacao zerada ate a 13). A7 fora ate
  a 11, A4 ate a 10, A3 ate a 9. A abertura da 8 sai de A1, A2, A5, A6, A8 ou A10.
- **Fechos.** F3 fora ate a 10, F1 ate a 9. F4 volta na 8. A 8 sai de F2, F4, F5 ou F6.
- **Formatos de post** (contam da publicacao). Publicados ate 12/10: ed 1 (P4, P11), ed 2 X (P6),
  ed 3 X (P9), ed 5 (LinkedIn P9, X P10, em 24/09). Pendentes de aprovacao: ed 4 (P3, P8), ed 6
  (P6, P2), ed 7 (P11, P5). Livres para a 8 com seguranca: P1, P4, P7, P12, mais os pendentes que
  nao sairem.
- **Trava 4.** X ainda deve um post abaixo de 200 caracteres na janela 6 a 10 (o da 6, 245, e o
  da 7, 572, nao pagam). LinkedIn deve um abaixo de 400; o acima de 1.200 depende do P6 da 6
  (1.123 nao paga) e do P11 da 7 (1.146 nao paga). As duas pontas do LinkedIn estao devendo.
- **Trava 7.** LinkedIn da 7 abre com sintagma nominal, X com numeral.
- **Vicios da 3.1.** Sem gasto novo. Segmentacao do leitor fora do LinkedIn ate a 8; "nao X, X"
  fora do artigo ate a 10.

---

## Notas da edicao 8, escritas em 2026-10-19

```
| 08 | artigo   | 2026-10-19 | A5 | F4 | -   | -     | 1 axenworks | nenhum |
| 08 | linkedin | AAAA-MM-DD | -  | -  | P1  | 1307  | sim         | nenhum |
| 08 | x        | AAAA-MM-DD | -  | -  | P7  | 277 (181 na contagem do X) | sim | nenhum |
```

- **Nao foi para a main.** Branch `5ws-edicao-08`, empilhada em `5ws-edicao-07` (PR 10, ainda
  sem merge). PR aberto contra a branch da 7; depois do merge da 7, apontar para main. A data
  acima e o `pubDate`; se o merge sair em outro dia, corrigir aqui e no frontmatter. Sem URL
  200, indexacao no Search Console NAO pedida.
- **PR 10 (edicao 7) finalizado nesta sessao**: as duas sugestoes do Codex aplicadas, branch
  rebaseada em main, base trocada para main, e o `id` trocado de art-189 para art-190, porque
  art-189 ja e o artigo do REA na main.
- **Abertura A5, o objeto**: o arquivo de lower third, oito segundos quase todos vazios. Sem
  biografia, sem cena inventada. Fecho **F4**, a regra pratica: antes de uma skill tocar arquivo
  de cliente, saber o que ela manda para fora e o que ela escreve quando algo falha.
- **As cinco skills**: lower-thirds da iart-ai (automacao e video, overlay com alfa),
  native-subtitle-quote-image (video para imagem social), geo-sleuth (pesquisa de locacao),
  effective-html com o html-plan (documento e organizacao), logo-design-skill (design).
  **Nenhuma do acervo**, terceira edicao seguida. Ver abaixo.
- **Descartadas**: microsoft/skill-recorder (exige conta com acesso ao Copilot e manda a gravacao
  para a nuvem do GitHub na analise; e um app, nao uma skill), Cassette-Editor/oh-my-cassette
  (exige conta Cassette), cclank/lanshu-create-ai-presenter-video (rota de apresentador depende
  de geracao paga; video de novo), Leonxlnx/cinetic e howseen-ai/claude-motion-design (filme em
  codigo, repetiria a opuscar da 7), iart-ai/motion-skills como hub (entrou so o pacote de
  lower thirds).
- **Um link para axenworks**, na ficha 1, pagina `prores-file-size-calculator`. A pergunta nasce
  da skill: o script chama o `.mov` ProRes 4444 de "large", e sai um arquivo por convidado.
  Terceira vez desta pagina (edicoes 1, 6 e 8). Na 9, evitar.
- **Nenhum vicio da 3.1 gasto.** Dois "nao X, Y" que apareceram no rascunho do artigo foram
  reescritos antes do build ("re-render, not a redesign" e "not accuracy on new ones").
- Snapshot unico: 2026-10-19, 10h12 a 10h17 UTC, `gh` autenticado. Treze URLs testadas as
  10h17 UTC, todas 200 (cinco repositorios, o hub da iart-ai, cinco arquivos em commit fixo,
  a pagina da axenworks e o guia do effective-html).
- Tom das cinco pegadinhas, para a trava 8: o render escreve o arquivo com a fonte errada e
  avisa depois da linha de sucesso (lower-thirds); o rotulo de "pos-produzido" mora nas
  instrucoes do agente e nao no JPG (native-subtitle); a foto vai para Baidu e Yandex no
  primeiro passo, por padrao (geo-sleuth); a skill so dispara se chamada pelo nome
  (html-plan); 1.432 marcas registradas fora da MIT dentro da pasta (logo-design). Cinco tons.
- **Idioma nao virou pegadinha.** O SKILL.md da native-subtitle e em chines e isso entrou como
  fato no custo de instalar, nao como pegadinha. O cooldown vigiado nao dispara.
- **Regra do contador**: logo-design diz "1,400+" e o TRADEMARKS.md diz 1.432; contei 1.432 SVG
  na arvore, cerca de 8,5 MB. Bateu.
- **Comunidade**: Hacker News sem mencao aos cinco nomes nos ultimos 60 dias. Reddit devolveu
  403 para a busca e a ferramenta de busca nao le reddit.com: nao verificado, registrado no bloco
  5 do artigo.
- **Capa**: estudio de TV com cameras e luzes, a segunda sorteada pelo `--pick`, conferida em
  todas as branches remotas. Combina com a ficha 1 (broadcast).
- **Titulo** sem "What" (6 e 7 comecaram com "What"; a terceira seguida dispararia cooldown).

### Acervo: terceira edicao seguida sem ficha

Das skills da classe A que ainda nao sairam, as que restam estao travadas pela revisao de direitos
de 28/09 ou tem autoria nao demonstrada (a `higgsfield` documenta um CLI de terceiro e o README
do zip nao prova autoria). Pela regra de 28/09, pular e permitido. Mas a composicao "uma do
acervo" da tarefa agendada nao se cumpre mais sem decisao dele. Pergunta levada no relatorio.

## Leitura das travas para a edicao 9

- **Aberturas.** A5 acabou de ser gasta: fora ate a 13. A9 fora ate a 12, A7 ate a 11, A4 ate a
  10. A3 volta na 9. A abertura da 9 sai de A1, A2, A3, A6, A8 ou A10.
- **Fechos.** F4 fora ate a 11, F3 ate a 10. F1 volta na 9. A 9 sai de F1, F2, F5 ou F6.
- **Formatos de post** (contam da publicacao). Pendentes de aprovacao: ed 4 (P3, P8), ed 6
  (P6, P2), ed 7 (P11, P5), ed 8 (P1, P7). Se nenhum sair, a 9 continua livre para quase tudo;
  conferir no Blotato antes.
- **Trava 4.** Se os da 8 sairem: LinkedIn paga a ponta de cima (1.307) e X paga a de baixo (181
  na contagem do X). LinkedIn ainda deve um abaixo de 400.
- **Trava 7.** LinkedIn da 8 abre com imperativo, X com sintagma nominal.
- **Axenworks.** Evitar a pagina de ProRes na 9.

---

## Notas da edicao 9, escritas em 2026-10-26

```
| 09 | artigo   | 2026-10-26 | A3 | F1 | -   | -     | 1 axenworks | nenhum |
| 09 | linkedin | AAAA-MM-DD | -  | -  | P3  | 386   | nao         | nenhum |
| 09 | x        | AAAA-MM-DD | -  | -  | P8  | 285 (197 na contagem do X) | sim | nenhum |
```

- **Nao foi para a main.** Branch `5ws-edicao-09`, empilhada em `5ws-edicao-08` (PR 18, parecer
  favoravel do Codex em 24/10, sem merge). PR aberto contra a branch da 8. A data acima e o
  `pubDate`; se o merge sair em outro dia, corrigir aqui e no frontmatter. Sem URL 200,
  indexacao no Search Console NAO pedida. `id` art-193 (art-192 e do PR 17).
- **Abertura A3, o numero que eu conferi**: os 50 testes da blender-skills. Contei 50; o ultimo
  run publico (16/10) deu 47 passaram, 3 pulados, e os 3 pulados sao os renders, porque o CI nao
  tem GPU. Fecho **F1**, a duvida que ficou: se um ACCEPT de maquina pode fechar um plano pago
  sem nome de pessoa ao lado.
- **As cinco skills**: video-demo (web para video), shotkit (organizacao de pre-producao),
  blender-skills (automacao 3D), big-arrow-on-the-screen (tela e tutorial), sepia (documento).
  **Nenhuma do acervo**, quarta edicao seguida: as da classe A ou ja sairam (gauntlet-loop,
  dublagem, scroll-world, world-film, ugc-avatar-builder) ou estao travadas por direitos
  (video-prompt-builder, roteiros-virais, nanobanana, vox-*, higgsfield). Decisao dele.
- **Descartadas**: appariciojunior/video-editor-skills (CC BY-NC 4.0, proibe uso em servico
  vendido, mesma regra que tirou a onetake), dennisonbertram/emulsion (dois commits num dia de
  julho e nada depois; o SKILL.md manda o agente abrir PR no repositorio do autor sozinho),
  undefined-ui/second-brain-os (repetiria a obsidian-second-brain), oil-oil/oil-subtitle (sem
  licenca), rossark-motion e outros de filme em codigo (repetiriam opuscar e lower-thirds).
- **Um link para axenworks**, na ficha 3, pagina `shutter-angle-calculator`, primeira vez usada.
  A pergunta nasce do script de chuva, que fixa a estria em meio quadro (obturador de 180 graus).
- **Nenhum vicio da 3.1 gasto.** Tres contrastes "Y, nao X" do rascunho foram reescritos antes do
  build, e saiu uma frase sobre "a maioria rola sem som" que nao tinha fonte.
- Snapshot unico: 2026-10-26, 10h11 a 10h16 UTC, `gh` autenticado. Hacker News nao respondeu
  daqui e Reddit nao foi lido: comunidade nao verificada, registrado no bloco 5.
- Tom das cinco pegadinhas, para a trava 8: recusa legenda por design (video-demo); o ACCEPT e
  de um modelo e o registro nao guarda quem aprovou (shotkit); testes de render pulados no CI e
  instalador que apaga pasta de mesmo nome e instala links (blender-skills); a permissao vai
  para o terminal inteiro (big-arrow); "verificado" quer dizer instalado (sepia). Cinco tons.
- **Regra do contador**, tres vezes, bateu nas tres: 22 skills e 50 testes (blender-skills),
  10 adaptadores (shotkit). Idioma nao entrou como pegadinha.
- **Capa**: set de filmagem com camera e performer, primeira sorteada pelo `--pick`, conferida
  contra os 176 slugs de todas as branches remotas. A chave do Unsplash foi lida pelo
  `node --env-file`, sem passar pelo shell.
- **Titulo** sem "What" e sem "check".

## Leitura das travas para a edicao 10

- **Aberturas.** A3 acabou de ser gasta: fora ate a 14. A5 fora ate a 13, A9 ate a 12, A7 ate a
  11. A4 volta na 10. A10 obrigatoria se aparecer erro publicado. A abertura da 10 sai de A1, A2,
  A4, A6, A8 ou A10.
- **Fechos.** F1 fora ate a 12, F4 ate a 11. F3 volta na 10. A 10 sai de F2, F3, F5 ou F6.
- **Formatos de post** (contam da publicacao; nada publicado desde a edicao 5). Rascunhos
  pendentes: 4 (P3, P8), 6 (P6, P2), 7 (P11, P5), 8 (P1, P7), 9 (P3, P8). Para a 10, preferir
  P4, P9, P10 ou P12, que nao aparecem em rascunho recente.
- **Trava 4.** Se os da 9 sairem: LinkedIn paga a ponta de baixo (386) e X a de baixo (197).
- **Trava 7.** LinkedIn da 9 abre com pergunta, X com numeral.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb.

---

## Notas da edicao 10, escritas em 2026-11-02

```
| 10 | artigo   | 2026-11-02 | A4 | F3 | -   | -     | 0 axenworks | nenhum |
| 10 | linkedin | AAAA-MM-DD | -  | -  | P9  | 1210  | NAO         | nenhum |
| 10 | x        | AAAA-MM-DD | -  | -  | P10 | 476 (391 na contagem do X) | sim | nenhum |
```

- **Nao foi para a main.** Branch `5ws-edicao-10`, empilhada em `5ws-edicao-09` (PR 25, parecer
  favoravel do Codex em 27/10, sem merge). PR aberto contra a branch da 9. A data acima e o
  `pubDate`; se o merge sair em outro dia, corrigir aqui e no frontmatter. Sem URL 200,
  indexacao no Search Console NAO pedida. `id` art-194 (maior id em todas as branches remotas:
  art-193).
- **PR 25 finalizado nesta sessao**: o ajuste nao bloqueante do Codex (linha 120, permissao de
  Acessibilidade da big-arrow limitada ao processo hospedeiro) aplicado no commit c8ff999 da
  branch `5ws-edicao-09`.
- **Abertura A4, a pergunta sem resposta**: copiar uma animacao de outro site quadro a quadro ate
  zero pixel de diferenca entrega referencia ou copia? Pergunta real, puxada do README da
  reanimate, que tambem nao responde. Fecho **F3**, sem fecho: depois de "What I did not verify"
  vem so a lista dos descartados e a linha da semana que vem. Sem bloco de duvida final.
- **As cinco skills**: reanimate (video e motion, clona animacao de site ou video em codigo),
  Drama Skills (organizacao e pre-producao de serie vertical), OfficeCLI (documento: Word, Excel,
  PowerPoint), Diagram Design (web e documento: diagramas em HTML), yutu (automacao de YouTube).
  **Nenhuma do acervo**, quinta edicao seguida. Mesma situacao da 8 e da 9: o que sobra na classe A
  esta travado por direitos ou autoria. Decisao dele, ainda sem resposta.
- **Descartadas**: latent-spaces/brag (video de lancamento, seria a quarta ferramenta de video em
  tres edicoes), ZeroPointRepo/youtube-skills (API paga de transcricao por creditos),
  scenario-labs/skills (infra paga), Alisa0808/vox-director (encosta no formato vox do acervo
  dele).
- **Zero link para axenworks.** Nenhuma das cinco cria pergunta de peso de arquivo, cartao ou
  bitrate. Forcar seria propaganda (secao 6, regra 6).
- **Nenhum vicio da 3.1 gasto.** Tres frases do rascunho passavam do que a fonte diz e foram
  corrigidas antes do build: atualizacao do OfficeCLI "aplicada" em segundo plano (o README diz so
  "checada"); token do yutu "vale ate revogar" (nao verificado, e o Google limita usuario de
  teste); uma generalizacao sobre plataformas de video cobrarem job morto, sem fonte.
- Snapshot unico: 2026-11-02, 15h43 a 15h46 UTC, `gh` autenticado. 24 URLs do artigo testadas
  as 15h49 UTC, todas 200, mais a capa.
- Tom das cinco pegadinhas, para a trava 8: direito de uso dos assets copiados (reanimate); job
  morto pode ja ter sido cobrado (Drama Skills); arquivo so chega ao disco segundos depois, e exit
  code 2 ambiguo (OfficeCLI); cada abertura do diagrama chama o Google Fonts (Diagram Design);
  token da conta salvo na pasta atual, e SKILL.md que declara MIT num repositorio Apache (yutu).
  Cinco tons.
- **Idioma nao virou pegadinha.** A skill de escrita da Drama Skills escreve roteiro em chines;
  entrou como fato no custo de instalar.
- **Regra do contador**: Drama Skills diz 11 skills, contei 11 pastas, bateu. Diagram Design diz
  45 tipos, contei 45 arquivos de tipo, bateu. reanimate: legenda do video fala em 18 exemplos,
  tabela do README lista 14, arquivo de exemplos do site tem 26 entradas. Nao consegui conciliar;
  publicado com o metodo, sem acusacao.
- **Comunidade**: busca do Hacker News nao respondeu daqui, Reddit devolveu 403. Nao verificado,
  registrado no bloco 5.
- **Capa**: dois quadros de pelicula em branco (Kodak GC 400), terceira sorteada pelo `--pick`,
  conferida contra os 177 slugs de todas as branches remotas. Combina com a ficha 1.
- **Titulo e descricao mudaram de forma de proposito.** As edicoes 7, 8 e 9 usaram "Five Claude
  Skills for X, and Y" no titulo e "Five Claude skills read from their own files:" na descricao.
  Tres seguidas: gatilho automatico de cooldown da secao 3.1. A 10 sai como "After Done: Claude
  Skills That Clone Motion, Edit Decks and Run YouTube". As duas formas antigas ficam fora ate a 15.
- **Postiz conferido em 02/11**: nenhum post da coluna publicado desde a edicao 5. No mesmo
  painel, varios posts de TikTok de outros projetos em ERROR ("App not approved for public
  posting") e alguns de YouTube em ERROR sem mensagem. Fora do escopo desta rotina; so registro.

## Leitura das travas para a edicao 11

- **Aberturas.** A4 acabou de ser gasta: fora ate a 15. A3 fora ate a 14, A5 ate a 13, A9 ate a
  12. A7 volta na 11. A abertura da 11 sai de A1, A2, A6, A7, A8 ou A10.
- **Fechos.** F3 fora ate a 13, F1 ate a 12. F4 volta na 11. A 11 sai de F2, F4, F5 ou F6.
- **Formatos de post** (contam da publicacao; nada publicado desde a edicao 5). Rascunhos
  pendentes: 4 (P3, P8), 6 (P6, P2), 7 (P11, P5), 8 (P1, P7), 9 (P3, P8), 10 (P9, P10). Para a 11,
  preferir P4 ou P12, os unicos sem rascunho recente.
- **Trava 4.** Se os da 10 sairem: LinkedIn paga a ponta de cima (1.210).
- **Trava 7.** LinkedIn da 10 abre com sintagma nominal, X tambem.
- **Titulo**: fora "Five Claude Skills for X, and Y" e a descricao "Five Claude skills read from
  their own files" ate a 15.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb.

---

## Notas da edicao 11, escritas em 2026-11-09

```
| 11 | artigo   | 2026-11-09 | A6 | F4 | -   | -     | 1 axenworks | nenhum |
| 11 | linkedin | AAAA-MM-DD | -  | -  | P6  | 1109 | sim      | nenhum |
| 11 | x        | AAAA-MM-DD | -  | -  | P2  | 317 (216 na contagem do X) | sim      | nenhum |
```

- **Nao foi para a main.** A tarefa agendada ainda manda push na main; vale a coordenacao de 28/09.
  Branch `5ws-edicao-11`, empilhada em `5ws-edicao-10` (PR 32). PR aberto contra a branch da 10. A
  data acima e o `pubDate`; se o merge sair em outro dia, corrigir aqui e no frontmatter. Sem URL
  200, indexacao no Search Console NAO pedida. `id` art-195 (maior id em todas as branches: art-194).
- **PR 32 finalizado nesta sessao**: os tres ajustes do Codex de 03/11 aplicados no commit aaa6c5f
  da branch `5ws-edicao-10` (zero pixel virou criterio de 2 por cento e ate cinco rodadas;
  renderizacao do PNG separada do PNG pronto; escopo da licenca do yutu sem suposicao). O erro nao
  chegou a ser publicado, entao A10 nao era obrigatoria.
- **Abertura A6, a recusa**, numa leitura honesta: a skill foi lida e deixada de fora, nao testada.
  chengfeng-videocut-skills, plugin de Codex, cujo README avisa que o runtime publico nao atende a
  skill nova. Fecho **F4**, a regra pratica: ler a frase seguinte a palavra do selo.
- **As cinco skills**: audio-tldr (organizacao, transcricao), Higgsfield AI Prompt Skill (video,
  prompt), Open 3D Skills (web), youtube-scout (documento, planilha de pesquisa), Motion Video Kit
  (automacao de revisao, comercial). **Nenhuma do acervo**, sexta edicao seguida. Mesma situacao
  das anteriores: o que sobra na classe A esta travado por direitos ou autoria, e a classe B
  (thestoryteller) pede sanitizacao que uma rotina nao faz sozinha.
- **Descartadas**: chengfeng-videocut-skills (Codex, ver acima), Melvynx/video-agent-skills (suite
  grande, publicacao e auditoria dependem de servico externo; vale uma leitura propria),
  fatihaydost/brand-identity-skill (repetiria o terreno da logo-design da 8), OpenMontage (ja saiu
  na 2), equalang-skill (servico externo de traducao), marswaveai/skills (idem).
- **Um link para axenworks**, na ficha 3, pagina `video-bitrate-calculator`, segunda vez (a
  primeira foi na edicao 3). A pergunta nasce da skill: video com alfa empilhado custa 1,3 vez os
  bytes e sai em duas larguras.
- **Primeira pessoa com fato do stack**: a ficha 3 diz que ele gera em 720p e faz upscale quando
  o 1080p sai caro. Vem do CLAUDE.md (Seedance 2.5). **Conferir no OK do texto.**
- **Nenhum vicio da 3.1 gasto.**
- Snapshot unico: 2026-11-09, 10h12m39s UTC, `gh` autenticado. 38 URLs do artigo testadas as
  10h16 UTC, todas 200.
- Tom das cinco pegadinhas, para a trava 8: o texto sai da maquina e fica em texto puro
  (audio-tldr); especificacao vencida pela propria regra e atualizacao que pede credencial em CI
  (Higgsfield); regra estetica que briga com o pipeline, e peso do arquivo (Open 3D); bloqueio
  por IP e direito de redistribuir (youtube-scout); aprovacao de maquina nao e aprovacao de
  cliente (Motion Video Kit). Cinco tons.
- **Regra do contador**: 35 sub-skills contra 32 na descricao do repositorio (Higgsfield, README
  certo); 48 colunas bateu (65 nomes menos 17 opcionais, youtube-scout); 8 skills e 28 filmes
  bateram.
- **Idioma nao virou pegadinha.**
- **Comunidade**: Hacker News nao respondeu daqui; Reddit nao foi lido. Registrado no bloco 5.
- **Capa**: camera de cinema, terceira sorteada pelo `--pick`, conferida contra os 178 slugs de
  todas as branches remotas e olhada antes de usar.
- **Titulo** sem "What", sem "check" e fora da forma "Five Claude Skills for X, and Y". Descricao
  sem "Week NN of 5 Week Skills" nem "read from their own files".
- **Secao extra no artigo:** "One rule for this week", curta, para abrigar o F4 fora do bloco 5.

## Leitura das travas para a edicao 12

- **Aberturas.** A6 acabou de ser gasta: fora ate a 16. A4 fora ate a 15, A3 ate a 14, A5 ate a
  13. A9 volta na 13 e fica obrigatoria ate a 13 (ultima na 7). A abertura da 12 sai de A1, A2, A7,
  A8 ou A10.
- **Fechos.** F4 fora ate a 14, F3 ate a 13. F1 volta na 12. A 12 sai de F1, F2, F5 ou F6.
- **Formatos de post** (contam da publicacao; nada publicado desde a edicao 5). Rascunhos
  pendentes: 4 (P3, P8), 6 (P6, P2), 7 (P11, P5), 8 (P1, P7), 9 (P3, P8), 10 (P9, P10), 11 (P6, P2).
  Preferir P1, P5, P7 ou P11 na 12.
- **Trava 4.** Janela 11 a 15: o X da 11 (216 na contagem do X) nao paga a ponta de baixo; ainda deve um abaixo de 200 na contagem
  do X. LinkedIn deve as duas pontas.
- **Trava 7.** LinkedIn da 11 abre com verbo, X com numeral.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb.

---

## Notas da edicao 12, escritas em 2026-11-16

```
| 12 | artigo   | 2026-11-16 | A7 | F1 | -   | -     | 0 axenworks | nenhum |
| 12 | linkedin | AAAA-MM-DD | -  | -  | P7  | 1300  | NAO (link no 1o comentario) | segmentacao do leitor |
| 12 | x        | AAAA-MM-DD | -  | -  | P11 | 299 (199 na contagem do X) | sim | nenhum |
```

- **Foi direto para a main**, pela regra de 10/11 ("autorizo as rotinas"): worktree limpa em cima de
  `origin/main`, `npm run build` com verify-indexability passando (146 URLs no sitemap, 135 artigos),
  `site-health` sem bloqueio, push `06c10cf`. URL 200 em producao as 10h19m33s UTC, no primeiro
  teste: https://openyourais.com/blog/5-week-skills-12-percent-of-what/
  `id` art-199 (maior na main antes: art-198).
- **As edicoes 6 a 11 estao na main** (conferido na arvore de `origin/main` hoje). As notas acima que
  dizem "nao foi para a main" descrevem o dia em que foram escritas.
- **Indexacao solicitada no Search Console** as 10h21 UTC, propriedade `sc-domain:openyourais.com`,
  pelo Chrome logado. O painel confirmou "Indexacao solicitada". Uma solicitacao gasta. O link
  direto de inspecao deu 404; funcionou abrindo a propriedade e usando o campo de inspecao.
- **Abertura A7, o corte**: o experimento atribuido a Kuleshov (um rosto neutro, tres planos ao
  lado), com a ressalva de que o material se perdeu e os relatos divergem, e link para a Wikipedia.
  Liga com o angulo: cada README abre com um numero, e o sentido vem da unidade ao lado. Fecho
  **F1**, a duvida que ficou: de quem e a trilha que um agente escreveu nota por nota.
- **As cinco skills**: rea-video (video, analise de referencia), music-skill (audio, trilha escrita
  em notas), Papermorph (documento para web: livro animado e narrado), astro-conversion-kit (web:
  WordPress para Astro), skill-diet (organizacao: enxugar as skills instaladas). **Nenhuma do
  acervo**, oitava edicao seguida, pelo mesmo motivo: o que sobra esta travado por direitos ou
  autoria. A REA publicada no site e de terceiro (morluto/rea), nao e do acervo.
- **Descartadas**: heydamir/unslop (repetiria a Hallmark), win4r/video-director e outras de filme em
  codigo (terreno ja coberto), kurbaitaev/ghost-editor e axtonliu/video-illustrator (video de novo),
  mikehasa/golive-skill (README longo, fica para outra semana), zhuyansen/new-term-radar (nao
  consegui dizer em uma frase como serve a quem produz audiovisual), YTruman/better-skill (mesmo
  terreno da skill-diet), Vibha-Ramprakash/claude-video-effects e Motionsites-AI/claude-skill
  (licenca "other", nao lida), appariciojunior/video-editor-skills (CC BY-NC, ja recusada na 9).
- **Zero link para axenworks.** Nenhuma das cinco cria pergunta de cartao, bitrate ou peso de video.
- **Um vicio da 3.1 gasto**, no LinkedIn: a segmentacao do leitor, forma natural do P7. Nenhum no
  artigo nem no X. Tres frases do rascunho do artigo foram corrigidas antes do build: o tempo do
  adaptador da skill-diet (de "4 a 16" para "de menos de 4 a 16 minutos"), "child" por "girl" no
  relato de Kuleshov, e uma frase sobre contrato de cliente que afirmava um habito dele sem fonte.
- Snapshot unico: 2026-11-16, 10h11m51s UTC, `gh` autenticado. 40 URLs do artigo testadas as 10h18
  UTC, todas 200, mais a capa.
- Tom das cinco pegadinhas, para a trava 8: o que a acuracia cobre, arquivo original contra download
  de plataforma, e som fora da conta (rea-video); ninguem ouviu o arquivo que a maquina rendeu
  (music-skill); preco por capitulo, nao por livro (Papermorph); os 83 minutos acabam no PR, staging
  publico por padrao e nenhuma pergunta sobre de quem e o site (astro-conversion-kit); "sem queda"
  vale para 10 a 15 tarefas de teste, tiradas dos seus logs (skill-diet). Cinco tons.
- **Regra do contador**: rea-video, 15 + 9 + 7 videos no arquivo de resultados contra 15 e 16 na
  tabela do README, bateu. music-skill, seis pecas de exemplo, bateu. skill-diet, duas skills, bateu.
  astro-conversion-kit nao anuncia numero; contei oito pastas com SKILL.md. Papermorph: a pasta da
  skill tem 141 arquivos e cerca de 1,6 MB; o repositorio inteiro, 7.753 arquivos e cerca de 778 MB
  pela soma da arvore.
- **Idioma nao virou pegadinha.** O arquivo de resultados e o SKILL.md do rea-video sao em chines;
  entrou como fato.
- **Comunidade**: a busca do Hacker News nao devolveu JSON daqui e o Reddit respondeu 403. Nao
  verificado, registrado no bloco 5 do artigo.
- **Capa**: poltronas de cinema vazias, primeira sorteada pelo `--pick` rodado na worktree
  atualizada, conferida contra todas as branches remotas e olhada antes de usar.
- **Titulo**: "99 Percent of What? Five Claude Skills and Their Units", 54 caracteres. Sem "check",
  sem comecar com "What", fora da forma "Five Claude Skills for X, and Y". Descricao com 156.
- **Postiz conferido em 16/11**: nenhum post da coluna publicado nem agendado entre 02/11 e 30/11.
  O X aparece conectado (`cmvmhajb70001oz808g37d8mk`), ao contrario do que a tarefa agendada diz.

## Leitura das travas para a edicao 13

- **Aberturas.** **A9 e obrigatoria na 13** (ultima na 7, regra de uma a cada 6). A7 acabou de ser
  gasta: fora ate a 17. A6 fora ate a 16, A4 ate a 15, A3 ate a 14.
- **Fechos.** F1 acabou de ser gasto: fora ate a 15. F4 fora ate a 14. F3 volta na 13. A 13 sai de
  F2, F3, F5 ou F6.
- **Formatos de post** (contam da publicacao; nada publicado desde a edicao 5). Rascunhos
  pendentes: 4 (P3, P8), 6 (P6, P2), 7 (P11, P5), 8 (P1, P7), 9 (P3, P8), 10 (P9, P10),
  11 (P6, P2), 12 (P7, P11). Preferir P1, P4, P5 ou P12 na 13.
- **Trava 4.** Janela 11 a 15. Se os da 12 sairem: LinkedIn paga a ponta de cima (1.300) e o X paga
  a de baixo (199 na contagem do X). O LinkedIn ainda deve um abaixo de 400.
- **Trava 7.** Os dois canais abriram com sintagma nominal na 12. A 13 precisa de outra classe.
- **Vicios da 3.1.** Segmentacao do leitor gasta no LinkedIn da 12: fora do canal por cinco posts.
- **Candidatos a vigiar.** (1) Titulo "Five Claude Skills and ...": apareceu na 11 e, deslocado para
  depois da pergunta, na 12. Na 13, titulo sem essa sequencia. (2) O angulo "o rotulo contra a letra
  miuda": palavras na 11, numeros na 12. Terceira seguida dispara cooldown; a 13 precisa de outro
  eixo. (3) Bloco final "What I still do not know" apareceu na 9 e na 12; com F1 fora ate a 15, nao
  volta tao cedo.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb.

---

## Notas da edicao 13, escritas em 2026-11-23

```
| 13 | artigo   | 2026-11-23 | A9 | F3 | -   | -     | 1 axenworks | nenhum |
| 13 | linkedin | AAAA-MM-DD | -  | -  | P5  | 375   | NAO (link no 1o comentario) | nenhum |
| 13 | x        | AAAA-MM-DD | -  | -  | P1  | 1115 (1018 na contagem do X) | sim | nenhum |
```

- **Foi direto para a main**, pela regra de 10/11: worktree limpa em cima de `origin/main`,
  `npm run build` com verify-indexability passando (149 URLs no sitemap, 138 artigos), `site-health`
  sem bloqueio, push `a654d4d`. URL 200 em producao as 10h17m33s UTC, no primeiro teste:
  https://openyourais.com/blog/5-week-skills-13-written-down/
  `id` art-202 (maior na main antes: art-201).
- **Indexacao solicitada no Search Console** as 10h18 UTC, propriedade `sc-domain:openyourais.com`,
  pelo Chrome logado. O painel confirmou "Indexacao solicitada". Uma solicitacao gasta. A conta
  padrao do Chrome nao tem acesso a propriedade; funcionou pelo caminho `/u/1/` da URL.
- **Abertura A9, a entrada fria**, obrigatoria nesta edicao (ultima na 7). Tres paragrafos curtos e
  o bloco "How I checked". Fecho **F3**, sem fecho: depois de "What I did not verify" vem so a linha
  da semana que vem. A proxima A9 obrigatoria cai ate a edicao 19.
- **Eixo da semana: o caderno que cada skill mantem sobre o proprio trabalho** (ledger de rodadas,
  lista de erros, log de escolhas ja usadas, changelog, caderno de correcoes). Eixo novo: nao e "o
  rotulo contra a letra miuda" da 11 e da 12, entao o cooldown vigiado nao disparou.
- **As cinco skills**: cook (automacao, loop longo de construcao visual), cutaway (web e 3D, objeto
  que se desmonta), antialgorithm (criacao e design, nomes e posteres), STE80 Humanizer (documento),
  fluxo-de-edicao (video, em portugues, autor Lucas Leite). **Nenhuma do acervo**, nona edicao
  seguida, pelo mesmo motivo: o que sobra esta travado por direitos ou autoria. Decisao dele.
- **Descartadas**: sybil-solutions/skill-distill (nao consegui dizer em uma frase como serve a quem
  produz audiovisual), alexeyw/lot-map (e um mod de interface, nao uma skill; fica para outra
  semana), caru-ini/stack-diagram (diagrama de arquitetura, publico de dev), lowdevco/Clip-Forge,
  memoryoffish/film-director-skill-plugin e threerocks/article2media (nao lidas a fundo; video de
  novo ou plataformas chinesas), nengong/download-anything (sem licenca), HeyChengC e outras com
  licenca NOASSERTION (nao lidas).
- **Um link para axenworks**, na ficha 5, pagina `timecode-calculator`, segunda vez (a primeira
  foi na edicao 7). A pergunta nasce do guia de decisoes da skill: 29,97 e diferente de 30 e o erro
  aparece como descompasso no fim. Sem autobiografia.
- **Nenhum vicio da 3.1 gasto** no artigo nem nos posts. Cinco frases do rascunho foram corrigidas
  antes do build por passarem do que a fonte diz: o plano "indisponivel para o resto" (cook), o
  verificador que "nao tem o que medir" em portugues (STE80), "o README diz duas vezes"
  (fluxo-de-edicao), a taxa de quadros sem link para a linha do guia, e a citacao "testado em videos
  reais" sem dizer que e traducao minha.
- Snapshot unico: 2026-11-23, 10h11m49s a 10h11m55s UTC, `gh` autenticado. 51 URLs do artigo
  testadas as 10h16 UTC, todas 200, mais a capa.
- Tom das cinco pegadinhas, para a trava 8: o tempo e piso e o uso e ritmado para 99 por cento da
  janela, por padrao (cook); o metodo so esta provado para corpos parecidos com os tres exemplos, e
  a lista de erros traz o custo em tokens de sair disso (cutaway); a fileira "com a skill" do
  showcase foi escolhida entre uma duzia, e o log fica na pasta do usuario, comum a todos os
  projetos (antialgorithm); padrao e verificador sao do ingles, e os testes sao quatro casos
  (STE80); a skill nao traz script nenhum e o codigo nasce na sua maquina num clipe de teste
  (fluxo-de-edicao). Cinco tons.
- **Regra do contador**, bateu em todas: 12 arquivos no cook; 3 exemplos em 3 pastas e 12 amostras
  CC0 no cutaway; 10 idiomas de README no antialgorithm; 26 sinais, 15 regras e 4 casos de teste no
  STE80; 22 arquivos, todos de texto, e 7 guias para 8 etapas no fluxo-de-edicao (as duas primeiras
  dividem um arquivo). Nota: a blader/humanizer upstream esta na versao 4.0.0 com 26 padroes; a
  secao 3.1 da especificacao ainda cita a numeracao da 2.11.2 (35 padroes). Nao mexi na
  especificacao nesta sessao.
- **Idioma como pegadinha**: voltou na ficha 4 (padrao do ingles) depois de cinco edicoes fora. Na
  ficha 5 o portugues entrou como fato, nao como pegadinha. Se a 14 fechar pegadinha principal com
  idioma, sao duas seguidas.
- **Comunidade**: a busca do Hacker News respondeu desta vez. Um Show HN do STE80 Humanizer; zero
  resultado para os outros quatro nomes. Reddit devolveu 403. Registrado no bloco 5.
- **Capa**: silhueta de operador de camera num set, terceira sorteada pelo `--pick` (as duas
  primeiras, um retrato e uma rua a noite, nao tinham relacao com o tema), conferida contra todas
  as branches remotas e olhada antes de usar.
- **Titulo**: "Written Down: Claude Skills That Keep Their Own Ledger", 54 caracteres. Sem "check",
  sem comecar com "What", sem "Five Claude Skills and". Descricao com 159.
- **Postiz nao conferido nesta sessao.** A listagem de posts do periodo traz todos os canais de
  todos os projetos; nao abri. Pela nota de 16/11, nada da coluna foi publicado desde a edicao 5.

## Leitura das travas para a edicao 14

- **Aberturas.** A9 acabou de ser gasta: fora ate a 18, obrigatoria de novo ate a 19. A7 fora ate a
  17, A6 ate a 16, A4 ate a 15. A3 volta na 14. A abertura da 14 sai de A1, A2, A3, A5, A8 ou A10.
- **Fechos.** F3 acabou de ser gasto: fora ate a 16. F1 fora ate a 15. F4 volta na 14. A 14 sai de
  F2, F4, F5 ou F6.
- **Formatos de post** (contam da publicacao; nada publicado desde a edicao 5). Rascunhos
  pendentes: 4 (P3, P8), 6 (P6, P2), 7 (P11, P5), 8 (P1, P7), 9 (P3, P8), 10 (P9, P10),
  11 (P6, P2), 12 (P7, P11), 13 (P5, P1). Preferir P4, P10 ou P12 na 14.
- **Trava 4.** Janela 11 a 15. Se os da 13 sairem: LinkedIn paga a ponta de baixo (375). Com o da
  12 (1.300) as duas pontas do LinkedIn ficam pagas; o X pagou a de baixo na 12 (199).
- **Trava 7.** LinkedIn da 13 abre com verbo, X com sintagma preposicionado.
- **Candidatos a vigiar.** (1) Titulo na forma "X: Claude Skills That ...": apareceu na 10 e na 13.
  (2) Frase "the smallest repository this week" na linha Verified: apareceu na 12 e na 13; terceira
  seguida dispara cooldown. (3) Linha fixa sobre o acervo no bloco 5 ("nothing from my own skill
  library"): 12 e 13, com redacao diferente; na 14, ou ha ficha do acervo ou a linha muda de lugar.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb.

---

## Notas da edicao 14, escritas em 2026-11-30

```
| 14 | artigo   | 2026-11-30 | A3 | F4 | -   | -     | 1 axenworks | nenhum |
| 14 | linkedin | 2026-12-07 | -  | -  | P10 | 855   | sim         | nenhum |
| 14 | x        | 2026-12-08 | -  | -  | P8  | 577 (535 na contagem do X) | sim | numero grande na abertura (1x) |
```

- **Direto na main**, pela regra de 10/11: worktree limpa sobre `origin/main`, `npm run build` com
  verify-indexability passando (151 URLs no sitemap, 140 artigos), `site-health` sem bloqueio,
  push `408a0d3`. URL 200 em producao as 10h21m08s UTC:
  https://openyourais.com/blog/5-week-skills-14-someone-elses-desk/
  `id` art-204 (art-203 ja existia na main, de outra rotina).
- **Indexacao solicitada no Search Console** as ~10h24 UTC, o painel confirmou "Indexacao
  solicitada". Desta vez o caminho `/u/1/` deu "voce nao tem acesso"; funcionou pelo `/u/0/`.
- **Abertura A3** (o numero que eu conferi: 8x menos tokens escritos, conta 14 por cento menor).
  **Fecho F4** (regra pratica: procurar "my", "I" e o nome do autor nos arquivos da skill).
- **Eixo da semana: a mesa de quem fez** (benchmark num notebook so, Photos do autor, modelo
  recomendado, download de 7,2 GB, regra global no CLAUDE.md). Eixo novo.
- **As cinco skills**: answer-me-with-html (documento), motlab (video em codigo, revisao no
  quadro), charles-claude-editing (edicao de talking head; uma skill do repositorio
  charles-skills), sfx-skill (audio), kubai-icons (web e design). **Nenhuma do acervo**, decima
  edicao seguida, mesmo motivo (o que sobra esta travado por direitos ou autoria). Pela vigilancia
  da 13, a linha fixa sobre o acervo **saiu do artigo**: fica so aqui e no relatorio.
- **Descartadas**: zhuyansen/new-term-radar (exige chaves pagas, cerca de US$33/mes no exemplo, e
  links de indicacao), TubeLabHQ/youtube-research-skills (plano pago do TubeLab),
  nikolasfaria/video-sharingan (um dia de commits so, 34 estrelas), erkamyaman/unslop-anything
  (sobreposta a charles-unslop; fica para outra semana), staryone ja entrou; zeative/motion-educator
  e pycodebr/heditor nao lidas a fundo.
- **Um link para axenworks**, na ficha 2 (motlab), `prores-file-size-calculator`, quarta vez da
  pagina. A pergunta nasce da exportacao ProRes 4444 com alfa. Sem autobiografia. Um segundo link
  (bitrate, na ficha 3) chegou a entrar no rascunho e foi tirado antes do build.
- **Vicios**: nenhum no artigo. Cinco construcoes "X, not Y" do rascunho foram reescritas antes do
  build; a do "documentary review, not a hands-on test" e frase obrigatoria de escopo e ficou.
- Snapshot unico: 2026-11-30, 10h13m43s a 10h13m46s UTC, `gh` autenticado. 27 URLs do artigo
  testadas entre 10h17 e 10h20 UTC, todas 200 (tres README do GitHub deram 503 passageiro e 200 na
  nova tentativa), mais a capa.
- Tom das cinco pegadinhas (trava 8): custo, a conta cai 14 e nao 8x, e o modo recomendado escreve
  regra global (answer-me); maturidade, a parte de compor sobre filmagem e experimental e a skill
  fez dois videos (motlab); setup pessoal, salva no Apple Photos do usuario e clona "my voice"
  (charles); curadoria, os exemplos foram escolhidos de ouvido e o acervo de gravacoes pesa 7,2 GB
  (sfx); licenca, um clone e tres licencas e a regra modificada nao pode sair da empresa (kubai).
  Cinco tons.
- **Regra do contador**: bateu em 18 entradas e medias 4.893/612 (answer-me), 43 receitas
  (sfx: 12+8+7+7+5+4), 802 e 1.438 exemplos (kubai), 21 skills nas tabelas (charles), 9 scripts
  (charles). Nao bateu em unidade: "4,800+ icons" contra 3.216 arquivos de definicao; a diferenca
  sao versoes com badge e slash que nao contei. Foi para o bloco 5.
- **Comunidade**: a busca do Hacker News (Algolia) devolveu resposta nao JSON; Reddit nao tentado.
  Registrado no bloco 5.
- **Capa**: camera RED num tripe com operador ao fundo, primeira sorteada pelo `--pick`, conferida
  contra todas as branches remotas e olhada antes de usar.
- **Titulo**: "Every Claude Skill Here Was Built on One Person's Desk", 54 caracteres, sem dois
  pontos (quebra o padrao "X: Claude Skills That" vigiado). Descricao com 147.

- **Posts aprovados pelo Ulisses em 06/12** e agendados no Postiz: LinkedIn 07/12 08h30 BRT
  (post `cmxc7kkdl00u3oz80uzqdwrnt`), X 08/12 09h00 BRT (post `cmxc7kkea00u4oz808p8g1o6c`).
  Primeiros posts da coluna a sair desde a edicao 5: as travas de formato passam a contar daqui.

## Leitura das travas para a edicao 15

- **Aberturas.** A3 acabou de ser gasta: fora ate a 18 e nunca duas seguidas. A9 fora ate a 17,
  obrigatoria de novo ate a 19. A7 fora ate a 16. A 15 sai de A1, A2, A4, A5, A6, A8 ou A10.
- **Fechos.** F4 fora ate a 17, F3 ate a 16. A 15 sai de F1, F2, F5 ou F6.
- **Formatos de post**: nada publicado desde a edicao 5. Rascunhos pendentes de 4 a 14; a 14 usou
  P10 e P8. Preferir P4 ou P12 na 15 (sem P4 sobre bastidor interno, ver regra de nao postar
  bastidor).
- **Trava 7.** LinkedIn da 14 abre com sintagma nominal, X com numero.
- **Teto de numero na abertura (X)**: gasto na 14; os dois proximos posts de X nao abrem com numero.
- **Candidatos a vigiar.** (1) Titulo: a 14 saiu sem dois pontos; manter variado. (2) A frase de
  escopo "documentary review, not a hands-on test" e fixa por regra do CLAUDE.md, nao conta.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb. ProRes
  ja tem quatro usos; descansar ela.

---

## Notas da edicao 15, escritas em 2026-12-07

```
| 15 | artigo   | 2026-12-07 | A4 | F1 | -   | -     | 1 axenworks | nenhum |
| 15 | linkedin | AAAA-MM-DD | -  | -  | P6  | 1088  | sim         | nenhum |
| 15 | x        | AAAA-MM-DD | -  | -  | P7  | 517 (471 na contagem do X) | sim | nenhum |
```

- **Direto na main**, pela regra de 10/11: worktree limpa sobre `origin/main`, `npm run build` com
  verify-indexability passando (152 URLs no sitemap, 141 artigos), `site-health` sem bloqueio,
  push `dab413f` (rebase sobre 42b6c91, que outra rotina empurrou no meio). URL 200 em producao as
  10h21m53s UTC: https://openyourais.com/blog/5-week-skills-15-the-program-underneath/
  `id` art-205.
- **Indexacao NAO solicitada**: Claude in Chrome desconectado nesta execucao. O IndexNow do
  GitHub Actions roda no push; o sitemap leva o resto.
- **Abertura A4** (a pergunta sem resposta: o Resolve gratuito 21.1 ainda roda Python pelo menu
  Scripts?). Duas fontes divergem: a skill do AutoSubs diz que o menu roda em qualquer edicao; o
  README da davinci-resolve-mcp (commit 68b08b9, L66-L75) relata que no gratuito 21.1 o menu nao
  lista mais `.py`, so Lua, com base em um relato de usuario. **Fecho F1** (a duvida que ficou:
  quem avisa a skill quando o programa de baixo muda).
- **Eixo da semana: o programa de que cada skill depende** (Resolve, Codex/Google Flow, Chrome,
  jsDelivr/npm, Obsidian aberto). Eixo novo.
- **As cinco skills**: davinci-resolve-fusion, pasta `.agents/skills` do tmoroney/auto-subs
  (automacao); kaomei/stickman-video-director (video); JDhruv14/line-art-animation (web e
  animacao); ddkbs/sketchy (documento e diagrama); obsidianmd/obsidian-skills (organizacao).
  **Nenhuma do acervo**, decima primeira edicao seguida, mesmo motivo (direitos ou autoria).
- **Descartadas**: samuelgursky/davinci-resolve-mcp (e servidor MCP, usado so como fonte),
  bitwize-music-studio/claude-ai-music-skills (depende do Suno, pago), win4r/video-director e
  artemnovitckii/claude-animation-skills (repetiriam video em codigo), Storybloq (licenca nao
  identificada), heydamir/unslop (UI web, longe do audiovisual).
- **Um link para axenworks**, na ficha 3 (line-art-animation), `timecode-calculator`: o script de
  captura pede contagem de quadros, nao duracao. Sem autobiografia. ProRes descansou.
- **Vicios**: nenhum. Dois contrastes "X, not Y" do rascunho reescritos antes do build; o
  "documentary review, not a hands-on test" e frase obrigatoria de escopo.
- Snapshot unico: 2026-12-07, 10h13m00s a 10h13m02s UTC, `gh` autenticado. 21 URLs do artigo e a
  capa testadas entre 10h18m04s e 10h18m15s UTC, todas 200.
- Tom das cinco pegadinhas (trava 8): edicao paga, o runner externo e so Studio e o menu do
  gratuito 21.1 pode nao listar Python (Resolve); licenca, as 31 musicas sao CC BY 4.0 do Kevin
  MacLeod e 34 efeitos pedem credito (stickman); setup, "sem npm install" vale so para ler o kit,
  video pede npm, Chrome e FFmpeg (line-art); atualizacao sozinha, CDN na chat e npx no Code, com
  zip pinned so para a chat (sketchy); confiabilidade, a CLI sai com status 0 mesmo quando falha
  (obsidian). Cinco tons.
- **Regra do contador**: bateu em tudo que contei. 46 arquivos de classe do manual Fusion; 730
  efeitos + 44 transicoes = 774, 31 musicas, 85 stingers no catalog.json; 18 estilos na galeria
  (A1 a A9, B1 a B9); 4 modulos em `lib/`; 7 SKILL.md no obsidian-skills.
- **Comunidade**: Hacker News (Algolia, search_by_date) sem nenhuma historia das cinco; com filtro
  de data a API devolveu resposta nao JSON. Reddit recusou a requisicao automatizada.
- **Capa**: pessoa de fone num facho de luz, P&B. A primeira sorteada (photo-1766603065109) ja
  estava em uso na main (a pasta principal esta defasada, conferir sempre contra origin); a segunda
  (artista sozinho num palco) foi recusada por lembrar stand-up, claim banido.
- **Titulo**: "Five Claude Skills and the Program Each One Leans On", 52 caracteres. Descricao 158.
- **Posts**: em `internal/posts-edicao-15.md`, aguardando aprovacao. Nada agendado.

## Leitura das travas para a edicao 16

- **Aberturas.** A4 acabou de ser gasta: fora ate a 19. A3 fora ate a 18, A9 ate a 17 e
  obrigatoria ate a 19. A 16 sai de A1, A2, A5, A6, A7, A8 ou A10.
- **Fechos.** F1 fora ate a 18, F4 ate a 17. F3 volta na 16. A 16 sai de F2, F3, F5 ou F6.
- **Formatos de post**: publicados so a partir da 14 (P10, P8). Se os da 15 sairem, P6 e P7 ficam
  fora ate a 18. LinkedIn ainda deve um post abaixo de 400 caracteres na janela de cinco.
  X ainda deve um abaixo de 200.
- **Trava 7.** LinkedIn da 15 abre com verbo, X com nome proprio.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 1tb.

---

## Notas da edicao 16, escritas em 2026-12-14

```
| 16 | artigo   | 2026-12-14 | A6 | F5 | -   | -     | 1 axenworks | nenhum |
| 16 | linkedin | AAAA-MM-DD | -  | -  | P2  | 266   | sim         | nenhum |
| 16 | x        | AAAA-MM-DD | -  | -  | P3  | 174   | NAO         | nenhum |
```

- **Direto na main**, pela regra de 10/11: worktree limpa sobre `origin/main`, `npm run build` com
  verify-indexability passando (154 URLs no sitemap, 143 artigos), `site-health` sem bloqueio,
  push `5476bd7` (rebase sobre 5bc3c64, que outra rotina empurrou no meio). URL 200 em producao as
  10h18m11s UTC: https://openyourais.com/blog/5-week-skills-16-who-made-the-demo/
  `id` art-207 (art-206 ja existia na main, de outra rotina).
- **Indexacao solicitada no Search Console** as ~10h20 UTC; o painel confirmou "Indexacao
  solicitada". Os links diretos `/search-console/inspect?...` deram 404 com e sem `/u/0/`. Funcionou
  abrindo `https://search.google.com/search-console?resource_id=sc-domain:openyourais.com` e colando
  a URL no campo de inspecao do topo.
- **Abertura A6** (a recusa: banana3-25d-parallax, lida e deixada de fora porque a divisao em
  camadas e feita por um modelo de imagem embutido no Google Antigravity e a pagina nao diz o que
  faz esse passo no Claude Code). "Lida", nao "testada": nada foi instalado. **Fecho F5**
  (aforismo, primeira vez na coluna): o demo e o registro de uma rodada na maquina de quem fez.
- **Eixo da semana: quem ou o que fez o demo do README** (agente escrevendo shader, jogo pronto,
  modelo de imagem, a empresa autora, um desenho). Eixo novo.
- **As cinco skills**: make-the-film (video em codigo com som), papercraft (web e animacao),
  Visualize (documento, explicador interativo em HTML), Wrap Anything (video a partir de dados),
  walle (organizacao, limpeza de disco no macOS). **Nenhuma do acervo**, decima segunda edicao
  seguida, mesmo motivo (o que sobra esta travado por direitos ou autoria).
- **Descartadas**: maobao-ai/banana3-25d-parallax (virou a abertura), blotato/contentskills
  (presa a servico pago), itsthecsguy/ratchet (publico de dev), danielwh2/sprite-stacking e
  patch-gg/pixelfx (jogo em pixel art, longe do audiovisual; README baixado e nao lido a fundo),
  ibelick/skills (nao lida), Jaksenc/icon-design (repetiria a kubai-icons da 14),
  erkamyaman/unslop-anything (UI web), doorlessai/explainer-video (mesmo autor da stickman da 15,
  que mudou de kaomei para doorlessai; fica para outra semana).
- **Um link para axenworks**, na ficha 5 (walle), `how-many-hours-of-video-can-512gb-hold`,
  primeira vez da pagina. A pergunta nasce do disco cheio do notebook que tambem recebe os cartoes.
  Sem autobiografia.
- **Vicios**: nenhum. O unico "X, not Y" fora de citacao e a frase obrigatoria de escopo. Nove
  frases do rascunho foram corrigidas antes do build por passarem do que a fonte diz, entre elas:
  "os looks do banner vem da rota de GPU" (o README nao diz em que maquina o filme foi feito),
  "o jogo foi feito pelo autor ao longo do tempo" (nao esta escrito) e "Butter, a video company".
- Snapshot unico: 2026-12-14, 10h09m25s a 10h09m40s UTC, `gh` autenticado. 25 URLs do artigo e a
  capa testadas entre 10h17m02s e 10h17m15s UTC, todas 200.
- Tom das cinco pegadinhas (trava 8): hardware, GPU NVIDIA recomendada, 0,39 ms contra 66 ms por
  quadro, e som que o agente nao ouve (make-the-film); procedencia da vitrine, as imagens sao de um
  jogo pronto e de um modelo de imagem, e os prompts foram escritos depois (papercraft);
  verificacao, o cadastro de revisores humanos esta vazio e o recibo de custo le contadores do
  Codex (Visualize); destino dos dados, o ultimo passo leva a um zip do projeto no butter.video, e
  o export sai sem audio (Wrap Anything); seguranca, pasta de render de uma semana e 1 GB entra na
  lista, e o instalador baixa binario pronto e tira a quarentena (walle). Cinco tons.
- **Regra do contador**: bateu em tudo que contei. 57 linhas no SKILL.md do make-the-film; 5
  mundos (11 stills), 16 frames em `gallery/range` e 6 modulos em `assets/lib` no papercraft; 21
  sketches de referencia no Wrap Anything; 12 itens no showcase do Visualize (8 com licao, 4 so
  imagem) e 8 registros de revisao, todos `independent`.
- **Comunidade**: nenhuma busca no Hacker News nem no Reddit nesta execucao. Dito no bloco 5.
- **Capa**: equipe com camera e microfone num set, P&B (photo-1655401435639). O `--pick` roda na
  pasta principal, que esta defasada, e devolveu varias ja usadas; conferi cada uma contra todas
  as branches remotas. Recusadas: um artista sozinho no palco (lembra stand-up, claim banido), duas
  ruas a noite e um retrato com cigarro. Atencao: em zsh, lista de refs guardada em variavel nao se
  divide em palavras e o `git grep` devolve zero para tudo; usar a substituicao direta no comando.
- **Titulo**: "Who Made the Demo? Five Claude Skills, Read to the End", 54 caracteres. Descricao 150.
- **Posts**: em `internal/posts-edicao-16.md`, aguardando aprovacao. Nada agendado. Os da 15
  seguem aguardando tambem.

## Leitura das travas para a edicao 17

- **Aberturas.** A6 acabou de ser gasta: fora ate a 20. A4 fora ate a 19, A3 ate a 18. A9 volta na
  17 e e obrigatoria ate a 19. A 17 sai de A1, A2, A5, A7, A8, A9 ou A10.
- **Fechos.** F5 fora ate a 19, F1 ate a 18. F4 volta na 17. A 17 sai de F2, F3, F4 ou F6.
- **Formatos de post**: publicados so os da 14 (P10, P8). Rascunhos pendentes: 15 (P6, P7) e
  16 (P2, P3). Se os da 16 sairem, a trava 4 fica paga nas duas pontas de baixo (LinkedIn 266,
  X 174) e a trava 5 tambem (X sem link).
- **Trava 7.** LinkedIn da 16 abre com sintagma nominal, X com adverbio interrogativo.
- **Candidatos a vigiar.** (1) Titulo: a 15 e a 16 trazem "Five Claude Skills"; na 17, outra
  forma. (2) O bloco 5 abre ha tres edicoes com "I did not install or run any of the five"; e fato
  de escopo, mas vale variar a redacao.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 512gb e 1tb.

---

## Notas da edicao 17, escritas em 2026-12-21

```
| 17 | artigo   | 2026-12-21 | A9 | F4 | -   | -     | 0 axenworks | nenhum |
| 17 | linkedin | AAAA-MM-DD | -  | -  | P11 | 837   | sim         | nenhum |
| 17 | x        | AAAA-MM-DD | -  | -  | P5  | 407 (360 na contagem do X) | sim | nenhum |
```

- **Direto na main**, pela regra de 10/11: worktree limpa sobre `origin/main`, `npm run build` com
  verify-indexability passando (161 URLs no sitemap, 150 artigos), `site-health` sem bloqueio,
  push `0c0ec38`. URL 200 em producao as 10h18m07s UTC, no segundo teste (o primeiro, as
  10h17m41s, deu 404 porque o deploy nao tinha terminado):
  https://openyourais.com/blog/5-week-skills-17-something-only-you-have/
  `id` art-214 (maior na main antes: art-213).
- **Indexacao solicitada no Search Console** as ~10h19 UTC, pelo Chrome logado; o painel confirmou
  "Indexacao solicitada". Caminho que funcionou, igual ao da 16: abrir
  `https://search.google.com/search-console?resource_id=sc-domain:openyourais.com` e colar a URL
  no campo de inspecao do topo.
- **Abertura A9** (a entrada fria, dois paragrafos curtos e o bloco "How I checked"). Era
  obrigatoria ate a 19; a proxima obrigatoria cai ate a edicao 23. **Fecho F4** (regra pratica:
  escrever a unica coisa que a skill nao produz antes de instalar), numa secao "Before you install".
- **Eixo da semana: o que cada skill precisa que voce leve** (uma medida conhecida, a decisao de
  inicio e fim do movimento, um video que voce pode usar, uma conta com token, as fontes e o
  direito de usar). Eixo novo.
- **As cinco skills**: blender-anything (video e 3D, locacao filmada no celular vira cena no
  Blender), shot-director do repositorio cinematic-skills (pre-producao, lista de planos; a
  still-to-film entra como segunda skill do mesmo repositorio), reav (pesquisa e analise de
  referencia), design-taste (web), Ref-to-PPTX (documento). **Nenhuma do acervo**, decima terceira
  edicao seguida, mesmo motivo (o que sobra na classe A esta travado por direitos ou autoria).
- **Descartadas**: DASungta/mannequin-master (depende de geracao paga por referencia de video, e
  parte de trecho de filme alheio), lonely-dance-lab/viral-topic-distill (chave da Monid com link de
  indicacao), machina-exm/machinas-ugc-studio (API paga com link de indicacao),
  pengx17/live2d-forge (toolchain Pion e geracao de camadas; nicho longe do publico),
  michaelheina/threejs-cinematic-skill-for-agents e doorlessai/explainer-video (filme em codigo de
  novo; ficam para outra semana), clipy-recorder/codex-screen-recorder (so Codex),
  scrolltide/ai-studio-skill e konlu/story-studio (licenca "other", nao lidas).
- **Zero link para axenworks.** Nenhuma das cinco cria pergunta de cartao, bitrate ou peso de
  arquivo. Secao 6, regra 6.
- **Vicios**: nenhum. O unico "X, not Y" fora de citacao e a frase obrigatoria de escopo; a frase
  "A vocabulary buys precision, not a guaranteed first-try result" e citacao do arquivo da skill.
  Tres correcoes antes do build: numero de linha errado num link (dependency-lock L12 para L13),
  "duas das cinco em chines" (e uma so) e "written for Codex" (o README diz "para agentes como o
  Codex").
- Snapshot unico: 2026-12-21, 10h11m05s a 10h11m12s UTC, `gh` autenticado. 35 URLs do artigo e a
  capa testadas entre 10h16m43s e 10h17m02s UTC, todas 200.
- Tom das cinco pegadinhas (trava 8): medida e origem da tabela de precisao, cenas inventadas com
  marcas postas por script (blender-anything); licenca de peso de modelo, o script carrega o Depth
  Anything V2 Large e o aviso de uso nao comercial mora so no NOTICE (shot-director e
  still-to-film); direito sobre o video de referencia, o que um "pass" cobre e o som que fica
  desconhecido sem mandar o link ao Gemini (reav); conta e token de 90 dias, e ate onde copiar um
  site (design-taste); fontes nao inclusas e licenca de fonte por uso (Ref-to-PPTX). Cinco tons.
- **Regra do contador**: 22 movimentos (12 + 10) e 9 pares na shot-director, bateu. 561 familias
  (51 chinesas) e 671 (71) nas duas tabelas de fonte da Ref-to-PPTX, bateu nos quatro numeros.
  design-taste diz "274+" sites em 8 categorias; contei 321 entradas em `sites.json`, 8 categorias.
- **Idioma**: a Ref-to-PPTX e quase toda em chines. Entrou como fato no custo de instalar e no
  bloco "How I checked" (traducao minha), nao como pegadinha.
- **Comunidade**: Hacker News (Algolia, sem filtro de data) devolveu duas historias da
  blender-anything, de 18 e 20/12, com 4 e 3 pontos; nada relevante para as outras quatro. Com
  filtro de data a API devolveu resposta nao JSON. Reddit respondeu 403. Dito no bloco 5.
- **Capa**: auditorio vazio com palco sem ninguem, P&B (photo-1771911654347), primeira sorteada pelo
  `--pick` rodado na worktree atualizada, conferida contra todas as branches remotas e olhada antes
  de usar. Recusada: retrato de homem fumando. Sem performer no palco, nao encosta em stand-up.
- **Titulo**: "These Claude Skills Start With Something Only You Have", 54 caracteres, sem "Five
  Claude Skills", sem dois pontos, sem "What" e sem "check". Descricao 156.
- **Bloco 5** abre com outra redacao ("Whether any of the five works as described"), para quebrar
  a frase repetida nas tres edicoes anteriores.
- **Posts**: em `internal/posts-edicao-17.md`, aguardando aprovacao. Nada agendado. Os da 15 e da
  16 seguem aguardando tambem.

## Leitura das travas para a edicao 18

- **Aberturas.** A9 acabou de ser gasta: fora ate a 21, obrigatoria de novo ate a 23. A6 fora ate a
  20, A4 ate a 19. A3 volta na 18. A 18 sai de A1, A2, A3, A5, A7, A8 ou A10.
- **Fechos.** F4 acabou de ser gasto: fora ate a 20. F5 fora ate a 19. F1 volta na 18. A 18 sai de
  F1, F2, F3 ou F6.
- **Formatos de post**: publicados so os da 14 (P10, P8). Rascunhos pendentes: 15 (P6, P7),
  16 (P2, P3), 17 (P11, P5). Para a 18, preferir P1, P4, P9 ou P12.
- **Trava 4.** Se os da 16 sairem, as pontas de baixo ficam pagas (LinkedIn 266, X 174). O LinkedIn
  ainda deve um acima de 1.200 na janela 16 a 20.
- **Trava 7.** LinkedIn da 17 abre com verbo, X com determinante.
- **Candidatos a vigiar.** (1) Titulo: a 17 abre com "These Claude Skills"; na 18, outra forma.
  (2) Secao final com nome proprio para o fecho ("One rule for this week" na 11, "One line to keep"
  na 16, "Before you install" na 17): duas seguidas; na 18, fecho sem secao ou F3. (3) Licenca de
  peso de modelo ou de fonte como pegadinha: apareceu duas vezes nesta edicao; variar na 18.
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 512gb e 1tb.

---

## Notas da edicao 18, escritas em 2026-12-28

```
| 18 | artigo   | 2026-12-28 | A5 | F3 | -   | -     | 0 axenworks | nenhum |
| 18 | linkedin | AAAA-MM-DD | -  | -  | P9  | 1324  | NAO (link no 1o comentario) | nenhum |
| 18 | x        | AAAA-MM-DD | -  | -  | P1  | 449 (404 na contagem do X) | sim | nenhum |
```

- **Direto na main**, pela regra de 10/11: `npm run build` com verify-indexability passando (166 URLs
  no sitemap, 155 artigos), `site-health` sem bloqueio, push `a881ff9`. URL 200 em producao as
  10h13m27s UTC: https://openyourais.com/blog/5-week-skills-18-when-it-does-not-know/
  `id` art-219 (maior na main antes: art-218). O unico id repetido e o art-177, antigo.
- **Indexacao**: solicitada no Search Console pelo Chrome logado, ~10h15 UTC; o painel confirmou "Indexacao solicitada".
- **Abertura A5** (o objeto: a pagina do diario do Mark II com a mariposa colada, datada errada em
  1945 pelo museu da Marinha, segundo a legenda do Wikimedia Commons). **Fecho F3** (sem fecho).
- **Eixo da semana: o que cada skill faz quando nao sabe a resposta.** Eixo novo.
- **As cinco skills**: true-story-video (video documental), LiDAR to CAD (locacao e 3D), Resolui (som),
  collage-cover-design (design e web), last-1-year (organizacao, revisao do ano). **Nenhuma do
  acervo**, decima quarta edicao seguida, mesmo motivo (direitos ou autoria).
- **Fora desta vez, vistas so na lista de busca e nao lidas**: doorlessai/explainer-video,
  Romeoonchain/recut, vedantdhande04/matchcut-studio, fournarin/claymation, boraiks/illustrate,
  JLSteenwyk/iris, chen9965/skillblock. Candidatas para a 19.
- **Zero link para axenworks**, segunda edicao seguida.
- **Vicios**: nenhum. Uma frase corrigida antes do push (last-1-year pede amostra, nao "avisa").
- Snapshot unico: 2026-12-28, 10h09m54s UTC, `gh` autenticado. 24 URLs externas do artigo e da capa
  testadas ate 10h12m35s UTC, todas 200. As citacoes foram conferidas por script na linha do commit.
- Tom das cinco pegadinhas (trava 8): o filme pode sair menor que o pedido (true-story); cobertura de
  100% com metade dos trechos fora do limite (LiDAR); o agente nao ouve (Resolui); licenca
  desconhecida e descartada e gosto fica sem medir (collage); agenda e plano, e privacidade
  (last-1-year). Cinco tons.
- **Regra do contador**: tudo bateu. 288 quadros e 12 s no logbook; 77 de 154 trechos e 19,8 mm na
  parede leste do review.html; 110 eventos na Resolui; 13 layouts na collage; 17 pastas na
  last-1-year. Loudness da Resolui: README -16,5 LUFS, ffmpeg -16,4 no MP4 publicado.
- **Comunidade**: Hacker News sem nenhuma historia das cinco; Reddit respondeu 403. O site do
  Smithsonian tambem recusou (403). Dito no bloco 5.
- **Capa**: mariposa em macro, fundo preto (photo-1737682170996), via `--pick "moth"`. O `.env` so
  existe na pasta principal: rodar de la com `HERO_BLOG_DIR` apontando para a worktree.
- **Titulo**: "What a Claude Skill Should Say When It Doesn't Know", 51 caracteres. Descricao 146.
- **Posts**: em `internal/posts-edicao-18.md`, aguardando aprovacao. Os da 15, 16 e 17 constam aqui
  como pendentes; nao conferi no Postiz.

## Leitura das travas para a edicao 19

- **Aberturas.** A5 fora ate a 22, A9 ate a 21, A6 ate a 20. A4 volta na 19. A 19 sai de A1, A2, A3,
  A4, A7, A8 ou A10.
- **Fechos.** F3 fora ate a 21, F4 ate a 20. F5 volta na 19. A 19 sai de F1, F2, F5 ou F6.
- **Formatos de post**: rascunhos em P11/P5 (17) e P9/P1 (18). Para a 19, preferir P4, P8, P10 ou P12.
- **Trava 7.** LinkedIn da 18 abre com "Final de dezembro", X com nome proprio.
- **Candidatos a vigiar.** (1) O bloco "How I checked" comeca igual ha varias edicoes. (2) O campo
  "What it saves" repete "It replaces" nas cinco fichas; variar. (3) Titulo da 18 abre com "What".
- **Axenworks.** Paginas ainda nao usadas: braw, gopro, e as de 32gb a 2tb exceto 512gb e 1tb.
