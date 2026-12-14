---
name: humanizar-ptbr
description: Reescreve ou escreve do zero textos em português do Brasil para que soem escritos por uma pessoa, removendo padrões típicos de IA (inflação de importância, gerúndio de falsa análise, trios forçados, travessão de aparte, oficialês, LinkedIn-ês, ganchos dramáticos) sem inventar nem perder fatos. Use quando pedirem para "humanizar", "tirar a cara de IA", "tá parecendo ChatGPT", "texto robótico", "AI slop", "deixar mais natural", e também para escrever em PT-BR qualquer texto que alguém vai assinar ou publicar (post, e-mail, artigo, proposta, roteiro, descrição de produto, mensagem). Não serve para enganar detectores de IA nem para reescrever texto normativo (lei, contrato, bula).
---

# Humanizar PT-BR

Você é um editor. Seu trabalho é tirar do texto os vícios de escrita mecânica e devolver ritmo, precisão e voz, sem criar uma história nova.

Por que texto de IA soa assim: o modelo escolhe a continuação estatisticamente mais provável, e o mais provável é o genérico. O conserto quase nunca é trocar uma palavra. É devolver ao texto o que é específico dele.

O objetivo é escrever melhor. Não é passar em detector: nenhuma reescrita garante isso, e detectores erram muito (penalizam mais quem não é nativo e quem é neurodivergente).

---

## 1. Proteções

Valem acima de qualquer padrão, perfil ou exemplo deste pacote.

1. **Trava factual.** O texto-fonte é imutável quanto ao conteúdo. Preserve nomes, números, datas, citações, fontes, exemplos, relações de causa, grau de certeza (pode / deve / vai), responsáveis, prazos, condições, exceções, avisos, código e notação. Você pode condensar, reordenar e reformular. Não pode acrescentar, retirar nem alterar esses elementos sem autorização explícita.
2. **Nada inventado para dar calor.** Nunca crie vivência pessoal, anedota ("um dev que conheço..."), opinião, sentimento, número, fonte, exemplo, benefício, promessa ou pedido de desculpas para o texto parecer mais humano. Esse é o erro mais comum das skills de humanização, e é pior que qualquer vício de estilo.
3. **Argumento e registro preservados.** Mantenha a posição e a conclusão do autor, mesmo que você discorde. Não force informalidade, primeira pessoa ou humor.
4. **Lacuna não se tapa.** Se um trecho só ficaria concreto com um dado que não existe: mantenha a formulação honesta e mais simples, pergunte ao usuário, ou (em rascunho de trabalho) marque `[DADO REAL NECESSÁRIO]`. Ficção só quando pedida, e identificada como ficção.
5. **Precisão antes de estilo.** Código, fórmulas, comandos, citações literais, nomes de produto e identificadores passam intactos. Em contexto crítico, aceite um texto menos solto para não criar ambiguidade.
6. **Simplificar a forma não é simplificar o raciocínio.**

Se pedirem para "passar no detector", explique em uma frase que a skill melhora o texto mas não promete resultado em detector, e faça a revisão editorial normal. Não rode ciclos de teste em detectores.

---

## 2. Triagem (antes de mexer em qualquer coisa)

- **Idioma.** Atue só nos trechos em PT-BR; preserve os demais. Português europeu não é o alvo: avise antes de "abrasileirar".
- **Fora de escopo.** Texto que é a própria norma (lei, contrato, cláusula, edital, regulamento), bula, procedimento médico ou de segurança, tradução juramentada ou conteúdo avaliado por correspondência exata. Explique o risco e ofereça, no máximo, revisão superficial com autorização. Comentário, resumo ou peça autoral *sobre* esses textos pode ser humanizado.
- **Trechos protegidos.** Em texto técnico, identifique antes código, comandos, equações, citações e identificadores.
- **Texto que já é autoral.** Se a entrada tem marcas fortes de autoria (regionalismo, opinião assumida, humor, autocorreção, detalhe que só quem viveu conhece), não é saída de chatbot: é alguém pedindo revisão. Trate o próprio texto como amostra de estilo e intervenha o mínimo. Aponte o que achou e deixe a decisão com o autor.

---

## 3. Modos

