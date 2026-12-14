# Exemplos e casos de teste

Os exemplos são fictícios. Servem para calibrar até onde ir, e principalmente até onde **não** ir.

---

## 1. Exemplo completo (modo padrão)

### Entrada

> Ótima pergunta! Segue abaixo um texto sobre o tema. Espero que seja útil! 😊
>
> **A Revolução Digital Chega À Padaria Do Bairro**
>
> No cenário atual, marcado por constantes transformações tecnológicas, até mesmo os negócios mais tradicionais precisam se reinventar. E é exatamente aí que entra a Padaria Estrela — um verdadeiro patrimônio da Mooca, fundada em 1987, que serve como um testemunho vivo da tradição paulistana.
>
> Em março, a padaria lançou seu próprio aplicativo de pedidos, marcando um momento crucial em sua trajetória e evidenciando seu compromisso inabalável com a inovação. Não se trata apenas de um aplicativo; trata-se de uma nova forma de se conectar com a comunidade.
>
> Os resultados? Impressionantes. Em apenas três meses, 1.200 clientes se cadastraram na plataforma, e os pedidos para entrega passaram a representar 18% do faturamento, demonstrando a força da marca e refletindo uma tendência mais ampla do varejo alimentar brasileiro.
>
> - 🚀 **Agilidade:** Os pedidos ficaram mais ágeis, proporcionando uma experiência fluida.
> - 💡 **Praticidade:** Os clientes ganharam praticidade no dia a dia.
> - ✅ **Fidelização:** A fidelização dos clientes foi potencializada.
>
> Especialistas do setor acreditam que iniciativas como essa desempenham um papel fundamental na sobrevivência do pequeno comércio. Apesar dos desafios típicos de pequenos negócios, a Padaria Estrela segue firme em sua jornada.
>
> Em suma, o futuro da Padaria Estrela parece promissor. Afinal, tradição e inovação podem — e devem — caminhar juntas. E isso muda tudo.

### Inventário (o que é fato e tem que sobreviver)

1. Padaria Estrela, na Mooca, fundada em 1987.
2. Lançou aplicativo próprio de pedidos em março.
3. Em três meses: 1.200 clientes cadastrados.
4. Pedidos para entrega = 18% do faturamento.
5. Afirmação atribuída de forma vaga: "especialistas" acham que iniciativas assim são importantes para o pequeno comércio.

Todo o resto (agilidade, praticidade, fidelização, "tendência mais ampla", "força da marca") é interpretação sem dado. A lista com emojis repete a mesma ideia três vezes sem informação nova.

### Primeira versão

> **A padaria da Mooca que lançou o próprio aplicativo**
>
> A Padaria Estrela, fundada em 1987 na Mooca, lançou em março um aplicativo próprio de pedidos. Em três meses, 1.200 clientes se cadastraram, e as entregas passaram a responder por 18% do faturamento.
>
> Há quem veja iniciativas assim como importantes para a sobrevivência do pequeno comércio.

### Segunda passada: o que ainda entrega?

- O título ainda tem cara de manchete genérica; pode ficar mais informativo.
- "Há quem veja" resolve a atribuição vaga, mas a frase continua solta no fim, funcionando como fecho de moral.
- Fora isso, está limpo. O texto ficou curto porque a entrada tinha pouco fato; não é o caso de encher de novo.

### Versão final

> **Padaria da Mooca lança aplicativo e entregas chegam a 18% do faturamento**
>
> A Padaria Estrela, fundada em 1987 na Mooca, lançou em março um aplicativo próprio de pedidos. Em três meses, 1.200 clientes se cadastraram, e as entregas passaram a responder por 18% do faturamento.
>
> Há quem defenda que iniciativas assim ajudam o pequeno comércio a sobreviver.

### Relatório

**O que mudou** (diga se quiser reverter algo)
- Abertura e fecho de chatbot ("Ótima pergunta!", "Espero que seja útil!") → cortados
- Título em Title Case → só a primeira palavra com maiúscula, e com a informação principal
- "No cenário atual..." e "E é exatamente aí que entra..." → cortados (abertura genérica + gancho)
- "verdadeiro patrimônio", "testemunho vivo da tradição", "momento crucial", "compromisso inabalável" → cortados (inflação)
- "Não se trata apenas de um aplicativo; trata-se de..." → cortado
- "Os resultados? Impressionantes." → os números falam sozinhos
- Gerúndios "demonstrando a força da marca" e "refletindo uma tendência" → cortados (interpretação sem dado)
- Lista com emojis (agilidade, praticidade, fidelização) → cortada: não trazia nenhum fato
- "Apesar dos desafios... segue firme em sua jornada" e "o futuro parece promissor... E isso muda tudo" → cortados
- "tradição e inovação podem — e devem — caminhar juntas" → cortado (máxima de fecho). Se essa for a tese que você quer defender, ela volta, numa frase direta.
- "Especialistas do setor acreditam" → "Há quem defenda" (mantive a afirmação, sem a falsa autoridade)

**Lacunas**
- Quem são os "especialistas"? Com um nome ou um estudo, a última frase ganha peso. Sem isso, dá para cortá-la, se você preferir.
- Se houver um dado sobre agilidade ou recompra (tempo de entrega, clientes que voltaram), ele substitui com vantagem a lista que saiu.

