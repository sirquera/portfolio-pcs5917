# Protocolo de Revisão de Artigos Curtos — WCIA (SBSeg 2026)

**Disciplina:** PCS5917 — IA Adversarial (USP), Aula 09 (Revisão de Artigos) — feita individualmente, em acordo com o professor
**Autora:** Glaucia Rodrigues Sirquera Santana
**Escopo:** artigos curtos do *Workshop de Cibersegurança em IA* (WCIA/SBSeg 2026): https://www.sbseg2026.uff.br/workshops/wcia/

---

## 1. Contexto: o que o WCIA pede

| Item | Regra do WCIA | Como o protocolo usa |
|---|---|---|
| Tipo de artigo curto | até **4 páginas** (3 de corpo + 1 de referências/apêndices); trabalho em andamento, proposta ou *position paper* | Critérios ajustados ao tipo declarado (seção 4.2) |
| Formato | modelo SBC de **uma coluna**, PDF, português ou inglês | Checagem de triagem (Fase 1) |
| Revisão | **duplo-cega**, submissão anônima, sistema JEMS3 | Quebra de anonimato é bloqueio na triagem |
| Escopo | ataques (poisoning, evasão, backdoor, extração, *membership inference*, *prompt injection*, *jailbreak*, *prompt leakage*, multimodal, cadeia de suprimentos, *red teaming*); defesa e robustez (RAG seguro, *fine-tuning* seguro, monitoramento); segurança de pipelines e multiagentes; privacidade (DP, aprendizado federado); métricas, benchmarks, *testbeds* e reprodutibilidade; XAI, governança, LGPD/GDPR, estudos de caso | Critério C1 (aderência) |
| Ênfase declarada | "avaliação empírica, reprodutibilidade e cenários realistas" | Pesos maiores em C3, C4 e C5 |
| IA generativa | segue o **Código de Conduta da SBC** (2024): uso de IA generativa para gerar, escrever ou revisar conteúdo deve ser **declarado explicitamente** no artigo (ferramentas e onde foram usadas); IA não pode ser autora; os autores seguem responsáveis pelo conteúdo, inclusive plágio | Checagem na triagem e no critério C7; regra também para os revisores (seção 6) |
| Processo real em 2026 | 48 submissões, ≥3 revisões por artigo, 45 membros no comitê, aceitação de 33,3% (36,4% nos curtos); o site reporta a "média ponderada das avaliações (WAvg)" | Nosso escore final também é uma média ponderada (seção 5) |

---

## 2. Princípios do protocolo (e por que)

1. **Rubrica explícita com critérios separados.** A literatura mostra baixa concordância entre revisores em decisões de aceite (Cicchetti, 1991; Cortes & Lawrence, 2021, no experimento do NeurIPS 2014, em que cerca de metade dos aceitos mudaria de decisão com outro comitê). Pedir notas por critério, com perguntas-guia, reduz a variação que vem de cada revisor interpretar "qualidade" de um jeito diferente (Shah, 2022).
2. **Confiança por critério, não só global.** Nosso grupo tem revisores com backgrounds diferentes (segurança, ML, direito/governança, indústria). Um especialista em direito pode avaliar muito bem ética e LGPD, mas ter pouca confiança no modelo de ameaça de um ataque de evasão. Ponderar cada nota pela confiança **naquele critério** aproveita o melhor de cada perfil em vez de descartar quem não é da área técnica.
3. **Atribuição complementar.** Cada artigo recebe pelo menos um revisor técnico do subtema (IA ou segurança) e um revisor de outro perfil, seguindo a ideia de atribuição justa e com cobertura de competências (Stelmakh, Shah & Singh, 2021).
4. **Critérios específicos de segurança em ML.** Avaliamos armadilhas conhecidas da área: modelo de ameaça implícito, *baseline* fraco, vazamento de dados entre treino e teste, avaliação só com ataques não adaptativos, métricas inadequadas para dados desbalanceados (Arp et al., 2022; Carlini et al., 2019).
5. **Proporcionalidade ao artigo curto.** Um texto de 3 páginas não precisa ter avaliação completa; precisa ter uma ideia clara, uma justificativa plausível e um plano ou evidência preliminar que convença. Os pesos e perguntas mudam conforme o tipo (seção 4.2), como recomendam padrões empíricos por tipo de estudo (Ralph et al., 2020).
6. **Duplo-cego de verdade.** O anonimato reduz o viés a favor de autores e instituições famosas (Tomkins, Zhang & Heavlin, 2017; Lee et al., 2013). Revisores não buscam o título na web antes de enviar o parecer.
7. **Separar nota de decisão.** O revisor dá notas e uma recomendação; a decisão é do editor (no nosso caso, o outro grupo), que lê os comentários e não só o número. O escore orienta, não decide sozinho.

