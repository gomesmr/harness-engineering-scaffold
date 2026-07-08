---
name: processar-transcricao
description: Processa transcrições (vídeos do YouTube, conversas avulsas, reuniões) seguindo protocolo de 6 etapas — validação do resumo pré-transcrição quando houver, diagnóstico terminológico, transcrição limpa e completa, estruturação, análise de impacto e arquivamento opcional no mempalace. Use quando o usuário fornecer uma transcrição ou pedir para "processar" um vídeo, conversa ou reunião.
---

# Skill: processar-transcrição

> Processa transcrições seguindo o protocolo de 6 etapas, com integração opcional a um sistema de
> memória persistente (mempalace ou equivalente). Genérica para vídeos, lives, reuniões e
> conversas avulsas — não amarrada a um projeto ou contexto de trabalho específico.

---

## Quando invocar

- Usuário fornece uma transcrição (vídeo do YouTube, live, reunião, conversa avulsa) via raw do Gemini, YouTube/live, Whisper, ou texto livre
- Usuário pede para "processar" um vídeo, conversa ou reunião
- Arquivo novo aparece em `assets/transcripts/raw/`

---

## Etapa 0 — Carregar contexto (opcional, conforme o que existir)

Antes de abrir a transcrição, carregar o que estiver disponível — nenhum destes itens é pré-requisito bloqueante:

1. **Glossário (se existir):**
   Se `assets/glossario.md` já existir, ler como vocabulário canônico acumulado.
   Se ainda não existir, seguir sem ele — criar o arquivo só quando o primeiro termo recorrente justificar (ver Etapa 5).

2. **Sistema de memória persistente, se houver (mempalace ou equivalente):**
   **Nota:** trate a disponibilidade como incerta por padrão — verifique se as ferramentas relevantes existem no ambiente atual antes de assumir. Se não estiverem acessíveis, pular este item inteiro — Etapas 3 e 6 também se tornam opcionais nesse caso.
   Se disponível, para cada pessoa mencionada na transcrição, consultar o sistema pelo nome antes de assumir que é alguém novo.

3. **Contexto preparatório (só se for reunião com agenda prévia):**
   Verificar se existe um documento de pauta associado em `assets/transcripts/` (pauta → ata). Vídeos do YouTube e conversas avulsas normalmente não têm — nesse caso, pular este item.

**Saída:** contexto carregado na memória de trabalho (o que existir). Não produz arquivo.

---

## Etapa 1 — Validação do resumo pré-transcrição + Diagnóstico terminológico

Transcrições do Gemini incluem um resumo pré-processado (antes da transcrição propriamente dita)
com título, pontos principais, próximas etapas e detalhes. Esse resumo é uma **hipótese a validar**,
não uma fonte confiável. Transcrições de YouTube/Whisper geralmente não têm esse resumo — nesse caso, esta etapa se resume a 1b-1d.

### 1a. Validação do resumo Gemini (quando houver)

**Escopo da validação: TODAS as seções pré-transcrição geradas pelo Gemini.** O raw do Gemini tipicamente contém três blocos antes da transcrição: **Resumo** (parágrafos descritivos), **Próximas etapas** (action items) e **Detalhes** (bullet points com timestamps). Os três blocos fazem parte do resumo Gemini e **todos devem ser validados**. Cada bullet da seção "Detalhes" é uma afirmação independente — tratar como linha separada na tabela de validação. Ignorar qualquer bloco é falha de cobertura. (Origem: incidente 2026-06-25 — seção "Detalhes" continha 13 bullet points; apenas os parágrafos do bloco "Resumo" foram validados, os 13 bullets foram silenciosamente ignorados. A instrução anterior dizia "para cada afirmação do resumo" sem enumerar os blocos, permitindo interpretação restrita.)

Para cada afirmação de qualquer bloco pré-transcrição, cruzar com a transcrição e classificar:

| Status | Significado |
|---|---|
| Confirmado | Evidência factual encontrada na transcrição |
| Parcial | Mencionado, mas com nuance diferente |
| Sem suporte | Não encontra correspondência na transcrição |
| Contradito | Transcrição diz algo diferente |

**Saída:** tabela de validação cobrindo **todos os blocos** do resumo pré-transcrição, quando existir. Nenhuma afirmação de nenhum bloco deve entrar nos artefatos downstream sem status "Confirmado" ou "Parcial" com ressalva explícita.

### 1b. Nomes próprios deformados
- Pessoas (nome errado, parcial, ou fonético)
- Ferramentas/produtos (transcrição fonética de nomes técnicos)
- Siglas expandidas incorretamente

### 1c. Termos sem contexto claro
- Siglas que aparecem sem definição
- Termos novos não presentes no glossário (nem no mempalace, se disponível)
- Palavras que parecem corretas mas não fazem sentido no contexto

**Para cada termo listado aqui, declarar explicitamente:**
- O que a transcrição diz (verbatim)
- O que NÃO se sabe (tipo, definição, relação com outros termos)
- Se o contexto é suficiente para definir ou se é necessário perguntar ao usuário

**Termos listados na 1c com contexto insuficiente NÃO podem receber definição fabricada nas etapas seguintes.** Se chegarem à Etapa 5 sem resolução, perguntar ao usuário antes de escrever no glossário. (Origem: incidente 2026-05-20 — termo fabricado sem base na transcrição.)

### 1d. Termos genuinamente ambíguos
- Casos onde o áudio é necessário para resolver
- Registrar como `[?]` em vez de assumir

**Saída:** lista de problemas (1b-1d), separada por categoria, ANTES de qualquer edição.

---

## Etapa 2 — Resolução e arquivo processado

### Convenção de pastas

```
assets/transcripts/
├── YYYY-MM-DD_nome.md           # Pauta → Ata (só quando for reunião com agenda prévia)
├── raw/                          # Originais intocáveis — NUNCA editar
│   └── [nome original].md
└── processed/                    # Transcrição limpa e anotada
    └── YYYY-MM-DD_ref.md
```

**Regras:**
- `raw/` é **read-only**. Nenhum arquivo dentro de `raw/` pode ser editado, renomeado ou movido.
- `processed/` fica no mesmo nível de `raw/`. Se não existir, **criar antes de processar**.
- Nome do arquivo processado: `YYYY-MM-DD_[referência-ao-original].md`
- O documento de pauta/ata (quando aplicável) fica no nível `assets/transcripts/`, separado da transcrição processada.

### Conteúdo do arquivo processado

O arquivo processado tem **dois componentes obrigatórios**, qualquer que seja a fonte (Gemini, YouTube/live, Whisper, texto livre):

1. **Transcrição limpa e completa (sanitizada) — ENTREGÁVEL OBRIGATÓRIO E NÃO-NEGOCIÁVEL.** O corpo **integral** da transcrição, do início ao fim do evento, turno a turno, com:
   - maneirismos de fala removidos ("né", "tá", "eh", "ó", "pô", "tipo", "assim", falsas partidas, repetições, gaguejos);
   - correções terminológicas aplicadas **inline** (forma canônica + `[inferido]`; `[?]` nos irresolvidos — ver "Resolução de termos");
   - **100% do conteúdo substantivo preservado — é sanitização, NÃO resumo.** Nenhum conteúdo é cortado; apenas o ruído de fala é limpo;
   - turnos de fala identificados (quem fala) e marcadores de tempo `[mm:ss]` como âncora ao raw;
   - audiodescrições e ruído de moderação podem ser condensados entre colchetes (não são substância da fala);
   - afirmações factuais duvidosas do palestrante preservadas, mas **marcadas como não verificadas** (não promover a fato).

