# harness-engineering-scaffold

> Um ponto de partida portável para aplicar **harness engineering** a qualquer projeto onde um
> agente de IA (Claude Code ou equivalente) trabalha sobre documentos e decisões, não só código.

## O que é harness engineering

Um agente de IA sem estrutura ao redor pode fazer qualquer coisa. Com um harness — o conjunto de
contexto, instruções, memória e mecanismos de verificação que envolve o agente — ele faz as coisas
certas, de forma repetível, mesmo em sessões longas ou entre pessoas diferentes trabalhando no
mesmo projeto.

Escrevi sobre o conceito, com cinco fontes e oito ideias-chave, aqui:
[Harness Engineering ou como domar agentes de IA](https://www.linkedin.com/pulse/harness-engineering-ou-como-domar-agentes-de-ia-em-cinco-gomes-eldif).

Este repositório é a parte prática: o que eu efetivamente uso, extraído do meu próprio projeto de
harness engineering em uso real — não um exemplo teórico.

## O que tem aqui

```
harness-engineering-scaffold/
├── core/
│   ├── README.md              # O que é core/, o ritual de bootstrap, o hábito de promoção de lições
│   ├── GUARDRAILS.md          # Convenções + guardrails comportamentais + regras de git — fonte canônica
│   ├── HARNESS_CHECKLIST.md   # Checklist de revisão periódica do harness (não das tarefas, do harness em si)
│   └── PROFILE.md             # Template vazio — perfil do usuário, só fatos confirmados, nunca inferência
└── .claude/
    └── skills/
        └── processar-transcricao/SKILL.md   # Exemplo de skill portável: protocolo de 6 etapas para processar transcrições
```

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

1. Copie a pasta `core/` inteira para a raiz do seu projeto.
2. Copie `.claude/skills/` para a raiz do seu projeto (o Claude Code exige esse caminho exato para
   descobrir skills automaticamente).
3. No `AGENTS.md` (ou equivalente) do seu projeto, adicione logo no início: "Ler `core/GUARDRAILS.md`
   antes de qualquer tarefa — guardrails e convenções portáveis, fonte canônica."
4. Registre, no log de decisões do seu projeto, de qual commit deste scaffold você copiou o `core/`
   — uma âncora simples já é suficiente para saber a partir de qual estado o seu projeto nasceu.
5. Construa a estrutura local do seu projeto livremente (identidade, plano, log de decisões) —
   isso não é portável, é específico do seu contexto.
6. Preencha `core/PROFILE.md` com seus próprios fatos confirmados, um por vez, com a data da
   confirmação — nunca com inferência do agente.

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