---

## 3. Fluxo do processo

```
Fase 1  Triagem (editor, ~5 min/artigo)        -> passa / desk reject
Fase 2  Atribuição por perfil                  -> >= 2 revisores por artigo
Fase 3  Revisão individual (45-60 min/artigo)  -> formulário preenchido
Fase 4  Consolidação                           -> escore ponderado + divergências
Fase 5  Decisão editorial (outro grupo)        -> aceitar / aceitar c/ ressalvas / rejeitar
```

### Fase 1 — Triagem (checklist de bloqueio)
Qualquer "não" leva à rejeição sem revisão (*desk reject*), com justificativa:

- [ ] Modelo SBC de uma coluna, em PDF
- [ ] Até 4 páginas no total (3 de corpo + 1 de referências/apêndices)
- [ ] Anônimo: sem nomes, afiliações, agradecimentos identificáveis ou autocitações na primeira pessoa ("nosso trabalho anterior [X]")
- [ ] Em português ou inglês
- [ ] Dentro do escopo do WCIA (pelo menos um tópico da chamada)
- [ ] Sem indício de plágio ou submissão múltipla
- [ ] Se há sinal claro de texto gerado por IA, existe a declaração exigida pelo Código de Conduta da SBC (se faltar, não é bloqueio automático: vira pendência obrigatória na decisão)

### Fase 2 — Atribuição
1. Cada revisor declara seu perfil (pode marcar mais de um): **[S]** segurança/redes, **[M]** ML/IA, **[G]** governança/direito/ética, **[I]** indústria/prática.
2. Cada artigo recebe **≥ 2 revisores**, sendo **pelo menos um [S] ou [M]** compatível com o tema, e de preferência um segundo com perfil diferente.
3. Conflito de interesse: não revisa quem é coautor, orientador, colega de laboratório ou quem reconhece a autoria. Nesse caso, troca o revisor.

### Fase 3 — Revisão individual
Cada revisor preenche o [formulário](formulario-avaliacao-wcia.md) de forma independente, **sem conversar com o outro revisor antes de enviar**. Ordem sugerida: ler o resumo e a conclusão, identificar a contribuição alegada, ler o resto e só então dar as notas.

### Fase 4 — Consolidação
- Calcular o escore de cada critério e o escore final (seção 5).
- **Divergência:** se as notas finais de dois revisores diferem em **≥ 3 pontos** (escala 0–10) ou as recomendações têm sinais opostos (um positivo e um negativo), os revisores conversam por até 10 minutos, podendo ajustar notas com justificativa escrita. Se a divergência continuar, ela é registrada para o editor.
- Um dos revisores escreve um **meta-parecer** curto (3–5 linhas) com pontos fortes, pontos fracos e o que falta.

### Fase 5 — Decisão editorial (feita pelo outro grupo)
O grupo editor recebe: PDF do artigo, formulários preenchidos, planilha de escore e meta-parecer. Aplica a regra da seção 5.3 e registra a decisão com justificativa.

---

## 4. Critérios de avaliação

### 4.1 Critérios, pesos e perguntas-guia

Notas de **1 a 5** (1 = muito fraco, 2 = fraco, 3 = aceitável, 4 = bom, 5 = excelente).