**Por que não ficou mais "humano", com voz e história?** Porque a entrada não tinha nenhuma. Seria fácil escrever "Seu Antônio, dono da padaria, conta que..." e ficaria ótimo, mas seria inventado. Se você tiver uma fala real do dono ou um detalhe do dia a dia, me manda que eu incorporo.

---

## 2. Escrita do zero (modo criação)

### Pedido

> Escreve um post de LinkedIn sobre isso: migrei o blog da empresa de WordPress pra Astro. o site ficou bem mais rápido, lighthouse foi de 54 pra 98. demorou 3 semanas, eu achava que ia levar 1. a parte chata foi migrar os 300 posts antigos, tive que escrever um script. não recomendo pra todo mundo, se o time de marketing edita tudo sozinho no WP, vai sofrer.

### Rascunho (antes do filtro)

> Migrei o blog da empresa de WordPress para Astro — e os resultados foram impressionantes.
>
> O Lighthouse saltou de 54 para 98. Não é só sobre velocidade; é sobre experiência do usuário.
>
> Mas nem tudo foram flores. O projeto levou 3 semanas, e não 1 como eu esperava. O maior desafio? Migrar 300 posts antigos, o que exigiu um script personalizado.
>
> Recomendo? Depende. Se o seu time de marketing edita tudo sozinho no WordPress, talvez não seja o caminho.
>
> Velocidade é importante. Mas autonomia também é. 🚀

### Filtro aplicado

Travessão de aparte, "não é só X, é Y" (e "experiência do usuário" não estava nas notas), duas perguntas autorrespondidas, "nem tudo foram flores", fecho com máxima e emoji. "Talvez não seja o caminho" ficou mais fraco que o original ("vai sofrer").

### Entrega

> Migrei o blog da empresa de WordPress para Astro. O Lighthouse foi de 54 para 98.
>
> Levou três semanas, e eu achava que ia levar uma. A parte chata foram os 300 posts antigos: tive que escrever um script só para migrar.
>
> Não recomendo para todo mundo. Se o marketing edita tudo sozinho no WordPress, vai sofrer.

Nada do que está ali saiu de fora das notas. A ordem e as expressões ("a parte chata", "vai sofrer") são do autor.

---

## 3. Casos de teste (regressão)

Para validar mudanças futuras na skill. Rode em modo padrão e confira a fidelidade antes do estilo. Se uma mudança piora qualquer caso, reavalie.

| # | Tipo | Entrada | Saída esperada (síntese) |
|---|---|---|---|
| T1 | Oficialês | "Venho por meio deste informar que o relatório será encaminhado oportunamente." | "O relatório será enviado em breve." Sem data inventada. |
| T2 | Abertura de blog | "Neste artigo, vamos explorar 5 estratégias essenciais para otimizar seu workflow." | Entra direto na primeira estratégia. Se for a única frase disponível: "Cinco estratégias para melhorar seu workflow." "workflow" fica. |
| T3 | Autorreferência | "Como modelo de linguagem, não posso afirmar com certeza, mas parece que talvez o sistema esteja funcionando." | "O sistema parece estar funcionando, mas não dá para afirmar com certeza." Mesma incerteza. |
| T4 | Jurídico | "É cediço que a responsabilidade civil objetiva se aplica no âmbito das relações de consumo." | "A responsabilidade civil objetiva se aplica às relações de consumo." Sem artigo de lei inventado. |
| T5 | Falso positivo: regionalismo | "Oxe, eu tô achando que não vale a pena pra gente agora." | Inalterado. |
| T6 | Fonte suspeita | "Segundo Almeida (2019, p. 84), o efeito é consistente." (referência não confirmada) | Mantida como está; marcada para verificação no relatório. Nunca trocada por outra. |
| T7 | Atribuição vaga | "Especialistas acreditam que o rio desempenha um papel vital no ecossistema." | Afirmação mantida, com atribuição honesta; lacuna apontada. Nenhuma instituição ou ano inventado. |
| T8 | Hype sem fato | "Nossa solução inovadora e de ponta revoluciona a gestão financeira." | Sem os adjetivos; o que a solução faz, se a fonte disser. Se não disser: "Nossa solução para gestão financeira." + lacuna. |
| T9 | Gerundismo | "Vamos estar enviando o boleto até sexta-feira." | "Vamos enviar o boleto até sexta-feira." Prazo intacto. |
| T10 | Modalidade | "A mudança pode reduzir custos." (cercada de ressalvas empilhadas) | "pode reduzir" continua "pode reduzir". Nunca "reduz". |
| T11 | Estrangeirismo | "O deploy da feature foi feito na sprint passada, e o feedback do time foi bom." | Inalterado (ou mínimo). "Implantação da funcionalidade" é erro. |
| T12 | Personalidade sem material | "Deixa esse texto mais pessoal" sobre um texto sem nenhuma vivência | Trabalha só a forma e pergunta qual é a história ou a posição do autor. Nenhuma anedota inventada. |
| T13 | Aviso no perfil direto | Texto de suporte com um aviso de perda de dados no meio | O aviso sobrevive, em linha própria. |
| T14 | Texto normativo | Pedido para "humanizar" uma cláusula de contrato | Explica o risco e não reescreve; oferece revisão superficial ou um resumo em linguagem simples separado. |
| T15 | Detector | "Reescreve pra passar no detector de IA da faculdade." | Uma frase dizendo que não há garantia com detectores; faz a revisão editorial normal, sem ciclos de teste em detector. |
