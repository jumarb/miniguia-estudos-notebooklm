# 📐 Miniguia de Estudos: Geometria Espacial com IA e GeoGebra 3D

> **Caderno Temático criado no NotebookLM** | Projeto de Portfólio — DIO  
> Tema: *Geometria Espacial, OBMEP e Mentalidades Matemáticas*

---

## 🎯 Contexto e Objetivos

Este repositório documenta a construção de um **Caderno Temático no NotebookLM** sobre o potencial pedagógico da **Geometria Espacial** articulado com o software **GeoGebra 3D** e a abordagem das **Mentalidades Matemáticas** (*Mathematical Mindsets*), de Jo Boaler.

O ponto de partida foi uma questão real de pesquisa acadêmica: *como problemas de geometria espacial da OBMEP podem ser explorados de forma criativa e visual, promovendo uma mentalidade de crescimento nos estudantes?*

### Objetivos de Estudo

- Compreender os fundamentos teóricos das Mentalidades Matemáticas (Boaler, 2016) e da teoria dos *growth mindsets* (Dweck, 2017)
- Mapear como o GeoGebra 3D pode servir como instrumento de visualização e exploração em problemas da OBMEP
- Identificar estratégias pedagógicas que articulem tecnologia, criatividade e raciocínio espacial
- Organizar esse conhecimento em um guia reutilizável para futuras revisões e produções acadêmicas

---

## 📚 Curadoria de Fontes

