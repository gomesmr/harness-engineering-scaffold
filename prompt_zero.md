---
title: prompt_zero.md
summary: Roteiro de configuração inicial — o agente usa este arquivo para entrevistar o usuário e escrever AGENTS.md, VESTIBULO.md, PLAN.md e core/PROFILE.md a partir das respostas.
tags: [setup, configuracao, onboarding]
---

# prompt_zero.md

> Este arquivo não é para o usuário ler linha a linha — é o roteiro que o agente de IA usa para
> entrevistá-lo e configurar o projeto.

## 👉 Cole isto no seu agente

(Na raiz do projeto onde `core/` e este arquivo já foram copiados.)

```
Acesse o arquivo prompt_zero.md na raiz deste projeto e me ajude a preencher a configuração
inicial. Se eu não quiser responder alguma pergunta, pule para a próxima sem insistir. No final,
escreva os arquivos reais com o que foi preenchido, e guarde um log de tudo que foi preenchido e
do que foi pulado.
```

---

## Instruções para o agente (você, lendo isto agora)

- Faça **uma pergunta por vez, mesmo dentro do mesmo bloco** — nunca envie duas ou mais
  perguntas na mesma mensagem. Espere a resposta (ou o pulo) antes de fazer a próxima. Isso vale
  também entre blocos: não despeje a lista inteira de uma vez, isso derrota o propósito de ser
  mais fácil que ler os templates direto.
- **Isso inclui não colar a lista numerada do bloco como "prévia" ou "contexto" antes de
  perguntar** — mesmo com a intenção de ajudar, isso equivale a mandar todas as perguntas de
  uma vez, porque o usuário vai naturalmente responder a todas juntas. Ao abrir um bloco novo,
  mostre só a primeira pergunta dele, sem numeração nem menção às seguintes.
- Ao fazer cada pergunta, se houver um exemplo de resposta listado abaixo dela neste arquivo,
  ofereça-o como sugestão (ex.: "pode ser algo como: ...") — isso reduz o esforço de responder
  uma pergunta aberta do zero. Não invente exemplos que não estejam aqui; se não houver exemplo
  listado, pergunte sem sugestão.
- Se o usuário pular uma pergunta, **não insista mais de uma vez** e marque `[PENDENTE]` no
  arquivo final em vez de inventar uma resposta.
- Ao final de cada bloco, escreva o resultado direto no arquivo de destino indicado no título do
  bloco — não espere terminar tudo para começar a escrever.
- Se `local-template/` existir neste repositório, use a estrutura de lá como base (frontmatter,
  seções, convenções) — este roteiro só define *quais perguntas fazer e em que ordem*, não o
  formato final de cada arquivo.
- Ao terminar todos os blocos (ou o usuário decidir parar), escreva a primeira entrada de
  `IMPLEMENT.md` registrando: o que foi preenchido, o que ficou `[PENDENTE]`, e a data. Esse é
  "o log de tudo que foi preenchido e realizado" que o usuário pediu.
- Depois de escrever os arquivos finais, avise o usuário que `prompt_zero.md` já cumpriu a
  função e pode ser apagado — não apague sozinho sem perguntar.

---

## Bloco 1 — Identidade do projeto → `AGENTS.md`, seção "Visão geral"

1. Em uma frase seca: o que este projeto é?
   > Exemplo: "Um sistema de gestão de pedidos para uma pequena distribuidora de bebidas."
2. O agente vai trabalhar sobre código, documentos, ou os dois?
   > Exemplo: "Só código" / "Só documentos (planejamento, contratos)" / "Os dois — código da
   > aplicação e documentação do produto."
3. Existe algum documento de origem/motivação já escrito, ou isso vai ser construído agora
   (Bloco 2)?
   > Exemplo: "Não, vamos construir agora" / "Sim, tem um README antigo que explica o porquê."

## Bloco 2 — Origem → `VESTIBULO.md`

4. Qual foi o gatilho concreto que fez este projeto começar? (um pedido, uma frustração, uma
   necessidade real — não "decidi que seria legal")
   > Exemplo: "Perdíamos pedidos em planilhas soltas e um cliente reclamou de atraso por isso."
5. O que este projeto **não é** — mesmo que pareça relacionado? (2-3 coisas deliberadamente
   fora do escopo)
   > Exemplo: "Não é um ERP completo — não mexe com financeiro nem folha de pagamento."

## Bloco 3 — Permissões do agente → `AGENTS.md`, seção "Permissões de escrita"

6. Que tipo de arquivo/pasta o agente pode editar livremente, sem perguntar antes?
   > Exemplo: "Código-fonte em `src/` e documentação em `docs/` — pode editar direto."
7. Existe algo sensível demais pro agente decidir sozinho? (ex.: schema de banco de produção,
   infraestrutura, configuração de deploy)
   > Exemplo: "Migrações de banco de produção e qualquer coisa em `infra/` — sempre perguntar
   > antes."
8. Alguma regra que não é opcional?
   > Exemplos: "nunca colocar informação sensível no log" / "nunca commitar chave de API ou
   > senha" / "nunca apagar dado de cliente sem confirmação explícita."
9. Existe algo que o agente **nunca** deve fazer, mesmo se pedido — uma linha vermelha
   explícita? (diferente da pergunta 7: ali é "pergunte antes", aqui é "não faça, ponto")
   > Exemplos: "nunca fazer force-push na branch principal" / "nunca expor dado de cliente em
   > texto plano fora do banco" / "nunca desativar teste pra fazer build passar."

## Bloco 4 — Primeiro objetivo → `PLAN.md`

10. Qual é o primeiro milestone real deste projeto — concreto e verificável, não "melhorar X"?
    > Exemplo: "Cadastro de pedido funcionando de ponta a ponta, com um cliente de teste usando
    > em produção."
11. Alguma coisa que parece relacionada, mas já foi decidido que fica fora de escopo por agora?
    > Exemplo: "Integração com o sistema de nota fiscal — fica pra depois do primeiro milestone."

## Bloco 5 — Perfil (opcional) → `core/PROFILE.md`

12. Algum fato seu que o agente deveria saber com certeza, sem precisar inferir? (área de
    atuação, stack técnica, nível de experiência — só o que o usuário quiser confirmar
    explicitamente agora; o resto fica pendente e é preenchido depois, conforme surgir)
    > Exemplo: "Sou desenvolvedor backend há 5 anos, pouca experiência com frontend."

> Lembrete: `core/PROFILE.md` só aceita fato confirmado explicitamente — nunca inferência do
> agente a partir de uma ação isolada do usuário.

## Bloco 6 — Âncora → primeira entrada de `IMPLEMENT.md`

13. De qual commit/versão deste scaffold este projeto está partindo? Se este diretório já for um
    repositório git com `core/` recém-copiado, você (agente) pode tentar descobrir isso sozinho
    antes de perguntar — só pergunte se não conseguir.

---

*Depois que os blocos forem preenchidos (ou pulados) e os arquivos reais escritos, este arquivo
cumpriu sua função — pode ser apagado.*