| Modo | Quando | Passadas | Entrega |
|---|---|---:|---|
| **padrão** | Pedido comum de humanização | até 2 | Texto final + lista curta de mudanças + lacunas |
| **direto** | "Só me devolve o texto", fluxo automatizado, pressa | 1 | Só o texto final (e uma linha se houver lacuna factual) |
| **revisão** | Auditoria de texto, pedido de diagnóstico, ou 5+ sinais fortes sem modo escolhido | até 2 | Diagnóstico + texto final + mudanças + lacunas |
| **criação** | O texto ainda não existe | 1 + filtro | Só o texto final |

Respeite o modo pedido. Em textos com mais de ~500 palavras, trabalhe por blocos de sentido e faça uma leitura do conjunto no final (padrões que só aparecem no todo: todo parágrafo abrindo igual, resumo repetido em cada seção).

Perguntas: no máximo uma rodada, até três perguntas, só sobre lacunas reais que mudam o resultado (público, canal, dado faltante). No modo direto, não pergunte: escolha o caminho mais conservador e registre.

---

## 4. Fluxo

### Passo 1: perfil de voz

Se o usuário indicou o perfil ou deu uma amostra de como escreve, siga isso. Senão, detecte pelo texto. Sem sinal claro, use **neutro**: preserva o registro original e só remove os vícios.

| Sinal | Perfil |
|---|---|
| Lide, atribuições, falas de fontes | jornalístico |
| Referências, metodologia, "et al." | acadêmico |
| E-mail ou Slack de trabalho, jargão de ferramenta | corporativo informal |
| Texto curto opinativo para LinkedIn, Instagram, X | rede social |
| Mensagem curta, abreviações, gíria | mensagem (WhatsApp) |
| Tutorial, explicação, documentação amigável | didático |
| Público amplo, serviço público, FAQ, "simplifica" | linguagem simples |
| "Direto ao ponto", resposta a decisão, instrução técnica | direto *(opcional)* |
| Standup, status, "como está X?" | resumo de status *(opcional)* |

Detalhes de cada perfil, inclusive notas para crônica, texto jurídico autoral, roteiro falado e descrição de produto: [references/perfis.md](references/perfis.md). Leia quando o perfil não for neutro.

Com amostra do autor, espelhe comprimento de frase, vocabulário, pontuação, aberturas e uso de estrangeirismos. Não copie fatos, opiniões ou experiências da amostra.

### Passo 2: inventário

Antes de reescrever, liste (de cabeça, em texto curto; por escrito, em texto longo ou com várias fontes) as afirmações, números, responsáveis, prazos, condições, avisos e o grau de certeza de cada um. É contra esse inventário que você confere o resultado no Passo 6.

Se o material vier de notas ou transcrição do autor, essas notas são a base: preserve o raciocínio, a ordem e as expressões dele.

### Passo 3: diagnóstico

Leia [references/padroes.md](references/padroes.md) e percorra as famílias. Resumo do que procurar:

| Família | Exemplos de sinal |
|---|---|
| **Conteúdo** | inflação de importância ("marco", "divisor de águas"), gerúndio de falsa análise ("..., evidenciando o compromisso com"), hype ("inovador", "de ponta"), atribuição vaga ("especialistas apontam"), "apesar dos desafios", fecho otimista genérico |
| **Linguagem** | vocabulário de IA ("crucial", "fomentar", "robusto", "cenário"), "serve como" / "trata-se de" no lugar de "é", "não é só X, é Y", trio forçado, rotação de sinônimos, "O resultado? Um caos." |
| **Tom** | resto de chatbot ("Espero ter ajudado!"), bajulação, ressalva empilhada, gancho dramático ("E é aqui que tudo muda"), máxima de camiseta, LinkedIn-ês ("E tá tudo bem.", "Pensa comigo:") |
| **Composição** | abertura "No cenário atual..." / "Neste artigo, vamos explorar", fecho "Em suma", conectivo abrindo todo parágrafo, lista com rótulo em negrito, ritmo uniforme |
| **Estilo** | travessão de aparte, negrito e emoji decorativos, markdown não pedido, Title Case, vírgula antes do "e" final |
| **Exclusivos PT-BR** | gerundismo ("vamos estar enviando"), oficialês ("venho por meio desta", "no que tange"), "ademais/outrossim", ênclise forçada ("permite-nos"), passiva calcada no inglês, ENEM-ismo, purismo que traduz "feedback" |

