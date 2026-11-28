# Formulário de Avaliação — Artigo Curto WCIA

> Um formulário por revisor e por artigo. Preencha sem conversar com o outro revisor. Regras e fórmulas em [protocolo-revisao-wcia.md](protocolo-revisao-wcia.md).

## A. Identificação

| Campo | Resposta |
|---|---|
| ID do artigo (ex.: A1, A2) | |
| Título | |
| Link do artigo | |
| Revisor (código, ex.: R1) | |
| Perfil do revisor | ☐ [S] Segurança ☐ [M] ML/IA ☐ [G] Governança/Direito ☐ [I] Indústria |
| Conflito de interesse? | ☐ Não ☐ Sim (trocar revisor) |
| Tipo de artigo curto | ☐ Trabalho em andamento ☐ Proposta ☐ *Position paper* |
| Tópico(s) do WCIA | |
| Tempo gasto na revisão | ___ min |

## B. Triagem (marque "Não" se falhar; qualquer "Não" vira bandeira vermelha)

| Item | Sim | Não | Obs. |
|---|---|---|---|
| Modelo SBC de uma coluna, PDF | ☐ | ☐ | |
| ≤ 4 páginas (3 de corpo + 1 de referências) | ☐ | ☐ | |
| Anônimo (sem nomes, afiliações, autocitação identificável) | ☐ | ☐ | |
| Português ou inglês | ☐ | ☐ | |
| Dentro do escopo do WCIA | ☐ | ☐ | |
| Sem indício de plágio ou submissão múltipla | ☐ | ☐ | |
| Uso de IA generativa declarado, ou sem sinal de uso | ☐ | ☐ | |

## C. Resumo da contribuição (2–3 linhas, com suas palavras)

>

## D. Notas por critério

Notas: 1 muito fraco · 2 fraco · 3 aceitável · 4 bom · 5 excelente.
Confiança: 1 fora da minha área · 2 conheço o tema · 3 especialista.

| # | Critério (peso padrão) | Nota (1–5) | Confiança (1–3) | Justificativa (obrigatória se nota ≤ 2 ou = 5) |
|---|---|---|---|---|
| C1 | Aderência ao escopo do WCIA (10) | | | |
| C2 | Originalidade e potencial de contribuição (20) | | | |
| C3 | Solidez técnica e metodológica (20) | | | |
| C4 | Modelo de ameaça e realismo adversarial (15) | | | |
| C5 | Reprodutibilidade e artefatos (10) | | | |
| C6 | Clareza e organização (10) | | | |
| C7 | Ética, responsabilidade e conformidade (15) | | | |

Pesos para *Proposta*: 10/25/15/15/5/10/20. Para *Position paper*: 10/30/15/10/5/15/15.

**Escore individual** $S_r = \sum_i \frac{w_i}{100}\cdot\frac{n_i-1}{4}\cdot 10$ = ______ (0–10)

### Checklist técnico de apoio para C3 e C4 (marque o que se aplica)
- ☐ Modelo de ameaça explícito (objetivo, conhecimento, capacidade, acesso)
- ☐ *Baseline* adequado e comparação justa
- ☐ Sem vazamento entre treino e teste; dados representativos
- ☐ Métricas adequadas (ex.: não só acurácia em dados desbalanceados; ASR com definição clara de sucesso)
- ☐ Defesa avaliada contra ataque adaptativo (se o artigo propõe defesa)
- ☐ Conclusões proporcionais à evidência
- ☐ Modelos, versões, *prompts* e parâmetros descritos

## E. Pontos fortes (até 3)
1.
2.
3.

## F. Pontos fracos (até 3)
1.
2.
3.

## G. O que precisa mudar para a versão final (obrigatório vs. sugerido)
- **Obrigatório:**
- **Sugerido:**

## H. Bandeiras vermelhas
☐ Nenhuma ☐ Quebra de anonimato ☐ Formato/páginas ☐ Plágio ☐ Conclusão sem evidência ☐ Risco ético grave ☐ IA generativa não declarada
Explique:

## I. Recomendação geral

| −3 Rejeição forte | −2 Rejeição | −1 Rejeição fraca | +1 Aceitação fraca | +2 Aceitação | +3 Aceitação forte |
|---|---|---|---|---|---|
| ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

**Confiança geral na avaliação:** ☐ 1 baixa ☐ 2 média ☐ 3 alta

**Seria um bom artigo para premiação de melhor artigo curto?** ☐ Sim ☐ Não

## J. Comentários confidenciais para o editor (não vão para os autores)

>

## K. Declaração do revisor
☐ Não enviei o texto do artigo a ferramentas de IA generativa externas.
☐ Usei IA generativa só para revisar a linguagem do meu parecer (qual: ______).
☐ Não tentei descobrir a autoria do artigo.

---

# Planilha de Consolidação (por artigo)

| Critério | w | R1 nota (conf.) | R2 nota (conf.) | R3 nota (conf.) | $\bar n_i$ ponderada | contribuição $\frac{w_i}{100}\cdot\frac{\bar n_i-1}{4}\cdot10$ |
|---|---|---|---|---|---|---|
| C1 | | | | | | |
| C2 | | | | | | |
| C3 | | | | | | |
| C4 | | | | | | |
| C5 | | | | | | |
| C6 | | | | | | |
| C7 | | | | | | |
| **S final** | | | | | | |

| Item | R1 | R2 | R3 |
|---|---|---|---|
| Escore individual $S_r$ | | | |
| Recomendação (−3 a +3) | | | |
| Bandeiras vermelhas | | | |

- Divergência ≥ 3 pontos ou recomendações com sinais opostos? ☐ Não ☐ Sim → resumo da discussão:
- **Meta-parecer (3–5 linhas):**

---

# Folha de Decisão Editorial (preenchida pelo outro grupo)

| Campo | Resposta |
|---|---|
| Artigo (ID, título, link) | |
| Grupo editor | |
| S final | |
| Bandeiras vermelhas não resolvidas | |
| Regra sugerida (≥ 7 aceitar · 5–7 zona cinza · < 5 rejeitar) | |
| **Decisão** | ☐ Aceitar ☐ Aceitar com ressalvas obrigatórias ☐ Rejeitar |
| Justificativa (cite os pareceres) | |
| Ressalvas obrigatórias para a versão final | |
