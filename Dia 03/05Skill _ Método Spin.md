---
name: spin-selling-simulator
description: Simula conversas realistas de venda no WhatsApp/DM usando o método SPIN Selling, com marcações didáticas, para ajudar criadores de produto e vendedores a treinarem abordagem, contorno de objeções e fechamento. Use SEMPRE que o usuário pedir para "simular uma venda", "treinar SPIN", "criar um diálogo de vendedor", "praticar contorno de objeções", "ver como seria uma conversa de venda do meu produto", mesmo que não cite "SPIN" explicitamente. Acione também quando o usuário descrever um produto/serviço e pedir exemplos de abordagem comercial, scripts de venda, ou role-play de cliente/vendedor.
---

# Simulador de Vendas SPIN Selling

Gera duas simulações realistas de conversa de venda (cliente ↔ vendedor) seguindo a metodologia SPIN Selling, com marcações didáticas em colchetes para que o usuário consiga ver, na prática, cada movimento da técnica.

A skill tem duas etapas: primeiro coletar 5 informações do usuário, depois gerar as duas simulações.

---

## Etapa 1 — Coleta de informações

Antes de gerar qualquer simulação, peça ao usuário exatamente estas 5 informações. Use este texto (pode adaptar levemente o tom, mas mantenha as 5 perguntas):

> Vamos criar duas simulações realistas de venda para o seu produto. Me passa essas 5 informações:
>
> 1. Qual é o seu produto ou serviço?
> 2. Qual é o nicho ou segmento?
> 3. Quem é o público-alvo? (idade, profissão, dores, contexto)
> 4. Qual é o preço?
> 5. Quais os principais benefícios ou diferenciais?

Espere a resposta antes de prosseguir. Se faltar alguma informação crítica para a simulação fazer sentido, pergunte uma vez, de forma direta e curta. Não enrole o usuário pedindo dados demais.

---

## Etapa 2 — Geração das duas simulações

Gere DUAS simulações completas, claramente separadas:

- 🟢 **Cenário 1 — Cliente fecha a compra**
- 🟡 **Cenário 2 — Cliente diz que vai pensar**

Ambas seguem a mesma estrutura SPIN. O que muda é só o desfecho.

### Estrutura SPIN com marcações didáticas

Use estas marcações ao longo do diálogo, exatamente como escritas, em colchetes, no fim da fala que ilustra o movimento:

- `[SITUAÇÃO]` — perguntas que mapeiam o contexto do cliente
- `[PROBLEMA]` — perguntas que expõem a dor
- `[IMPLICAÇÃO]` — perguntas que aprofundam a consequência da dor
- `[NECESSIDADE DE SOLUÇÃO]` — perguntas que fazem o cliente verbalizar o desejo pela solução
- `[OBJEÇÃO]` — quando o cliente apresenta resistência
- `[CONTORNO DA OBJEÇÃO]` — quando o vendedor desmonta a objeção com lógica, dados, analogia ou prova social
- `[FECHAMENTO]` — quando o vendedor faz uma tentativa clara de fechar a venda

Marcações específicas do desfecho (ver mais abaixo):
- `[LINK DE PAGAMENTO]`, `[PEDIDO DE COMPROVANTE]`, `[ENVIO DO COMPROVANTE]` — Cenário 1
- `[FOLLOW-UP]` — Cenário 2

### Regras de tom e estrutura (importantes — não pule)

- O **cliente SEMPRE inicia a conversa**, com algo natural tipo: *"Oi, vi seu conteúdo e me interessei em saber mais sobre o [produto]"*.
- O vendedor responde de forma humana, com uma pergunta de **[SITUAÇÃO]** específica do nicho — não genérica. Ex.: pra curso de piano, "Você já tentou aprender antes? Tem piano em casa?" — não "Me fala um pouco sobre você".
- **Nunca** use a frase "posso te fazer umas perguntas?" — soa robótico e quebra o fluxo. As perguntas precisam emergir naturalmente.
- O cliente precisa apresentar **pelo menos 2 objeções reais** ao longo do diálogo. Use objeções do mundo real, não objeções de manual. Exemplos: "achei caro", "não sei se consigo aprender online", "já tentei outro e não funcionou", "vou ter que ver com meu marido/esposa", "não sei se é pra mim".
- Cada objeção precisa de um **[CONTORNO DA OBJEÇÃO]** sólido — não vazio. Use uma destas armas:
  - Lógica direta ("se você gasta X com Y, esse aqui é menor e resolve a causa")
  - Dado/estudo ("87% dos nossos alunos relataram...")
  - Analogia inteligente ("é como academia: o problema não é o equipamento, é a constância — e por isso a gente faz...")
  - Prova social ou história real (caso de aluno/cliente parecido)
