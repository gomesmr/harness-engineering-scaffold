---
title: AGENTS.md
summary: [PREENCHA: uma linha resumindo o que este arquivo cobre — instruções operacionais pro agente]
tags: [instrucoes, agente, permissoes]
updated: [PREENCHA: YYYY-MM-DD de hoje]
---

# AGENTS.md

> Instruções para agentes de IA trabalhando neste repositório.
> Ler antes de qualquer tarefa, **junto com `core/GUARDRAILS.md`** (guardrails e convenções
> portáveis — fonte canônica, não duplicada aqui).

---

## Visão geral do projeto

[PREENCHA — 2-4 frases respondendo:
- O que este projeto É (uma frase seca, sem embromation)
- O agente trabalha sobre código, documentos, ou os dois?
- Existe algum "vestíbulo"/documento de origem? Se sim, cite aqui: "Ver VESTIBULO.md para a
  origem do projeto."]

Exemplo real (do próprio harness/, adapte pro seu contexto — não copie literalmente):
> "`harness/` é um meta-projeto de aprendizado e aplicação de harness engineering. Este
> projeto não tem código — o agente opera sobre documentos: planos, logs de decisão, sínteses."

---

## Estrutura do repositório

[PREENCHA — uma árvore de pastas real do SEU projeto, tipo:]

```
seu-projeto/
├── AGENTS.md                  # Este arquivo
├── VESTIBULO.md                # (ou equivalente) — identidade/origem do projeto
├── PLAN.md                     # Objetivos e milestones ativos
├── IMPLEMENT.md                # Log de decisões
├── core/                       # Vendorizado deste scaffold — não editar direto, ver core/README.md
└── .claude/skills/              # Vendorizado deste scaffold
```

> Regra do `core/GUARDRAILS.md`: sempre que criar uma pasta nova, atualizar esta árvore no
> mesmo commit — ela precisa refletir o estado real, não um plano aspiracional.

---

## Convenções, guardrails e git

`core/GUARDRAILS.md` é a fonte canônica — este projeto o segue integralmente, sem cópia local
do conteúdo. [Se o seu projeto também usa Spec-Driven Development / spec-kit, adicione:]
`core/SDD_GUARDRAILS.md` também se aplica.

---

## Permissões de escrita

[PREENCHA — este é o bloco mais importante pro agente saber o que pode fazer sem perguntar.
Copie a estrutura abaixo e substitua os exemplos pelos do seu projeto.]

### Permitido sem instrução explícita

- Criar e editar arquivos em [PREENCHA: quais pastas/tipos de arquivo]
- Atualizar `IMPLEMENT.md` com novas entradas de log
- [PREENCHA: mais itens específicos do seu projeto]

### Restrito — perguntar antes de proceder

- [PREENCHA: o que é sensível demais pro agente decidir sozinho — ex.: mudar schema de banco
  de produção, alterar infraestrutura, editar a constituição do projeto se usar spec-kit]

### Obrigatório

- [PREENCHA: regras que não são opcionais — ex.: "dado sensível nunca em log de texto claro"]

### Não permitido

- [PREENCHA: linhas vermelhas explícitas]

---

## Gates de verificação

Antes de considerar qualquer tarefa concluída:

- [ ] O documento criado ou editado é consistente com `PLAN.md` e `IMPLEMENT.md`?
- [ ] Decisões relevantes foram registradas no `IMPLEMENT.md`?
- [ ] O escopo da escrita está dentro das permissões acima?

Revisão periódica do harness (meta-verificação):

- [ ] No início de cada sessão, ler a última linha do `core/HARNESS_CHECKLIST.md`
  (`*Sessões desde última revisão: N*`), incrementar N e salvar.

Antes de qualquer `git commit`: seguir as regras de `core/GUARDRAILS.md` (seção Git).

---

## Escalação

Se surgir uma decisão fora do escopo permitido, parar e descrever o bloqueio claramente em vez
de assumir.