| # | Critério | Peso | Perguntas-guia |
|---|---|---|---|
| C1 | **Aderência ao escopo do WCIA** | 10 | O tema cabe em algum tópico da chamada? O artigo é sobre segurança *de* IA ou *com* IA, e isso fica claro? |
| C2 | **Originalidade e potencial de contribuição** | 20 | A contribuição está explícita? O que há de novo em relação aos trabalhos citados? Gera discussão interessante no workshop? |
| C3 | **Solidez técnica e metodológica** | 20 | O método é adequado à pergunta? Há *baseline* razoável? Os dados são adequados (sem vazamento treino/teste, sem viés de amostragem)? As métricas fazem sentido? As conclusões são proporcionais à evidência? |
| C4 | **Modelo de ameaça e realismo adversarial** | 15 | O adversário está definido (objetivo, conhecimento, capacidade, acesso white/black-box)? O cenário é realista? Defesas são testadas contra ataques adaptativos? |
| C5 | **Reprodutibilidade e artefatos** | 10 | Há detalhes suficientes (modelos e versões, *prompts*, parâmetros, *seeds*, datasets)? Código ou dados disponíveis ou prometidos? |
| C6 | **Clareza e organização** | 10 | Dá para entender a contribuição em 3 páginas? Figuras e tabelas ajudam? A redação está correta? |
| C7 | **Ética, responsabilidade e conformidade** | 15 | Há divulgação responsável de vulnerabilidades e ataques? Dados pessoais respeitam a LGPD? O uso de IA generativa está declarado (Código de Conduta SBC)? Limitações e riscos de uso dual são discutidos? |
| | **Total** | **100** | |

### 4.2 Ajuste por tipo de artigo curto
O revisor marca o tipo declarado (ou inferido). Os pesos mudam assim:

| Tipo | C2 | C3 | C4 | C5 | Observação |
|---|---|---|---|---|---|
| **Trabalho em andamento (com resultados preliminares)** | 20 | 20 | 15 | 10 | pesos padrão |
| **Proposta (sem resultados)** | 25 | 15 | 15 | 5 | C3 avalia o **plano** de avaliação; C5 avalia o que se promete liberar |
| **Position paper** | 30 | 15 | 10 | 5 | C3 avalia a **qualidade do argumento** e o uso da literatura |

Para manter o total em 100, C6 e C7 também mudam. Pesos finais por tipo:

> Proposta: C1 10 · C2 25 · C3 15 · C4 15 · C5 5 · C6 10 · C7 20 (=100). Position paper: C1 10 · C2 30 · C3 15 · C4 10 · C5 5 · C6 15 · C7 15 (=100).

### 4.3 Confiança por critério
Para cada critério, o revisor marca sua confiança: **1** = fora da minha área, **2** = conheço o tema, **3** = sou especialista. Não existe "não sei": quem não domina um critério dá a melhor nota que consegue e marca confiança 1.

---

## 5. Escore e regra de decisão

### 5.1 Escore de cada critério (combinando os revisores)
Para o critério *i*, com notas $n_{r,i}$ (1–5) e confianças $c_{r,i}$ (1–3) de cada revisor *r*:

$$\bar n_i = \frac{\sum_r c_{r,i}\, n_{r,i}}{\sum_r c_{r,i}}$$

### 5.2 Escore final (0 a 10)

$$S = \sum_i \frac{w_i}{100} \cdot \frac{\bar n_i - 1}{4} \cdot 10$$

Também se calcula o escore individual de cada revisor (mesma fórmula, só com as notas dele), para ver divergência.

**Exemplo.** Artigo tipo "trabalho em andamento", revisor A [M] e revisor B [G]:

| Critério | w | A: nota (conf.) | B: nota (conf.) | $\bar n_i$ | contribuição |
|---|---|---|---|---|---|
| C1 | 10 | 5 (3) | 4 (2) | 4,60 | 0,90 |
| C2 | 20 | 4 (3) | 3 (2) | 3,60 | 1,30 |
| C3 | 20 | 3 (3) | 4 (1) | 3,25 | 1,13 |
| C4 | 15 | 2 (3) | 3 (1) | 2,25 | 0,47 |
| C5 | 10 | 2 (3) | 2 (2) | 2,00 | 0,25 |
| C6 | 10 | 4 (2) | 4 (3) | 4,00 | 0,75 |
| C7 | 15 | 3 (1) | 2 (3) | 2,25 | 0,47 |
| | | | | **S** | **5,26** |

Repare que a nota baixa de B em ética (C7, confiança 3) pesou mais que a nota de A (confiança 1), e o contrário em C3 e C4.

### 5.3 Regra de decisão (sugestão ao editor)

| Condição | Recomendação |
|---|---|
| Alguma bandeira vermelha (seção 5.4) não resolvida | **Rejeitar** |
| S ≥ 7,0 e nenhum C com $\bar n_i$ < 2 | **Aceitar** |
| 5,0 ≤ S < 7,0 | **Zona cinza**: editor decide lendo comentários e meta-parecer; pode aceitar com ressalvas obrigatórias |
| S < 5,0 | **Rejeitar** |

