# harness-engineering-scaffold

> Um ponto de partida portável para aplicar **harness engineering** a qualquer projeto onde um
> agente de IA (Claude Code ou equivalente) trabalha sobre documentos e decisões, não só código.

## O que é harness engineering

Um agente de IA sem estrutura ao redor pode fazer qualquer coisa. Com um harness, o conjunto de
contexto, instruções, memória e mecanismos de verificação que envolve o agente, ele faz as coisas
certas, de forma repetível, mesmo em sessões longas ou entre pessoas diferentes trabalhando no
mesmo projeto.

Escrevi sobre o conceito, com cinco fontes e oito ideias-chave, aqui:
[Harness Engineering ou como domar agentes de IA](https://www.linkedin.com/pulse/harness-engineering-ou-como-domar-agentes-de-ia-em-cinco-gomes-eldif).

Este repositório é a parte prática: o que eu efetivamente uso, extraído do meu próprio projeto de
harness engineering em uso real — não um exemplo teórico.

## O que tem aqui

```
harness-engineering-scaffold/
├── prompt_zero.md              # Cole um prompt no seu agente e ele te entrevista — caminho recomendado
├── core/
│   ├── README.md              # O que é core/, o ritual de bootstrap, o hábito de promoção de lições
│   ├── GUARDRAILS.md          # Convenções + guardrails comportamentais + regras de git — fonte canônica
│   ├── HARNESS_CHECKLIST.md   # Checklist de revisão periódica do harness (não das tarefas, do harness em si)
│   └── PROFILE.md             # Template vazio — perfil do usuário, só fatos confirmados, nunca inferência
├── local-template/
│   ├── AGENTS.md               # Esqueleto pronto pra preencher — instruções operacionais do SEU projeto
│   ├── VESTIBULO.md            # Esqueleto — documento de origem/identidade do SEU projeto
│   ├── PLAN.md                 # Esqueleto — objetivos e milestones do SEU projeto
│   └── IMPLEMENT.md            # Esqueleto — log de decisões do SEU projeto, com um exemplo preenchido
└── .claude/
    └── skills/
        └── processar-transcricao/SKILL.md   # Exemplo de skill portável: protocolo de 6 etapas para processar transcrições
```

`core/` é o que é **portável** (mesmo texto em qualquer projeto). `local-template/` e
`prompt_zero.md` são duas formas de preencher o que é **específico do seu projeto** — escolha
uma (ver "Como usar" abaixo).

Cada arquivo tem sua própria razão de existir documentada dentro dele — origem, incidente que
motivou a regra (quando houver), e critério explícito de quando remover. Nada aqui é dogma
permanente; é o que funcionou até agora, sujeito a revisão.

**Dependência opcional:** se for usar o skill `processar-transcricao` para extrair transcrições
de vídeos do YouTube, ele espera uma tool de extração — o servidor MCP que eu uso para isso é
[`youtube-transcript-mcp`](https://github.com/gomesmr/youtube-transcript-mcp), repo separado
(não incluído aqui, porque este scaffold é documentação/metodologia, não código de aplicação).
Sem ele, o skill continua funcionando normalmente para transcrições de outras fontes (Whisper,
texto livre, etc.) — só a etapa de extração automática do YouTube fica indisponível.

## Como usar

Assumindo que você já tem (ou está criando) uma pasta pro seu projeto, com um agente de IA
(Claude Code ou equivalente) rodando nela:

**1. Copie `core/` inteira, `.claude/skills/` e `prompt_zero.md`** para a raiz do seu projeto.

**2. Cole este prompt no seu agente** (é o mesmo bloco que está em `prompt_zero.md`, sob o
heading "👉 Cole isto no seu agente" — procure por esse emoji se estiver navegando o arquivo
direto em vez de copiar daqui):

```text
Acesse o arquivo prompt_zero.md na raiz deste projeto e me ajude a preencher a configuração
inicial. Se eu não quiser responder alguma pergunta, pule para a próxima sem insistir. No final,
escreva os arquivos reais com o que foi preenchido, e guarde um log de tudo que foi preenchido e
do que foi pulado.
```

O agente vai te entrevistar em blocos curtos (identidade do projeto, origem, permissões de
escrita, primeiro objetivo, perfil), escrever `AGENTS.md`, `VESTIBULO.md`, `PLAN.md` e
`core/PROFILE.md` a partir das respostas, e fechar com a primeira entrada de `IMPLEMENT.md`
registrando o que foi preenchido e o que ficou pendente. Pode pular qualquer pergunta — nada é
inventado no seu lugar.

**Prefere preencher na mão, sem conversa com o agente?** Use `local-template/` em vez de
`prompt_zero.md` — os mesmos 4 arquivos, como esqueleto direto, com `[PREENCHA: ...]` marcando
onde entra cada coisa. Copie pra raiz do seu projeto e edite você mesmo.

Ver `core/README.md` para o raciocínio completo por trás desse ritual (a analogia com o modelo
core/contrib do Drupal, e o hábito de promoção de lições de volta para o `core/`).

## Princípio central

O `core/` existe para ser vendorizado (copiado), não referenciado em tempo de execução. Cada
projeto que nasce dele fica independente e portátil — ao custo de não haver atualização
automática. Lições genuinamente genéricas descobertas em qualquer projeto derivado devem ser
promovidas de volta para cá, não mantidas só localmente; é assim que este scaffold continua
representando o melhor e mais atual estado do método, em vez de congelar no dia em que foi
copiado.

## Licença

MIT — ver [LICENSE](LICENSE). Use, copie, modifique e redistribua livremente.