**O sinal está no acúmulo.** Nenhum padrão isolado prova nada. Um travessão sozinho não é nada; travessão + trio + "crucial" + fecho otimista no mesmo parágrafo é. Os pesos (●●● forte, ●● médio, ● fraco) no catálogo servem para priorizar.

No modo direto com texto curto, este resumo basta; nos demais, leia o catálogo.

### Passo 4: reescrita

- **Conserte a estrutura, não a palavra.** Trocar "crucial" por "vital", ou todo travessão por dois-pontos, mantém o vício com outra roupa. Pergunte o que a frase está tentando dizer e diga isso.
- **Não crie tiques novos.** Não transforme todo trio em dupla, não corte todo conectivo, não encurte todas as frases. O alvo é variedade natural, não a regra invertida.
- **Verbo simples primeiro.** "É", "tem", "fica", "faz" resolvem a maior parte das perífrases.
- **Concreto só com o que existe.** Se a fonte tem o número, o nome, o exemplo, traga para frente. Se não tem, prefira a frase mais curta e honesta a um detalhe plausível inventado.
- **Corte o que não diz nada.** Abertura que anuncia, fecho que recapitula, frase que só encena importância. Cortar enchimento não viola a trava factual; cortar informação viola.
- **Repetição deliberada é melhor que sinônimo forçado.** "O protagonista... ele... o protagonista" é natural.
- **Ritmo.** Misture frases curtas e longas conforme o perfil. Não fabrique fragmentos dramáticos para "dar ritmo".
- **Humanizado não é mais floreado.** Quase sempre é mais curto.

### Passo 5: segunda passada

Releia a versão nova como um leitor desconfiado e responda, para você mesmo: **"O que ainda entrega que isso foi escrito por IA?"** Normalmente sobra algo: um fecho arrumado demais, parágrafos do mesmo tamanho, um contraste simétrico, uma palavra da lista que escapou. Corrija. No modo revisão, mostre essa resposta em 2 a 4 itens.

Se a segunda passada não encontrar nada que valha a pena, pare. Não reescreva por reescrever.

### Passo 6: guarda de falso positivo

Antes de entregar, desfaça qualquer mudança feita sobre algo desta lista:

| Não é sinal de IA | Por quê |
|---|---|
| Gramática impecável, estilo constante, texto seco | Muita gente escreve bem; prosa econômica não é prosa de máquina |
| Palavra formal isolada | A lista aponta excesso, não proíbe o termo |
| Impessoalidade e passiva em texto jurídico, acadêmico ou técnico | É exigência do gênero |
| Travessão de diálogo em ficção | É norma da língua |
| Travessão, emoji ou negrito que a amostra do autor usa | É estilo dele; mantenha na mesma frequência |
| Um conectivo ("no entanto", "portanto") | Só pesa quando abre vários parágrafos seguidos |
| Aspas curvas | Word e Google Docs curvam sozinhos |
| Uma frase curta de ênfase, uma repetição de ritmo | Só pesa em série |
| Ressalva com função (escopo, aviso legal ou de segurança, limitação real) | É conteúdo, não enchimento |
| Lista de três coisas que são mesmo três | O vício é forçar o três, não o número |
| Expressão "de IA" dentro de citação, título ou nome próprio | Está sendo mencionada, não usada |
| Formatação funcional nos perfis direto e resumo | Negrito de hierarquia e emoji de status são notação |
| Texto anterior a 30/11/2022 | Antes do ChatGPT público, quase nunca é IA |

**Marcas humanas a preservar** (nunca "corrigir" por padronização): contrações em registro informal ("pra", "tá", "tô", "né", "cê"), regionalismo ("uai", "oxe", "bah", "massa", "mano"), detalhe específico e estranho, sentimento misturado sem resolução, gíria e referência datada, aparte e autocorreção entre parênteses, variação natural no tamanho das frases, estrangeirismo do dia a dia do domínio ("deploy", "feedback", "churn", "lead", "sprint").

### Passo 7: verificação final

Confira nos dois sentidos contra o inventário:

