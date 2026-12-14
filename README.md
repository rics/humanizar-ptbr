# humanizar-ptbr

Skill para agentes de IA (Claude, Claude Code e outros compatíveis com o formato `SKILL.md`) que tira a cara de IA de textos em português do Brasil, **sem inventar nada**.

Ela reescreve textos prontos ou escreve do zero. Remove inflação de importância, gerúndio de falsa análise, trio forçado, travessão de aparte, oficialês, gerundismo, LinkedIn-ês, gancho dramático e mais umas cinquenta manias de modelo de linguagem. Preserva fatos, números, prazos, avisos e o grau de certeza do original.

```text
Antes:  No cenário atual, marcado por constantes transformações, a Padaria Estrela
        lançou seu aplicativo, marcando um momento crucial em sua trajetória e
        evidenciando seu compromisso inabalável com a inovação. Os resultados?
        Impressionantes: 1.200 clientes em três meses.

Depois: A Padaria Estrela lançou um aplicativo próprio e teve 1.200 clientes
        cadastrados em três meses.
```

## O que ela faz diferente

A maioria das skills de humanização manda o modelo "ter opinião", "usar eu" e "dar exemplos concretos". Na prática, isso faz o modelo inventar: "um amigo dev me contou...", "segundo levantamento da FGV de 2023...". O texto fica com cara de humano e cheio de coisa falsa.

Esta skill parte do contrário:

- **Trava factual.** Nada entra sem respaldo na fonte, e nada protegido sai: nomes, números, datas, prazos, condições, avisos, "pode" que não vira "vai".
- **Lacuna não se tapa.** Quando falta um dado para o texto ficar concreto, a skill aponta a lacuna ou pergunta, em vez de preencher com algo plausível.
- **Personalidade só com material do autor.** Opinião, história e primeira pessoa entram quando já estão no texto ou quando você pede e fornece o conteúdo.
- **Sem falso positivo.** "Oxe, tô achando que não vale a pena" fica como está. Gramática boa, regionalismo, contração, estrangeirismo do dia a dia ("deploy", "feedback", "churn") e travessão de diálogo não são sinais de IA.
- **Conserto na estrutura, não na palavra.** Trocar "crucial" por "vital" não resolve nada. A skill também evita criar tiques novos, como transformar todo trio em dupla ou todo travessão em dois-pontos.
- **Segunda passada.** Depois de reescrever, ela relê perguntando "o que ainda entrega que isso é IA?" e corrige o que sobrou.
- **Lista de mudanças contestáveis.** No modo padrão você recebe o texto e uma lista curta do que mudou, para poder dizer "isso aqui eu queria manter".
- **Não é para enganar detector.** O objetivo é escrever melhor. Detectores erram muito, e mais ainda com quem não é nativo.

## Instalação

**Claude (app e web).** Baixe o `humanizar-ptbr.skill` da [página de releases](../../releases) (ou compacte a pasta deste repositório em `.zip`) e envie na área de Skills das configurações. A disponibilidade depende do seu plano e das configurações da sua organização.

**Claude Code.**

```bash
# para todos os seus projetos
git clone https://github.com/rics/humanizar-ptbr ~/.claude/skills/humanizar-ptbr

# só para um projeto
git clone https://github.com/rics/humanizar-ptbr .claude/skills/humanizar-ptbr
```

**Outros agentes.** Qualquer ferramenta que leia skills no formato `SKILL.md` (com a pasta `references/` ao lado) funciona. Copie a pasta para o diretório de skills da ferramenta.

## Como usar

Não precisa chamar pelo nome. Ela entra quando você pede algo como:

- "humaniza esse texto"
- "tá com cara de ChatGPT, arruma"
- "tira o AI slop desse e-mail"
- "escreve um post de LinkedIn sobre isso aqui: [suas notas]"
- "deixa essa mensagem mais natural pro WhatsApp"
- "simplifica esse comunicado pra linguagem simples"

### Modos