2. **Camada de anotação/validação conforme a fonte** (complementar — NUNCA substitui a transcrição limpa):
   - **Fonte Gemini:** o resumo Gemini preservado, com rótulo de validação por afirmação (`[Confirmado]` / `[Parcial]` / `[Sem suporte]` / `[Contradito]`).
   - **Fonte YouTube/live com bloco de metadados (Luma etc.):** validar o bloco de metadados contra a transcrição (mesma tabela de status).
   - **Fonte sem resumo prévio (YouTube automático, Whisper, texto livre):** camada de anotação é opcional — pode conter apenas observações estruturais (timestamps, tópicos, citações relevantes para o estudo).
   - Análise opcional (estrutura por timestamps, conexões com o material de estudo, citações, implicações) é bem-vinda, mas **não conta** como a transcrição limpa.

> **Guardrail — a transcrição limpa é o entregável que mais se esquece.** O agente tende a produzir só a camada analítica (resumo, estrutura, conexões) e **pular a transcrição limpa completa**. Isso é falha de entrega: um arquivo processado SEM a transcrição limpa integral está **incompleto**, mesmo que a análise esteja excelente. Para vídeos/eventos longos, produzir a transcrição **em etapas** (bloco a bloco, relendo o raw antes de limpar cada trecho) para garantir completude e fidelidade. (Origem: reincidência em 2026-05-28 e 2026-05-29 — dois processamentos entregues só com a camada analítica; usuário apontou nas duas vezes.)

### Resolução de termos

| Tipo | Ação |
|---|---|
| Termo presente no glossário/mempalace | Substituir pela forma canônica |
| Termo novo confirmável pelo contexto | Substituir + adicionar ao glossário |
| Termo ambíguo resolvível pelo contexto | Substituir com nota `[inferido]` |
| Termo genuinamente ambíguo | Manter como `[?termo original?]` |

**Regra:** nunca inventar. Se não é possível resolver com confiança, marcar como ambíguo.
Isso inclui: não inferir associações entre conceitos mencionados na mesma conversa a menos que o falante explicite a conexão. (Origem: incidente 2026-05-20 — agente conectou dois conceitos sem evidência factual.)

### Relação com o documento de pauta/ata (só quando for reunião)

Pauta e ata são o **mesmo documento** em fases diferentes do ciclo de vida — mas esse conceito só se aplica a **reuniões com agenda prévia**. Vídeos do YouTube, lives e conversas avulsas não têm pauta e não precisam de um documento associado; o arquivo processado (Etapa 2) já é o entregável completo para esses casos.

Quando for reunião:
- **Se o documento já existe** (criado antes da reunião como pauta): **preencher** as seções vazias (discussões, decisões, action items) com base no conteúdo do arquivo processado. O documento passa de pauta a ata.
- **Se o documento não existe**: **criar retroativamente** antes de prosseguir, preenchendo todas as seções com base na transcrição. Registrar no cabeçalho que a ata foi gerada a posteriori.

O processado é a fonte; a ata (quando existir) é a síntese estruturada.

---

## Etapa 3 — Estruturação

Com a transcrição limpa, extrair:

- **Participantes/interlocutores confirmados** — quem falou (não apenas quem foi anunciado)
- **Decisões ou conclusões relevantes** — o que, por quem, justificativa
- **Ações definidas** (se houver) — quem, o que, prazo
- **Informações novas** — fatos ou conceitos não conhecidos antes
- **Perguntas abertas** — o que ficou sem resposta

**Cruzamento com mempalace (se disponível — ver Etapa 0):**

```
mempalace_search(query="<resumo da decisão ou conceito>", wing="<wing atual>", limit=2)
```

Marcar explicitamente: "NOVO" (não existia) ou "ATUALIZA" (complementa/contradiz algo existente).

---

## Etapa 4 — Análise

Responder:

1. O que este conteúdo muda ou acrescenta no que eu já sabia?
2. Quais decisões ou conceitos são relevantes para o estudo em andamento?
3. Quais informações devem ser propagadas para outros documentos (ex.: `PLAN.md`, `IMPLEMENT.md`)?
4. Quais novos termos devem ir para o glossário?

---

## Etapa 5 — Atualização de artefatos

