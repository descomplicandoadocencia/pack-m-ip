# PACK Interativo DAD — Inovações Pedagógicas
Recurso educacional aberto do Projeto **Descomplicando a Docência (DAD)** para formação inicial e continuada de docentes da Educação Básica.
O conteúdo principal está concentrado em [`index.html`](./index.html), uma aplicação web responsiva, acessível e executável diretamente no navegador. Os arquivos `css/styles.css` e `js/app.js` não são necessários: o CSS e o JavaScript atuais estão incorporados ao `index.html`.
## Ficha Pedagógica
| Campo | Especificação |
| :--- | :--- |
| **Produto** | PACK Piloto Interativo: *Inovação Pedagógica e Dilemas do Chão da Escola* |
| **Projeto / organização** | Descomplicando a Docência (DAD) |
| **Trilha** | Inovações Pedagógicas |
| **Público-alvo** | Docentes, coordenadores pedagógicos, orientadores educacionais e formadores da Educação Básica |
| **Modalidade** | Formação presencial, semipresencial ou autoestudo assíncrono |
| **Carga horária sugerida** | 45 a 60 minutos |
| **Estratégias didáticas** | Sensibilização por contexto real, problematização, microlearning, tomada de decisão e quiz formativo |
| **Objetivos** | Problematizar o uso intencional da tecnologia na prática docente; reconhecer barreiras de acesso e de aprendizagem; aplicar critérios de desenho instrucional inclusivo; tomar decisões alinhadas à legislação e às políticas educacionais |
| **Alinhamentos** | BNCC, BNC-Formação, Lei Brasileira de Inclusão (Lei nº 13.146/2015) e LGPD (Lei nº 13.709/2018) |
| **Formato de entrega** | Página HTML5 responsiva, com navegação por quatro telas, teclado, impressão em A4 e telemetria em memória |
| **Tecnologia** | HTML5, CSS3 e JavaScript ES6+; sem framework ou dependência externa |
| **Acessibilidade** | Navegação por abas, link para pular conteúdo, estados ARIA, foco por teclado, SVG com título e descrição, contraste compatível com WCAG 2.1 AA |
## Relação entre a Ficha e o `index.html`
O `index.html` implementa o percurso da ficha em quatro etapas correspondentes aos elementos pedagógicos abaixo:
| Etapa no arquivo | Identificador HTML | Função pedagógica |
| :--- | :--- | :--- |
| **1. #partiu** | `screen-0` | Contextualização, problematização investigativa e infográfico SVG do percurso formativo |
| **2. Bora lá!** | `screen-1` | Microlearning em três cards sobre evidências, desenho instrucional inclusivo e escolha de estratégias |
| **3. E aí, entendeu?** | `screen-2` | Dilema escolar interativo com alternativas, feedback imediato e identificação de acertos e distratores |
| **4. Encarte Docente** | `screen-3` | Síntese normativa, orientação de governança, telemetria da sessão e exportação em PDF/A4 |

