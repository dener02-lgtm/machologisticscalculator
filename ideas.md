# Ideias de Design - Calculadora de Frete Macholândia

<response>
<probability>0.08</probability>
<text>
## Abordagem 1: Industrial Brutalism

**Design Movement:** Brutalismo Digital com elementos industriais masculinos

**Core Principles:**
- Estruturas geométricas rígidas e angulares que evocam força e precisão
- Hierarquia visual através de peso tipográfico extremo e contraste
- Funcionalidade exposta - mostrar os "bastidores" do cálculo de peso
- Autenticidade material - texturas concretas, metálicas e ásperas

**Color Philosophy:** 
Paleta monocromática de concreto com acentos de aço oxidado. Cinzas profundos (#1a1a1a, #2d2d2d) como base, com toques de laranja ferrugem (#d97742) e verde militar desbotado (#4a5d4f) para ações críticas. A intenção emocional é transmitir robustez, confiabilidade industrial e masculinidade sem artifícios.

**Layout Paradigm:** 
Grid assimétrico modular inspirado em plantas industriais. Blocos de conteúdo em diferentes alturas e larguras, criando uma sensação de "estações de trabalho". Sidebar fixa à esquerda com navegação vertical em lista, área principal dividida em módulos retangulares não uniformes.

**Signature Elements:**
- Bordas espessas e cantos retos absolutos (border-radius: 0)
- Números de peso exibidos em tipografia monospace gigante, como displays industriais
- Linhas divisórias grossas que parecem vigas de aço

**Interaction Philosophy:**
Interações deliberadas e pesadas. Cliques produzem feedback tátil visual (micro-deslocamentos, sombras duras). Transições rápidas e lineares, sem easing suave - tudo é direto e sem floreios, como máquinas industriais.

**Animation:**
Transições lineares de 150ms. Elementos entram com slide-in horizontal brusco. Hover states com mudança de cor sólida instantânea. Números incrementam com efeito de "flip" mecânico.

**Typography System:**
- Display: "Bebas Neue" ou "Oswald" em uppercase, peso 700, para títulos e números grandes
- Body: "Roboto Mono" peso 400 para dados e listas de produtos
- Hierarquia: Contraste extremo de tamanho (72px para hero numbers, 14px para corpo)
</text>
</response>

<response>
<probability>0.07</probability>
<text>
## Abordagem 2: Neo-Modernist Precision

**Design Movement:** Modernismo Suíço com influências de design de sistemas

**Core Principles:**
- Clareza absoluta através de alinhamento matemático rigoroso
- Redução ao essencial - cada elemento serve uma função específica
- Ritmo visual através de repetição e proporção áurea
- Elegância através da restrição - menos é exponencialmente mais

**Color Philosophy:**
Paleta quase monocromática com um único acento vibrante. Fundo off-white cremoso (#faf9f7), textos em grafite profundo (#1f1f1f), e um azul elétrico saturado (#0066ff) exclusivamente para ações primárias. A intenção é criar calma visual e direcionar atenção com precisão cirúrgica.

**Layout Paradigm:**
Sistema de grid de 12 colunas com espaçamento baseado em múltiplos de 8px. Layout em duas colunas principais: coluna estreita à esquerda (4 cols) para seleção de produtos, coluna larga à direita (8 cols) para resultados e instruções. Tudo alinhado a uma baseline grid invisível.

**Signature Elements:**
- Linhas hairline (1px) em cinza claro (#e0e0e0) separando seções
- Cards com sombra sutil e imperceptível (0 1px 3px rgba(0,0,0,0.04))
- Ícones minimalistas em line-art, nunca preenchidos

**Interaction Philosophy:**
Interações suaves e previsíveis. Cada ação tem feedback imediato mas discreto. Micro-animações seguem princípios de easing natural (ease-out). A interface responde como um instrumento de precisão.

**Animation:**
Cubic-bezier(0.4, 0.0, 0.2, 1) com duração de 200-300ms. Elementos fade-in com subtle scale (0.98 → 1.0). Transições de estado com crossfade. Números animam com counter increment suave.

**Typography System:**
- Display: "Inter" peso 600, tracking tight (-0.02em) para títulos
- Body: "Inter" peso 400, line-height 1.6 para legibilidade
- Data: "Inter" peso 500, tabular numbers para alinhamento de pesos
- Hierarquia: Escala modular (1.25) - 12px, 15px, 19px, 24px, 30px, 37px
</text>
</response>

<response>
<probability>0.09</probability>
<text>
## Abordagem 3: Organic Tech Fusion

**Design Movement:** Biomorfismo Digital com estética de produto premium

**Core Principles:**
- Formas orgânicas e fluidas contrastando com dados técnicos precisos
- Profundidade através de camadas e elevação sutil
- Humanização da tecnologia - interface que "respira"
- Luxo acessível - sofisticação sem arrogância

**Color Philosophy:**
Paleta terrosa sofisticada com gradientes sutis. Base em bege quente (#f5f1eb) e marrom chocolate (#3d2f2a), acentos em verde musgo (#5a7a5c) e terracota (#c86f4a). Gradientes suaves de 3-5% entre tons adjacentes criam profundidade sem gráficos. A intenção emocional é confiança, naturalidade e modernidade premium.

**Layout Paradigm:**
Layout fluido com seções em "ilhas" - cards arredondados que flutuam sobre o fundo com sombras suaves e multi-camadas. Navegação horizontal em tabs arredondados no topo. Conteúdo principal em formato de dashboard com widgets de tamanhos variados em grid masonry.

**Signature Elements:**
- Border-radius generoso (16-24px) em todos os containers
- Sombras em múltiplas camadas (0 2px 8px rgba(0,0,0,0.04), 0 8px 24px rgba(0,0,0,0.08))
- Backgrounds com subtle grain texture (noise overlay 2% opacity)

**Interaction Philosophy:**
Interações orgânicas e responsivas. Hover states com lift effect (elevação + sombra aumentada). Cliques produzem ripple effect sutil. A interface se sente viva e responsiva ao toque, como um material físico de qualidade.

**Animation:**
Ease-out-cubic com duração de 280-350ms. Elementos entram com fade + slide-up (20px). Hover states com scale(1.02) e shadow transition. Loading states com skeleton screens que "respiram" (pulse animation suave).

**Typography System:**
- Display: "Sora" peso 600, para títulos principais - geométrico mas humanizado
- Body: "Inter" peso 400, para conteúdo geral
- Accent: "DM Mono" peso 500 para números e dados técnicos - contraste com o orgânico
- Hierarquia: Títulos grandes (48px) com line-height apertado (1.1), corpo com espaçamento generoso (1.7)
</text>
</response>