| Artefato | Quando atualizar | Nota |
|---|---|---|
| `assets/glossario.md` | Sempre que um termo novo for confirmado | **Fonte canônica** — atualizar aqui primeiro, mempalace depois (Etapa 6c, se disponível). Se o arquivo ainda não existir, criar na primeira vez que houver termo a registrar. **CHECKPOINT:** antes de escrever a definição, verificar se a transcrição fornece contexto suficiente. Se o termo veio da Etapa 1c sem resolução, **perguntar ao usuário** — não fabricar. |
| Documento de pauta/ata | Só quando for reunião — preencher seções pós-reunião (ou criar retroativamente) | |
| `IMPLEMENT.md` | Quando houver decisão arquitetural ou de processo | |

---

## Etapa 6 — Arquivar em memória persistente (opcional — depende de disponibilidade)

**Esta etapa inteira depende de um sistema de memória persistente estar disponível e configurado
na sessão atual.** Se não estiver, **pular a Etapa 6 e concluir o processamento normalmente** —
ela não é bloqueante para o resto do protocolo.

Se o seu harness incluir uma skill de registro estruturado (ex.: uma que garanta a tupla
conteúdo verbatim + papel/contexto antes de gravar), passe por ela em vez de gravar diretamente —
mesmo princípio do guardrail "todo drawer novo tem envelope" registrado em `core/GUARDRAILS.md`
de projetos que usam mempalace. Este scaffold não inclui essa skill por padrão; adicione a sua
se for adotar um sistema de memória persistente.

Resumo do que arquivar, se a etapa for executada:
- **Decisões/conclusões relevantes** (Etapa 3) → registro com papel "evidência"
- **Fatos novos discretos** (pessoas, conceitos, relações) → fato no grafo de conhecimento, se houver
- **Termos novos do glossário** (se `assets/glossario.md` foi atualizado na Etapa 5) → registro com papel "insumo"

---

## Checklist rápido

```
[ ] Etapa 0: Contexto carregado (o que existir: glossario.md, mempalace se disponível, documento de pauta se for reunião)
[ ] Etapa 1a: Resumo pré-transcrição validado contra a transcrição, quando houver — TODOS os blocos, cada bullet como linha na tabela
[ ] Etapa 1b-d: Diagnóstico terminológico feito ANTES de qualquer análise
[ ] Etapa 2 — TRANSCRIÇÃO LIMPA E COMPLETA escrita (corpo integral sanitizado, sem resumir) — entregável obrigatório, não-pulável
[ ] Etapa 2 — camada de anotação conforme a fonte (pode ser mínima se não houver resumo prévio); raw/ intocado; documento de pauta/ata existe/criado (só se for reunião)
[ ] Etapa 3: Decisões/conceitos, ações, info nova extraídas (cruzadas com mempalace se disponível)
[ ] Etapa 4: Análise de impacto respondida
[ ] Etapa 5: Artefatos downstream atualizados (glossario.md, IMPLEMENT.md quando aplicável)
[ ] Etapa 6 (se mempalace disponível): drawers criados com envelope confirmado
```

**A sessão não está encerrada enquanto a transcrição limpa e completa (Etapa 2) não existir no arquivo processado.** A Etapa 6 não bloqueia o encerramento quando o mempalace não estiver disponível.

---

## Convenções

- Comunicação e documentos em **português brasileiro**
- Acentuação obrigatória em todo texto produzido
- Dias da semana verificados computacionalmente antes de escrever
- Decisões registradas com raciocínio (não apenas o que, mas por quê)
- `IMPLEMENT.md` é append-only

---

*Versão do scaffold: genérica, sem histórico específico de um projeto — adaptada de uma skill
originalmente desenvolvida e refinada ao longo de vários incidentes reais de processamento de
transcrição (nomes deformados, termos fabricados, camada analítica entregue sem a transcrição
limpa). Ao adotar este scaffold, mantenha o próprio changelog de incidentes em `IMPLEMENT.md`.*
*Tags: `#skill` `#transcricao` `#protocolo` `#memoria-persistente` `#glossario`*