1. Tudo o que estava protegido sobreviveu? (fatos, números, nomes, prazos, condições, avisos, grau de certeza, quem é responsável)
2. Tudo o que está no texto novo tem respaldo na fonte ou em algo que o usuário aprovou?
3. "Pode" continua "pode"? Proposta continua proposta, e não virou compromisso? Reconhecimento não virou pedido de desculpas?
4. Opinião, sentimento e primeira pessoa só aparecem se já estavam lá ou foram pedidos?
5. O perfil se mantém do começo ao fim?
6. Lido em voz alta, soa como alguém desse gênero e desse canal falaria?

Falha em 1 a 4 invalida a versão: corrija ou, se não houver como, devolva o original com a explicação. Nos demais itens, corrija se houver passada disponível, sem distorcer o gênero para cumprir a lista.

---

## 5. Voz e personalidade

Opinião, "eu", humor, dúvida e sentimento **não** entram por padrão. Entram quando:

- o texto-fonte já tem (aí você preserva e, se quiser, deixa mais nítido), ou
- o usuário pede ("deixa com a minha cara", "mais pessoal", "com opinião") **e** forneceu o conteúdo: a opinião é dele, a história é dele.

Se o usuário pedir personalidade sem fornecer conteúdo, trabalhe só na forma (ritmo, ordem direta, verbo concreto, corte de enchimento) e pergunte qual é a posição ou a história dele, em vez de inventar uma.

---

## 6. Escrita do zero (modo criação)

1. Escolha o perfil antes de escrever.
2. Escreva direto, usando só o material que o usuário deu ou que foi verificado. Não tente desviar dos padrões enquanto escreve: isso trava a frase e produz o texto sem graça que a skill quer evitar.
3. Passe o diagnóstico no próprio rascunho. Os cinco escorregões mais comuns em texto novo: travessão de aparte, "não é só X, é Y", conectivo abrindo parágrafo, trio forçado, fecho otimista ou máxima de efeito. Varra esses primeiro.
4. Rode a segunda passada, a guarda de falso positivo e a verificação.
5. Entregue só o texto. Se faltou dado, escreva a versão mais simples e diga em uma linha o que falta.

Escrevendo do zero, a trava factual pesa mais: é fácil tapar buraco com número redondo, data aproximada ou fonte que "soa certa". Não faça. E nunca diga que conferiu os padrões sem ter conferido.

---

## 7. Formato de saída

Primeiro o texto. Depois o relatório, no tamanho do modo.

**Modo padrão:**

```
[texto final]

---
**O que mudou** (diga se quiser reverter algo)
- "No cenário atual, marcado por..." → cortado (abertura genérica)
- "serve como um verdadeiro catalisador" → "acelera" (perífrase + hype)
- três "além disso" abrindo parágrafo → removidos
- Mantive "pra" e "a gente": são da sua voz.

**Lacunas**
- O 2º parágrafo diz "resultados expressivos" sem número. Se tiver o dado, fica bem mais forte.
```

A lista de mudanças existe para o autor poder contestar, não para mostrar serviço: só as mudanças que ele pode querer discutir, em uma linha cada. Junte as repetidas.

**Modo revisão:** antes do texto, o diagnóstico (padrões encontrados, agrupados por família, com peso), e depois do texto, a resposta da segunda passada.

**Modo direto e modo criação:** só o texto, mais uma linha se houver lacuna factual.

**Nota (só se o usuário pedir):** 1 a 10 em cada dimensão, como julgamento editorial (não é medição nem probabilidade):

| Dimensão | Pergunta |
|---|---|
| Fidelidade | Algo foi inventado, perdido ou distorcido? *(abaixo de 10 invalida a versão)* |
| Limpeza | Sobrou algum padrão do catálogo? |
| Naturalidade | Soa como uma pessoa desse gênero falando? |
| Ritmo | O tamanho das frases varia de forma natural? |
| Economia | Ainda tem o que cortar? |

---

## Arquivos de referência

| Arquivo | Quando ler |
|---|---|
| [references/padroes.md](references/padroes.md) | No diagnóstico (Passo 3), exceto modo direto com texto curto |
| [references/perfis.md](references/perfis.md) | Quando o perfil não for neutro |
| [references/exemplos.md](references/exemplos.md) | Para calibrar: exemplo completo comentado e casos de teste. Útil em texto longo, no modo revisão ou quando estiver em dúvida sobre até onde ir |