Além do escore, cada revisor dá uma **recomendação geral** de −3 a +3 (escala usada no JEMS da SBC: −3 rejeição forte … +3 aceitação forte). Se a recomendação e o escore apontarem em direções opostas (por exemplo, S ≥ 7 com recomendação negativa), o editor lê a justificativa antes de decidir. Isso evita que a fórmula esconda um problema que o revisor viu.

Para calibrar: o WCIA 2026 aceitou cerca de **1 em cada 3** artigos curtos. Se a nossa regra aceitar todos os artigos revisados, o limiar provavelmente está frouxo.

### 5.4 Bandeiras vermelhas (bloqueiam o aceite)
- Quebra de anonimato
- Fora do formato ou do limite de páginas
- Plágio, autoplágio ou submissão múltipla
- Conclusão principal sem nenhuma evidência ou argumento que a sustente
- Risco ético grave (por exemplo, publicação de *exploit* funcional contra sistema em produção sem divulgação responsável, ou uso de dados pessoais sem base legal)
- Uso de IA generativa evidente e não declarado, quando os autores não corrigirem na versão final

---

## 6. Regras para os revisores

1. **Confidencialidade.** O artigo em revisão é confidencial. Não envie o texto do artigo para ferramentas de IA generativa externas (ChatGPT, Gemini, Claude etc.): isso tira o texto do controle dos autores e quebra o sigilo. Essa é a mesma lógica de políticas como a do NIH (NOT-OD-23-149, 2023), que proíbe esse uso em revisões.
2. **IA só como apoio de linguagem no seu próprio texto**, se for o caso, e declarando isso no formulário. A opinião e a avaliação têm que ser suas. Há evidência de que uma parte crescente dos pareceres em conferências de IA já é escrita com LLMs (Liang et al., 2024), o que reduz a especificidade dos comentários.
3. **Parecer construtivo e específico.** Aponte trecho ou seção. Diga o que mudaria sua nota. Evite comentários sobre os autores (só sobre o texto).
4. **Sem busca pela autoria.** Não procure o título em buscadores ou arXiv antes de enviar.
5. **Tempo-alvo:** 45 a 60 minutos por artigo curto.

---

## 7. Referências

- ARP, D. et al. Dos and Don'ts of Machine Learning in Computer Security. In: *USENIX Security Symposium*, 2022.
- CARLINI, N. et al. On Evaluating Adversarial Robustness. *arXiv:1902.06705*, 2019.
- CICCHETTI, D. V. The reliability of peer review for manuscript and grant submissions: A cross-disciplinary investigation. *Behavioral and Brain Sciences*, v. 14, n. 1, p. 119–135, 1991.
- CORTES, C.; LAWRENCE, N. D. Inconsistency in Conference Peer Review: Revisiting the 2014 NeurIPS Experiment. *arXiv:2109.09774*, 2021.
- LEE, C. J.; SUGIMOTO, C. R.; ZHANG, G.; CRONIN, B. Bias in peer review. *Journal of the American Society for Information Science and Technology*, v. 64, n. 1, p. 2–17, 2013.
- LIANG, W. et al. Monitoring AI-Modified Content at Scale: A Case Study on the Impact of ChatGPT on AI Conference Peer Reviews. In: *ICML*, 2024.
- NIH. *NOT-OD-23-149: The Use of Generative Artificial Intelligence Technologies is Prohibited for the NIH Peer Review Process*, 2023.
- RALPH, P. et al. Empirical Standards for Software Engineering Research (ACM SIGSOFT). *arXiv:2010.03525*, 2020.
- SBC. *Código de Conduta da Sociedade Brasileira de Computação* (seção sobre uso de IA generativa), 2024. https://sol.sbc.org.br/index.php/indice/conduta
- SHAH, N. B. Challenges, Experiments, and Computational Solutions in Peer Review. *Communications of the ACM*, v. 65, n. 6, p. 76–87, 2022.
- STELMAKH, I.; SHAH, N. B.; SINGH, A. PeerReview4All: Fair and Accurate Reviewer Assignment in Peer Review. *Journal of Machine Learning Research*, v. 22, 2021.
- TOMKINS, A.; ZHANG, M.; HEAVLIN, W. D. Reviewer bias in single- versus double-blind peer review. *PNAS*, v. 114, n. 48, p. 12708–12713, 2017.
- WCIA 2026. Workshop de Cibersegurança em IA — SBSeg 2026. https://www.sbseg2026.uff.br/workshops/wcia/
