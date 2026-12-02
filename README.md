# Storytelling Master

Skill para o Claude criar e revisar roteiros e narrativas de alta retenção: vídeos curtos e longos, YouTube, ads/VSL, landing pages, e-mails, posts, pitches e palestras.

Ela combina três camadas:

1. **Tensão (prender):** o loop de 4 passos Stakes → Big Question → Head Fake → Re-hook e a dança "mas / por isso" (Kallaway, South Park, Robert McKee).
2. **Significado (importar):** toda boa história é sobre uma mudança (Matthew Dicks, Will Storr, Carmine Gallo).
3. **Distribuição (ser vista e convencer):** embalagem de título e thumbnail (MrBeast, Paddy Galloway) e o cliente como herói (StoryBrand).

Toda entrega inclui o ângulo escolhido, o esqueleto da história, o mapa do loop, o roteiro em duas colunas (fala | visual), uma auditoria com 12 critérios e variações de gancho para teste A/B.

## Instalação

### Claude Code (recomendado)

```
/plugin marketplace add heitor-sampaio/storytelling-master
/plugin install storytelling-master@storytelling-master
```

Para atualizar depois: `/plugin marketplace update storytelling-master`.

Alternativa manual: copie a pasta `plugins/storytelling-master/skills/storytelling-master` para `~/.claude/skills/`.

### Claude (app e site)

1. Baixe o ZIP da versão atual: [storytelling-master-1.1.0.zip](https://github.com/heitor-sampaio/storytelling-master/raw/main/dist/storytelling-master-1.1.0.zip). As versões anteriores ficam na pasta [`dist/`](https://github.com/heitor-sampaio/storytelling-master/tree/main/dist).
2. No Claude, vá em **Customize > Skills > "+" > Upload a skill** e envie o ZIP sem descompactar.

## Como usar

Basta pedir naturalmente. Por exemplo:

- "Escreve um roteiro de Reels de 60s sobre…"
- "Audita esse roteiro de YouTube e me mostra onde perco retenção."
- "Cria o texto de um anúncio para…"
- "Monta um pitch de 5 minutos para investidores sobre…"

## Estrutura

```
.claude-plugin/marketplace.json
plugins/storytelling-master/
├── .claude-plugin/plugin.json
└── skills/storytelling-master/
    ├── SKILL.md                  # fluxo principal e auditoria
    └── references/               # lidos sob demanda
        ├── exemplos.md           # modelos (príncipe e dragão, Stanley Cup, re-hooks)
        ├── embalagem.md          # título, thumbnail, estrutura de retenção
        ├── storybrand.md         # cliente herói, marca guia (ads, VSL, landing)
        ├── transformacao.md      # Dicks, Storr, Cron
        ├── cenas-mckee.md        # cada cena vira um valor
        └── palco.md              # Gallo, Duarte, Stanton (pitch e palestra)
dist/                             # ZIPs prontos para upload no app Claude
```

## Fontes

- Kallaway: [How To Become A Master Storyteller](https://www.youtube.com/watch?v=t5Z-Q1bg1tU) e [The Neuroscience of Addictive Storytelling](https://www.youtube.com/watch?v=KyC8r-zitVE)
- Carmine Gallo, *Storytelling: Aprenda a Contar Histórias com Steve Jobs, Papa Francisco, Churchill e Outras Lendas da Liderança*
- Robert McKee, *Story*
- Matthew Dicks, *Storyworthy*
- Will Storr, *The Science of Storytelling*
- Lisa Cron, *Wired for Story*
- Donald Miller, *Building a StoryBrand*
- Nancy Duarte, *Resonate*
- MrBeast, memorando interno "How to Succeed in MrBeast Production"
- Paddy Galloway (entrevistas e podcasts sobre embalagem no YouTube)

O conteúdo da skill é uma síntese própria dessas obras, não uma reprodução delas.

## Versões

- **1.1.0:** renomeada para Storytelling Master; adiciona embalagem, transformação, StoryBrand, método de cenas do McKee e arquivos de referência.
- **1.0.0:** versão inicial (roteiro-storytelling).
