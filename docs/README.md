# Formal Verification Engineering — Study Roadmap (`/docs`)

Base documental e curricular de **Verificação Formal de Software (32 Semanas · 6 Fases · 16 Estágios · 64 Módulos)**, pensada para conduzir estudantes e engenheiros do zero absoluto em lógica matemática e decidibilidade até prova dedutiva, model checking, interpretação abstrata, equivalência/validação de compiladores e síntese formal.

Acesse também o [**Roadmap Interativo (`index.html`)**](../index.html) para navegar visualmente pelas fases e acompanhar o progresso diretamente no navegador.

## Idiomas Disponíveis / Available Languages / 可用语言

* **Português (`pt/`):** [Visão Geral](./pt/README.md) · [Syllabus Completo](./pt/syllabus.md) · [Cronograma de 32 Semanas](./pt/schedule.md)
* **English (`en/`):** [Overview](./en/README.md) · [Complete Syllabus](./en/syllabus.md) · [32-Week Schedule](./en/schedule.md)
* **简体中文 (`zh-cn/`):** [课程概览](./zh-cn/README.md) · [完整教学大纲](./zh-cn/syllabus.md) · [32周学习计划](./zh-cn/schedule.md)

---

## Como Estudar Iterativamente Usando a Página

O roadmap foi desenhado para funcionar como um ambiente de estudo iterativo em ciclo contínuo, integrando a página interativa ([`index.html`](../index.html)), os guias de estágio em HTML (`pages/`) e os módulos teóricos em Markdown (`docs/`).

1. **Abra a página principal e configure o ambiente**
   * Abra [`../index.html`](../index.html) diretamente no navegador ou sirva a raiz do repositório localmente (`python3 -m http.server`).
   * Escolha o idioma no seletor superior (`PT`, `EN` ou `简体中文`) e alterne entre tema claro e escuro conforme o conforto visual. A preferência de idioma fica salva em `localStorage` (`fv_lang_v1`) e é compartilhada entre todas as páginas.

2. **Escolha o foco da iteração usando filtros e busca**
   * Na página principal, utilize os filtros de status (`Todos`, `Pendentes`, `Concluídos`) para isolar o que ainda falta estudar e a barra de busca para localizar conceitos ou ferramentas específicas (por exemplo: `Z3`, `TLA+`, `Lean`, `Alive2`).
   * Siga a ordem sequencial das **Fases 1 a 6** caso esteja começando do zero, pois cada estágio assume domínio gradual dos fundamentos de lógica, autômatos e especificação introduzidos nos estágios anteriores.

3. **Estude pela página do estágio e pelos módulos detalhados**
   * Entre na página de cada fase (por exemplo, [Fase 1 em Português](../pages/pt/phase-1/index.html)) ou abra diretamente a página do estágio (por exemplo, [Estágio 01](../pages/pt/phase-1/stage-01.html)) para consultar a visão geral do estágio (`.stage-guide`), pré-requisitos, roteiro teórico, entregável prático e checklist de tarefas.
   * Aprofunde cada tópico pelos **4 módulos por estágio** em `pages/docs/` (com equações renderizadas via KaTeX, diagramas Mermaid e barra superior de progresso de leitura) ou leia os arquivos originais em Markdown dentro de `docs/<idioma>/`.

4. **Execute o laboratório e marque o progresso somente após validar**
   * Ao concluir a leitura e implementar o entregável prático de um estágio (provas, modelos formais ou scripts de verificação), marque os itens da checklist na página do estágio e o checkbox de conclusão do estágio.
   * O progresso completo fica salvo localmente no navegador (`formal_verification_roadmap_v1`) e sincroniza automaticamente entre o roadmap principal, as páginas de fase, as páginas de estágio e os três idiomas.

5. **Revise em espiral antes de avançar**
   * Ao iniciar uma nova fase, filtre por `Concluídos` para revisar rapidamente definições, tabelas de símbolos e invariantes das fases anteriores — em especial as **Fases 1 e 2**, que sustentam todo o restante do currículo.
   * Siga o ritmo sugerido de **10 a 15 horas por semana** ao longo de 32 semanas detalhado no [Cronograma de 32 Semanas](./pt/schedule.md), ou utilize `Resetar progresso` quando quiser reiniciar um ciclo completo de estudos.

---

## Estrutura de Pastas / Directory Layout / 目录结构

```text
formalverification/
├── index.html                        # Página inicial interativa (PT / EN / ZH-CN)
├── docs/
│   ├── README.md                     # Guia central da documentação
│   ├── pt/                           # Currículo completo em Português
│   │   ├── README.md · syllabus.md · schedule.md
│   │   └── phase-1/ .. phase-6/      # 16 estágios · 64 módulos teóricos
│   ├── en/                           # Complete curriculum in English
│   │   ├── README.md · syllabus.md · schedule.md
│   │   └── phase-1/ .. phase-6/
│   └── zh-cn/                        # 简体中文完整课程
│       ├── README.md · syllabus.md · schedule.md
│       └── phase-1/ .. phase-6/
└── pages/
    ├── pt/ · en/ · zh-cn/            # Páginas HTML de fases e estágios com checklist
    └── docs/                         # Páginas HTML renderizadas dos Markdowns
```

---

## Contribuições

Este roadmap é um projeto vivo e **aceita contribuições** da comunidade. Toda ajuda para tornar o estudo de Verificação Formal mais acessível, rigoroso e prático é bem-vinda.

### Como você pode contribuir

* **Correções e clareza didática:** ajustes ortográficos, correções em demonstrações matemáticas, fórmulas KaTeX, tabelas de símbolos ou diagramas Mermaid.
* **Exercícios e laboratórios práticos:** exemplos comentados, contraexemplos ou mini-projetos reprodutíveis em ferramentas como Z3, cvc5, Lean 4, Rocq, Dafny, TLA+, Spin, CBMC, Kani, Frama-C, Alive2, Rosette e Strix.
* **Alinhamento trilíngue:** melhorias de tradução e consistência terminológica entre `docs/pt/`, `docs/en/` e `docs/zh-cn/`.
* **Melhorias na interface estática:** acessibilidade, navegação entre módulos, experiência de busca e responsividade das páginas HTML.

### Fluxo recomendado para enviar um Pull Request

1. Crie uma branch dedicada a partir de `main` (evite enviar alterações diretamente para `main`).
2. Ao editar conteúdo teórico, procure manter a mesma estrutura de seções e exemplos alinhada entre `docs/pt/`, `docs/en/` e `docs/zh-cn/`.
3. Valide todos os links internos e certifique-se de que fórmulas LaTeX e blocos Mermaid continuam válidos antes de submeter.
4. Abra um **Pull Request** descrevendo objetivamente **o que foi feito**, **por quê**, **resultados** e **quais verificações foram executadas**.
