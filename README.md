# PACK Interativo DAD — Trilha: Inovações Pedagógicas (Pack 01: Metanoia Docente)

> **Projeto Descomplicando a Docência (DAD)** · Recurso Educacional Aberto (REA) em formato de Simulação Interativa da Prática Docente  
> **Público:** Docentes, Coordenadores Pedagógicos, Orientadores e Formadores da Educação Básica  
> **Tecnologia:** HTML5 Semântico + CSS3 Responsivo (`@media print` A4) + JavaScript ES6+ Vanilla (Zero dependências)

---

## 1. Ficha Pedagógica

| Campo | Especificação |
| :--- | :--- |
| **Projeto** | Descomplicando a Docência (DAD) — Ecossistema MapEdTech |
| **Trilha de Aprendizagem** | Inovações Pedagógicas (Área #1 no MapEdTech — 159 cursos mapeados) |
| **Minicurso Piloto (Pack 01)** | *Metanoia Docente: Qual paradigma você pratica?* |
| **Estratégia Didática** | Microlearning + Aprendizagem Baseada em Casos (CBL) + Simulação Ramificada |
| **Carga Horária Sugerida** | 45 a 60 minutos (autoestudo assíncrono ou encontro formativo ATPC/HTPC) |
| **Alinhamento Normativo** | BNCC (Competências Gerais 1, 2, 4, 5, 6, 7, 8, 9 e 10), BNC-Formação (Res. CNE/CP nº 2/2019), LBI (Lei nº 13.146/2015), LGPD (Lei nº 13.709/2018) |
| **Referencial Base** | ENAP (2021) *Inovações em Tecnologia Educacional (Mód. 1)*; Cavalcante et al. (IPEA/ENAP, 2017) *Inovação no Setor Público*; Sakowski & Tóvolli (IPEA TD 2107, 2015) *Perspectivas da Complexidade para a Educação no Brasil* |
| **Acessibilidade** | WCAG 2.1 Nível AA (alto contraste >= 4.5:1, skip-link, ARIA, teclado, SVGs com `<title>` e `<desc>`) |
| **Telemetria / Privacidade** | Logs xAPI/H5P estritamente em memória RAM (`window.PACK_XAPI_LOG`), anonimizados, sem cookies ou PII (LGPD-compliant) |

---

## 2. Estrutura Dialógica e Recursos do Pack

1. **`#partiu` (Sensibilização):** Caso disparador realista (*"A Sala dos Sonhos que Ninguém Usava"*), painel de evidências do MapEdTech, **Infográfico SVG #1** (Mapa Conceitual de Paradigmas) e acordeão acessível de problematização com 4 provocações.
2. **`Bora lá!` (Simulador Ramificado):** Árvore de decisão em 3 estágios com ramificações reais, atualização em tempo real dos **4 indicadores de impacto ENAP** (*Gestão, Qualidade, Acesso/Equidade e Contemporaneidade*), **Infográfico SVG #2** (Fluxograma vivo) e feedback formativo imediato.
3. **`E aí, entendeu?` (Banco de 6 Casos Práticos):** Seis dilemas reais da Educação Básica (turmas heterogêneas, inclusão de estudantes neurodivergentes/DUA, adaptação curricular transdisciplinar, uso de IA generativa na avaliação, *Learning Analytics* na prevenção de evasão e mediação com famílias/divisor digital), acompanhados de **5 Infográficos SVG inline (#3 a #7)**, alternativas A–E, resolução comentada passo a passo e diagnóstico individual de todos os distratores.
4. **`Encarte Pedagógico Formador`:** Roteiro cronometrado de 60 minutos para ATPC/HTPC, rubrica formativa em 4 níveis, impressão A4 formatada (`@media print`) e console de exportação xAPI anonimizado.

---

## 3. Árvore de Diretórios

```text
pack-dad-inovacoes-pedagogicas/
├── index.html                  # Aplicação web semântica HTML5 + 7 SVGs inline acessíveis
├── css/
│   └── styles.css              # Design system mobile-first (:root), WCAG AA e @media print A4
├── js/
│   └── app.js                  # Motor ES6+ zero dependências (simulador, quiz, acordeão, xAPI)
├── docs/
│   ├── TRILHA_MINICURSOS.md    # Lista nominada dos 6 minicursos da trilha com objetivos
│   └── RELATORIO_USO_IA.md     # Transparência de IA e protocolo Human-in-the-Loop (HITL)
├── README.md                   # Documentação técnica e pedagógica do repositório
├── LICENSE                     # Licença MIT (aplicável ao código-fonte)
└── LICENSE-CONTENT.md          # Licença CC BY-SA 4.0 (aplicável ao conteúdo educacional)
```

---

## 4. Tutorial de Execução Local e Deploy

### 4.1 Execução Local (Offline / Sem Servidor)
Por não utilizar dependências externas nem chamadas de rede obrigatórias, basta:
1. Baixar ou clonar este repositório.
2. Abrir o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge ou Safari).
3. *(Opcional)* Para testes com servidor local:
   ```bash
   python3 -m http.server 8080
   # Acesse http://localhost:8080
   ```

### 4.2 Deploy no GitHub Pages (Gratuito)
1. Crie um repositório no GitHub (ex.: `dad-pack-metanoia-docente`) e envie todos os arquivos preservando a árvore de diretórios.
2. Acesse **Settings → Pages**.
3. Em **Source**, selecione **Deploy from a branch**, escolha `main` e pasta `/ (root)`, e clique em **Save**.
4. Em poucos minutos o Pack estará publicado em `https://<seu-usuario>.github.io/dad-pack-metanoia-docente/`.

### 4.3 Integração em AVAs (Moodle, Google Classroom, AVAMEC)
- **Link direto:** Publique via GitHub Pages ou Netlify e incorpore como recurso URL ou `<iframe>` responsivo.
- **Pacote offline (Moodle):** Compacte a pasta em `.zip`, envie como recurso **Arquivo** no Moodle, descompacte e defina `index.html` como arquivo principal.
- **Telemetria xAPI:** Para integração futura com LRS (Learning Record Store), intercepte `window.PACK_XAPI_LOG` respeitando o termo de consentimento institucional da LGPD.

---

## 5. Licenciamento Duplo

Este projeto adota **licenciamento duplo** para maximizar o reuso aberto tanto por desenvolvedores quanto por educadores:

* **Código-fonte (`index.html` estrutura, `css/styles.css`, `js/app.js`):** licenciado sob a **Licença MIT** — consulte [`LICENSE`](./LICENSE).
* **Conteúdo educacional (textos, casos práticos, roteiros de mediação, rubricas, lista de minicursos e infográficos SVG):** licenciado sob **Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0)** — consulte [`LICENSE-CONTENT.md`](./LICENSE-CONTENT.md).