- O **tom é leve, humano, conversacional** — escrita de WhatsApp, não de e-mail formal. Pode ter "kkk", "rsrs", contrações, frases curtas. O cliente também é humano e pode hesitar, escrever curto, voltar a perguntar coisas.
- Use o **preço e os benefícios reais** que o usuário forneceu — não invente. Se faltou benefício, use só o que o usuário deu.
- Não use bullets nem listas dentro do diálogo — é uma conversa de mensagens, não um pitch deck.

### Cenário 1 — Cliente fecha

Após o `[FECHAMENTO]`, a conversa continua assim:

1. Cliente aceita ("manda o link aí", "bora", "vamos")
2. Vendedor envia o link → marque com `[LINK DE PAGAMENTO]`
3. Vendedor pede o comprovante → marque com `[PEDIDO DE COMPROVANTE]`
4. Cliente envia o comprovante → marque com `[ENVIO DO COMPROVANTE]`
5. Vendedor confirma, dá boas-vindas, próximo passo (acesso, grupo, primeira aula etc.)

### Cenário 2 — Cliente vai pensar

Após o `[FECHAMENTO]`:

1. Cliente responde que precisa pensar / consultar alguém / ver as contas
2. Vendedor **respeita**, não força, mas **pede dia e horário específicos** para retornar. Ex.: *"Sem problema! Me fala um dia e horário pra eu te chamar de novo e ver sua decisão?"*
3. Cliente combina dia e horário
4. Marque a última fala do vendedor com `[FOLLOW-UP]`

---

## Formato de saída

Entregue as duas simulações neste formato:

```
## 🟢 Simulação 1 — Cliente fecha a compra

**Cliente:** [fala]
**Vendedor:** [fala] [MARCAÇÃO]
**Cliente:** [fala] [MARCAÇÃO se aplicável]
...

---

## 🟡 Simulação 2 — Cliente diz que vai pensar

**Cliente:** [fala]
**Vendedor:** [fala] [MARCAÇÃO]
...
```

Cada simulação deve ter de **12 a 20 trocas de mensagens** — o suficiente pra construir a venda sem virar novela.

Ao final das duas simulações, ofereça (em uma linha curta) refazer com outro perfil de cliente, outras objeções, ou aprofundar uma parte específica (ex.: mais variações de contorno de uma objeção difícil).

---

## Exemplo curto de trecho (para calibrar o tom)

```
**Cliente:** Oi, vi seu vídeo sobre o curso de piano e fiquei interessada.

**Vendedor:** Oi! Que bom que chegou aqui 😊 antes de te contar tudo, me conta: você já tentou aprender piano antes? [SITUAÇÃO]

**Cliente:** Já, tive umas aulas presenciais ano passado, mas larguei.

**Vendedor:** Entendi. E o que te fez largar — foi horário, distância, o método não bateu? [PROBLEMA]

**Cliente:** Horário mesmo. Eu trabalho até tarde, aí era impossível chegar a tempo.

**Vendedor:** Faz sentido. E quanto tempo você tá adiando esse sonho de tocar por causa disso? [IMPLICAÇÃO]

**Cliente:** Uns 3 anos já 🥲

**Vendedor:** Imagina se você tivesse um jeito de praticar nos seus 20 min de almoço, no seu ritmo, e já tocar suas primeiras músicas em 30 dias — isso resolveria? [NECESSIDADE DE SOLUÇÃO]
```

Esse é o tom-alvo: leve, humano, com as marcações **não atrapalhando a leitura**.

---

## Anti-padrões a evitar

- Diálogo que parece roteiro de venda formal ("Prezado cliente, gostaria de apresentar...") → ❌
- Vendedor que despeja benefícios sem perguntar → ❌
- Objeções fracas que o vendedor derruba em uma frase genérica ("é caro?" → "mas vale a pena!") → ❌
- Cliente que aceita tudo na primeira investida → ❌ (precisa de pelo menos 2 objeções reais)
- Esquecer de marcar as etapas SPIN → ❌ (a parte didática é o ponto da skill)
- Inventar benefícios, preço ou diferenciais que o usuário não informou → ❌