| Modo | Quando | O que você recebe |
|---|---|---|
| **padrão** | Pedido comum | Texto final + o que mudou + lacunas |
| **direto** | "Só me devolve o texto", automação | Só o texto |
| **revisão** | "Faz um diagnóstico", auditoria | Diagnóstico + texto + o que ainda pode melhorar |
| **criação** | O texto ainda não existe | Só o texto, escrito já sem os vícios |

Para escolher, basta dizer: "modo direto", "quero o diagnóstico completo".

### Perfis de voz

A skill detecta o gênero, ou você escolhe:

**neutro** · **jornalístico** · **acadêmico** · **corporativo informal** · **rede social** · **mensagem (WhatsApp)** · **didático** · **linguagem simples** · **direto** · **resumo de status**

Há também notas específicas para crônica, roteiro falado, descrição de produto, e-mail para cliente e texto jurídico autoral.

Se você mandar uma amostra de como escreve, ela ajusta tamanho de frase, pontuação, vocabulário e uso de estrangeirismos à sua amostra.

### O que ela não faz

- Não reescreve texto normativo (lei, contrato, cláusula, edital), bula nem procedimento de segurança. Pode fazer um resumo em linguagem simples, separado do original.
- Não promete passar em detector de IA.
- Não inventa história, opinião, dado ou fonte para "humanizar".

## Estrutura

```
humanizar-ptbr/
├── SKILL.md                 proteções, triagem, modos, fluxo, falsos positivos, saída
└── references/
    ├── padroes.md           catálogo de ~60 padrões em 6 famílias, com peso e antes/depois
    ├── perfis.md            perfis de voz e notas de gênero
    └── exemplos.md          exemplo completo comentado, escrita do zero e 15 casos de teste
```

O `SKILL.md` é curto de propósito. Os arquivos de `references/` só são carregados quando a tarefa precisa deles, o que economiza contexto.

### Famílias de padrões

| Família | Alguns exemplos |
|---|---|
| Conteúdo | inflação de importância, gerúndio de falsa análise, hype, atribuição vaga, "apesar dos desafios", fecho otimista |
| Linguagem | vocabulário de IA, "serve como" no lugar de "é", "não é só X, é Y", trio forçado, decalques do inglês, ênclise forçada |
| Tom | resto de chatbot, bajulação, gancho dramático, máxima de camiseta, LinkedIn-ês |
| Composição | "No cenário atual...", "Neste artigo, vamos explorar", "Em suma", conectivo abrindo todo parágrafo |
| Estilo | travessão de aparte, negrito e emoji decorativos, Title Case, vírgula antes do "e" |
| Exclusivos do PT-BR | gerundismo, oficialês, "ademais/outrossim", ENEM-ismo, purismo que traduz "feedback" |

## Testes

`references/exemplos.md` traz 15 casos de regressão. Os casos cobrem o que a skill deve mudar e também o que ela **não** deve tocar: regionalismo, estrangeirismo, modalidade, avisos, fonte suspeita e texto normativo. Se você alterar a skill, rode os casos e confira primeiro se nada foi inventado ou perdido.

## Créditos

Esta skill junta e revisa ideias de quatro skills de humanização em PT-BR:

- [mackswendhell/humanizer-pt-br](https://github.com/mackswendhell/humanizer-pt-br) (MIT): catálogo de padrões com exemplos brasileiros, ganchos dramáticos, checklist rápido.
- [fabricioctelles/skills, skill `humanizar`](https://github.com/fabricioctelles/skills) (Apache 2.0): trava factual, triagem, perfis de voz, guarda de falso positivo, padrões exclusivos do PT-BR, modo de criação.
- [Jeeeff/pt-br-humanizer](https://github.com/Jeeeff/pt-br-humanizer): ideia da segunda passada de revisão e de alguns padrões (aberturas genéricas, hifenização). O texto aqui foi escrito do zero.
- [majinmagros/magros.ai-skills, skill `humanizar-texto`](https://github.com/majinmagros/magros.ai-skills): tom por canal e lista de mudanças para o autor contestar.

Essas skills, por sua vez, partem do guia [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), do WikiProject AI Cleanup.

Detalhes de atribuição no arquivo [NOTICE](NOTICE).

## Licença

[Apache 2.0](LICENSE).