Na navegação superior, `#partiu`, `Bora lá!`, `E aí, entendeu?` e `Encarte Docente` representam as quatro telas do percurso. Os botões anterior/próximo e os atalhos `Alt + seta esquerda/direita` alteram a tela exibida. O conteúdo completo também é estruturado para impressão com `@media print`.
O **Encarte Pedagógico** está integrado à quarta tela do `index.html`. Ele reúne o alinhamento normativo, a acessibilidade, a privacidade e o status da telemetria. A ação “Exportar PDF (A4)” chama a impressão do navegador. Para usá-lo em ATPC/HTPC, configure papel A4 e, quando necessário, desabilite cabeçalhos e rodapés do navegador.
## Recursos implementados no `index.html`
- Cabeçalho institucional e navegação por progresso.
- Infográfico SVG inline com descrição acessível.
- Acordeão de problematização.
- Carrossel com três cards de microlearning.
- Um dilema com alternativas e feedback formativo.
- Quadro de alinhamento normativo e privacidade.
- Registro de interações em `window.PACK_XAPI_LOG`, sem cookies ou PII.
- Compatibilidade com despacho H5P/xAPI quando disponível.
- Layout responsivo e versão para impressão em A4.
Alguns textos do arquivo permanecem como modelos ou espaços reservados. Antes de uso formativo, o responsável pedagógico deve substituí-los pelos casos, evidências e objetivos finais aprovados pelo projeto.
## Execução local
O PACK não possui dependências externas nem processo de build:
```bash
git clone https://github.com/descomplicandoadocencia/pack-m-ip.git
cd pack-m-ip
python3 -m http.server 8080
```
Acesse `http://localhost:8080`. Também é possível abrir o [`index.html`](./index.html) diretamente em um navegador moderno.
## Publicação no GitHub Pages
1. Mantenha o `index.html` na raiz do repositório.
2. Em **Settings → Pages**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`.
4. Confirme a publicação em **Save**.
## Uso em AVAs
- **Link ou iframe:** publique o resultado no GitHub Pages ou em hospedagem institucional e insira o endereço em Moodle, Google Classroom ou AVAMEC.
- **Pacote offline:** compacte a pasta em `.zip`, hospede o recurso no ambiente virtual e defina `index.html` como ponto de entrada.
- **Telemetria:** `PACK_XAPI_LOG` é mantido apenas na memória da sessão. Integrações externas devem seguir o termo de consentimento institucional e a LGPD.
## Licenciamento
Este projeto adota licenciamento duplo:
- **Código-fonte HTML/CSS/JavaScript:** [Licença MIT](./LICENSE).
- **Conteúdo educacional:** [Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional](./LICENSE-CONTENT.md).

## Como citar este PACK conforme a ABNT
Para referências em trabalhos acadêmicos, planos de formação ou documentos institucionais, considere o Pack como uma autoria coletiva do Projeto **Descomplicando a Docência (DAD)**.
### Referência — ABNT NBR 6023
Sugestão para o repositório completo:
> DESCOMPLICANDO A DOCÊNCIA (DAD). **PACK Interativo DAD — Inovações Pedagógicas**. [S. l.]: Projeto Descomplicando a Docência, 2026. Disponível em: https://github.com/descomplicandoadocencia/pack-m-ip. Acesso em: 27 dez. 2026.
Sugestão para a experiência exibida no arquivo `index.html`:
> DESCOMPLICANDO A DOCÊNCIA (DAD). **PACK Piloto: Inovação Pedagógica e Dilemas do Chão da Escola**. [S. l.: s. n.], 2026. 1 recurso eletrônico (HTML). Disponível em: https://github.com/descomplicandoadocencia/pack-m-ip/blob/main/index.html. Acesso em: 27 dez. 2026.
### Citação no texto
No sistema autor-data, utilize:
- Primeira menção ou menção direta: `(DESCOMPLICANDO A DOCÊNCIA, 2026)`;
- Forma narrativa: `Descomplicando a Docência (DAD, 2026)`.
Sempre que citar uma adaptação ou transcrição de conteúdo, indique a mudança e mantenha a licença CC BY-SA 4.0. Exemplo: `(DESCOMPLICANDO A DOCÊNCIA, 2026, adaptado)`.
### Dados sugeridos para atribuição
- **Autor institucional:** Projeto Descomplicando a Docência (DAD)
- **Título:** PACK Interativo DAD — Inovações Pedagógicas
- **Ano:** 2026
- **Versão:** conteúdo disponível neste repositório
- **Licença:** Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional
- **Endereço:** https://github.com/descomplicandoadocencia/pack-m-ip
### Ao adaptar o conteúdo
Uma atribuição que se adeque à licença deve informar:
1. o título do PACK e o nome do Projeto DAD;
2. o endereço do repositório original;
3. o fato de que houve alterações, quando houver;
4. o tipo de licença do original e o modo de distribuição da adaptação.
Exemplo curto:
> Adaptado de “PACK Interativo DAD — Inovações Pedagógicas”, do Projeto Descomplicando a Docência (DAD), disponível em https://github.com/descomplicandoadocencia/pack-m-ip, CC BY-SA 4.0.