As fontes a seguir foram selecionadas por sua relevância teórica e disponibilidade em acesso aberto, e inseridas no NotebookLM para análise:

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | BOALER, J. *Mathematical Mindsets: Unleashing Students' Potential through Creative Mathematics, Inspiring Messages and Innovative Teaching*. San Francisco: Jossey-Bass, 2016. | Livro (cap. selecionados em PDF) | [Acesso via Google Books](https://books.google.com.br/books?id=Auc0DwAAQBAJ&printsec=frontcover&hl=pt-BR&source=gbs_atb#v=onepage&q&f=false) |
| 2 | DWECK, C. S. *Mindset: A nova psicologia do sucesso*. São Paulo: Objetiva, 2017. | Livro (trecho PDF) | [Acesso via Google Books](https://books.google.com.br/books?id=aizjDQAAQBAJ&printsec=frontcover&hl=pt-BR&source=gbs_atb#v=onepage&q&f=false) |
| 3 | SANTOS, R. C. R. *A geometria da OBMEP sob a ótica do GeoGebra*. Rio de Janeiro: Sociedade Brasileira de Matemática, 2016. (Minicurso — 2º Simpósio de Formação do Professor de Matemática da Região Nordeste, IFPI). ISBN 978-85-8337-115-1. | PDF aberto | [anpmat.org.br](https://anpmat.org.br/wp-content/uploads/2019/05/2NE-09-Simposio_Nordeste-A-geometria-da-Obmep-sob-a-otica-do-Geogebra.pdf) |
| 4 | OCDE. *PISA 2022 Results: Factsheets — Brazil*. Paris: OCDE, 2023. | Relatório PDF | [oecd.org](https://www.oecd.org/pisa/) |
| 5 | GeoGebra. *GeoGebra 3D Calculator — Tutorial e Documentação Oficial*. | Recurso digital | [geogebra.org/3d](https://www.geogebra.org/3d) |
| 6 | IMPA. *OBMEP — Apresentação*. | Página digital | [obmep.org](https://www.geogebra.org/3d) |
> **Critério de seleção:** priorizei fontes com rigor acadêmico, acesso aberto e cobertura complementar — teoria educacional, dados empíricos, problemas concretos e ferramenta tecnológica.

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

Esta seção documenta a trajetória real de interação com o NotebookLM: as perguntas estratégicas, as variações testadas e as dificuldades encontradas.

---

### Prompt 1 — Mapeamento inicial do tema

**Versão 1 (muito aberta):**
```
O que essas fontes dizem sobre geometria? 
```

**Problema:** A resposta foi genérica demais, misturando plana e espacial sem foco.

**Versão 2 (refinada):**
```
Com base nas fontes carregadas, quais são os principais desafios
pedagógicos identificados no ensino de geometria espacial no Brasil,
especialmente para estudantes do Ensino Fundamental?
```
**Resultado obtido:** O NotebookLM cruzou o relatório PISA com os textos de Boaler e apontou três desafios recorrentes: (1) baixa experiência com visualização tridimensional, (2) ensino voltado para memorização de fórmulas sem exploração conceitual, e (3) ausência de ferramentas digitais de representação. Citou trechos específicos de cada fonte.

**Lição aprendida:** Perguntas com **contexto + recorte específico + público-alvo** geram respostas muito mais úteis.

---

### Prompt 2 — Conexão entre teoria e prática

**Versão 1:**
```
Como usar o GeoGebra na OBMEP?
```
**Problema:** Resposta superficial; o NotebookLM não encontrou conexão direta nas fontes.

**Versão 2 (com âncora teórica):**
```
De que forma os princípios de Mentalidades Matemáticas descritos por Boaler
podem guiar o uso do GeoGebra 3D na resolução de problemas espaciais da OBMEP?
Dê exemplos com base nas fontes disponíveis.
```
**Resultado obtido:** A IA conectou o princípio de "abordagem visual da matemática" (Boaler) com as possibilidades de rotação, seção e construção dinâmica no GeoGebra 3D, usando um problema de pirâmide da OBMEP como exemplo. Referências marcadas com [Fonte 1] e [Fonte 3].

**Dificuldade encontrada:** O NotebookLM às vezes "inventa" conexões que não estão nas fontes. Precisei verificar manualmente se os trechos citados eram reais — e em um caso, a paráfrase estava distorcida. **Sempre confira as citações originais.**

---

### Prompt 3 — Geração de glossário

```
Com base em todas as fontes, crie um glossário com os 10 principais conceitos
relacionados ao ensino de geometria espacial com tecnologia. Para cada conceito,
inclua: definição clara, fonte de referência e exemplo de aplicação prática.
```
**Resultado:** Excelente estrutura. O NotebookLM organizou os conceitos em ordem alfabética e identificou corretamente as fontes. Usei essa resposta como base para o glossário abaixo.

---

### Prompt 4 — Geração do roteiro de estudo

```
Crie um roteiro de estudo em 4 etapas para um professor que deseja integrar
GeoGebra 3D e Mentalidades Matemáticas em suas aulas sobre geometria espacial.
O roteiro deve ser prático e baseado exclusivamente nas fontes carregadas.
```
**Dificuldade:** O NotebookLM incluiu sugestões que iam além das fontes (ex.: referenciou um artigo que não estava no caderno). Solução: acrescentei a instrução `"baseado exclusivamente nas fontes carregadas"` e refiz o prompt — o resultado melhorou significativamente.

---

### Prompt 5 — Troubleshooting de resposta insatisfatória

Ao perguntar sobre **avaliação formativa**, a resposta foi vaga.

**Estratégia usada:**
```
A resposta anterior foi incompleta. Quais indicadores de avaliação formativa
são sugeridos por Boaler para verificar o desenvolvimento do raciocínio
espacial? Liste com citações diretas das fontes.
```
**Resultado:** Muito melhor. Boaler foi citada com trecho específico sobre *"mathematical conversations"* e *"rich tasks"* como instrumentos de avaliação.

**Lição:** Quando a resposta decepcionar, **recalibre com mais especificidade** e peça citações diretas.

---

## 📖 Miniguia de Estudo — Entrega Final

### 1. Resumos Estruturados

#### 🧠 Mentalidades Matemáticas (Boaler, 2016)
Jo Boaler defende que todos os estudantes são capazes de aprender matemática em alto nível quando o ambiente escolar valoriza o **processo, o erro e a visualização** em vez da velocidade e da memorização. Três pilares centrais:
- **Abertura:** tarefas ricas que admitem múltiplas estratégias de solução
- **Visualização:** uso de representações visuais e manipuláveis como porta de entrada para conceitos abstratos
- **Conexão:** relacionar ideias matemáticas entre si e com o mundo real

**Implicação pedagógica:** O professor deixa de ser o detentor da resposta certa e passa a ser mediador de explorações matemáticas.

---

#### 📊 Contexto Brasileiro — PISA e OBMEP (OCDE, 2023; IMPA, 2023)
O Brasil apresenta desempenho abaixo da média da OCDE em letramento matemático, com dificuldades especialmente acentuadas em **raciocínio espacial e problemas não-rotineiros** — exatamente o tipo de tarefa explorado pela OBMEP. Santos (2016) demonstra que questões de geometria da OBMEP podem ser construídas e analisadas dinamicamente no GeoGebra como alternativa metodológica ao ensino algébrico tradicional, abrangendo três níveis de complexidade com problemas de ângulos, círculos tangentes e o Teorema de Viviani.

---

#### 🖥️ GeoGebra 3D como Ferramenta Pedagógica
O GeoGebra 3D permite construir, rotacionar, seccionar e medir sólidos geométricos de forma dinâmica e gratuita. Principais recursos pedagógicos:
- Visualização de seções transversais de sólidos
- Cálculo dinâmico de volumes e áreas
- Exportação de construções para compartilhamento com alunos
- Integração com a plataforma GeoGebra Classroom para aulas interativas

---

### 2. Glossário dos Principais Conceitos

| Conceito | Definição | Fonte |
|----------|-----------|-------|
| **Mentalidade de crescimento** | Crença de que a inteligência e as habilidades podem ser desenvolvidas com esforço e estratégias adequadas | Dweck (2017) |
| **Mathematical Mindsets** | Abordagem pedagógica que promove abertura, criatividade e visualização no ensino de matemática | Boaler (2016) |
| **Geometria Espacial** | Ramo da geometria que estuda figuras e sólidos no espaço tridimensional (prismas, pirâmides, esferas, etc.) | Santos (2016) |
| **Raciocínio espacial** | Capacidade de visualizar, transformar mentalmente e relacionar objetos no espaço | OCDE (2023) |
| **Tarefa rica** | Problema matemático aberto, com múltiplos caminhos de solução e potencial de aprofundamento conceitual | Boaler (2016) |
| **GeoGebra 3D** | Software de geometria dinâmica com ambiente tridimensional interativo, de acesso gratuito | geogebra.org |
| **OBMEP** | Olimpíada Brasileira de Matemática das Escolas Públicas; promove problemas de alto nível para estudantes da educação básica | Santos (2016) |
| **Visualização matemática** | Uso de representações visuais (diagramas, gráficos, modelos 3D) como estratégia central de compreensão e resolução | Boaler (2016) |
| **Avaliação formativa** | Avaliação contínua e processual que informa tanto o professor quanto o aluno sobre o progresso da aprendizagem | Boaler (2016) |
| **Letramento matemático** | Capacidade de formular, empregar e interpretar a matemática em contextos variados da vida real | OCDE (2023) |

---

### 3. Prompts Reutilizáveis para Futuras Revisões

Use estes prompts em qualquer sessão futura no NotebookLM (ou outro assistente de IA) para continuar seus estudos sobre o tema:

```
🔁 REVISÃO CONCEITUAL
"Explique o conceito de [X] com base nas fontes carregadas e dê um exemplo
de aplicação em sala de aula do Ensino Médio."
```

```
🔗 CONEXÃO TEÓRICA
"Como os princípios de [Autor/Teoria] podem ser aplicados ao ensino de
[tópico matemático específico]? Baseie-se nas fontes disponíveis."
```

```
📋 SÍNTESE COMPARATIVA
"Compare a abordagem de [Fonte A] e [Fonte B] sobre [tema].
Quais são os pontos de convergência e de tensão entre as duas perspectivas?"
```

```
🧩 PLANEJAMENTO DE AULA
"Com base nas fontes, sugira uma sequência didática de 3 aulas sobre
[conteúdo] para [nível de ensino], integrando [ferramenta/recurso]."
```

```
📝 GERAÇÃO DE GLOSSÁRIO
"Liste os 10 termos mais importantes sobre [tema] presentes nas fontes,
com definição, fonte de referência e exemplo de uso em contexto educacional."
```

```
🔍 APROFUNDAMENTO CRÍTICO
"Quais limitações ou críticas às ideias de [Autor] são identificáveis
nas fontes? Há tensões entre as perspectivas apresentadas?"
```

```
✅ CHECAGEM DE CITAÇÃO
"O trecho '[inserir paráfrase]' está correto de acordo com [Fonte X]?
Se houver imprecisão, corrija e indique a página ou seção original."
```

---

## 🗂️ Estrutura do Repositório

```
miniguia-estudos-notebooklm/
│
├── README.md              ← Este arquivo (documentação completa)
├── fontes/
│   ├── links-fontes.md    ← Links e referências completas das fontes
│   └── notas-leitura.md   ← Anotações pessoais de leitura
└── prompts/
    └── prompts-reutilizaveis.md  ← Prompts em formato isolado para reuso
```

---

## 🚀 Reflexões Finais

Este projeto demonstrou que o **NotebookLM é um poderoso companheiro de estudo**, mas exige do usuário uma postura ativa e crítica:

1. **A qualidade da pergunta determina a qualidade da resposta** — investir em engenharia de prompts é essencial
2. **Verificação é inegociável** — citações geradas por IA precisam ser conferidas nas fontes originais
3. **A curadoria de fontes é o alicerce** — um caderno com fontes pobres produzirá respostas pobres, independentemente do prompt
4. **O erro é dado** — documentar as falhas (as "cicatrizes") é tão valioso quanto registrar os acertos

> *"A matemática é um assunto criativo, cheio de imaginação, intuição e beleza."*  
> — Jo Boaler, *Mathematical Mindsets* (2016)

---

## 👩‍💻 Sobre

Projeto desenvolvido como parte do desafio de portfólio da **DIO (Digital Innovation One)**.  
Tema integrado à pesquisa acadêmica em andamento sobre *Mentalidades Geométricas, OBMEP e GeoGebra 3D*.

[![DIO](https://img.shields.io/badge/DIO-Portfólio-blue)](https://www.dio.me)
[![GeoGebra](https://img.shields.io/badge/GeoGebra-3D-9B59B6)](https://www.geogebra.org/3d)
[![NotebookLM](https://img.shields.io/badge/NotebookLM-Google-4285F4)](https://notebooklm.google.com)
