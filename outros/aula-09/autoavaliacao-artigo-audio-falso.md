# Autoavaliação — Artigo Curto WCIA (formulário da Aula 07)

> Revisão interna feita antes da entrega, usando o [formulário WCIA](formulario-avaliacao-wcia.md). Serve para achar o que corrigir no artigo, não substitui a revisão por pares.

## A. Identificação

| Campo | Resposta |
|---|---|
| ID do artigo | A-audio (autoavaliação) |
| Título | Atalhos de Silêncio na Detecção de Áudio Falso: Uma Avaliação com Features Clássicas no ASVspoof 2019 LA |
| Link do artigo | Projeto no Overleaf (privado) |
| Revisor | R0 (autoavaliação) |
| Perfil do revisor | ☒ [M] ML/IA |
| Conflito de interesse? | Sim, é autoavaliação (não vale como parecer externo) |
| Tipo de artigo curto | ☒ Trabalho em andamento |
| Tópico(s) do WCIA | Robustez de modelos de ML; deepfakes e mídia sintética; avaliação de detectores |
| Tempo gasto na revisão | 30 min |

## B. Triagem

| Item | Sim | Não | Obs. |
|---|---|---|---|
| Modelo SBC de uma coluna, PDF | ☒ | ☐ | Modelo "SBC Conferences Template" no Overleaf |
| ≤ 4 páginas (3 de corpo + 1 de referências) | ☒ | ☐ | Compila em 4 páginas. Conferir se o corpo termina na página 3 ou entra na 4 |
| Anônimo | ☐ | ☒ | **Versão atual tem nome, afiliação e nota de rodapé com link do repositório.** Para submissão duplo-cega, anonimizar |
| Português ou inglês | ☒ | ☐ | Português, com abstract em inglês |
| Dentro do escopo do WCIA | ☒ | ☐ | |
| Sem indício de plágio ou submissão múltipla | ☒ | ☐ | |
| Uso de IA generativa declarado | ☒ | ☐ | Seção existe, mas o texto ainda está como `\todo` |

## C. Resumo da contribuição

Avalia detectores leves de áudio falso (136 features clássicas do pyAudioAnalysis e 7 classificadores) num subconjunto balanceado do ASVspoof 2019 LA, com validação agrupada por locutor e teste com locutores e ataques não vistos. Mostra que quatro meta-features de duração e silêncio, sem informação da voz, já detectam falsos (EER 26,3%) e reduzem a EER do detector de 14,0% para 10,8%, confirmando o atalho de silêncio de Müller et al. com features clássicas.

## D. Notas por critério (pesos de Trabalho em andamento)

| # | Critério (peso) | Nota | Confiança | Justificativa |
|---|---|---|---|---|
| C1 | Aderência ao escopo (10) | 4 | 3 | Detector sob ataque, generalização para ataques novos e atalho explorável |
| C2 | Originalidade (20) | 3 | 2 | Replica Müller et al. com features clássicas; a medida direta do atalho é útil, mas incremental |
| C3 | Solidez técnica (20) | 4 | 3 | CV agrupada por locutor, dev e eval separados, seleção de features dentro do fold. Falta comparar com os *baselines* oficiais (CQCC-GMM, LFCC-GMM) e a análise por ataque |
| C4 | Modelo de ameaça (15) | 3 | 3 | O atacante aparece só na discussão; não há parágrafo com objetivo, conhecimento e capacidade. O ataque de silêncio é sugerido, mas não testado |
| C5 | Reprodutibilidade (10) | 4 | 3 | Colab CPU, parâmetros descritos, código público. Faltam semente e versões das bibliotecas no texto |
| C6 | Clareza (10) | 4 | 2 | Texto direto, tabelas claras. Introdução absorveu os trabalhos relacionados, o que é aceitável em 4 páginas |
| C7 | Ética (15) | 3 | 2 | Dataset público e declaração de IA, mas sem frase sobre uso dual (o atalho ensina a burlar detectores) |

**Escore individual** S = 0,75 + 1,00 + 1,50 + 0,75 + 0,75 + 0,75 + 0,75 = **6,25 / 10** (zona cinza, 5 a 7)

Subindo C4 e C7 de 3 para 4 com as mudanças obrigatórias abaixo, o escore vai para **7,0** (faixa de aceitação).

### Checklist técnico (C3 e C4)
- ☐ Modelo de ameaça explícito (objetivo, conhecimento, capacidade, acesso)
- ☐ *Baseline* adequado e comparação justa (faltam os baselines oficiais do ASVspoof 2019)
- ☒ Sem vazamento entre treino e teste; dados representativos
- ☒ Métricas adequadas (EER e AUC em dados balanceados)
- ☐ Defesa avaliada contra ataque adaptativo (não se aplica diretamente; citado como trabalho futuro)
- ☒ Conclusões proporcionais à evidência
- ☒ Modelos, versões e parâmetros descritos (exceto versões de biblioteca e semente)

## E. Pontos fortes
1. Protocolo cuidadoso contra vazamento: CV agrupada por locutor e seleção de features dentro de cada fold.
2. Medida direta e simples do atalho de silêncio, com números nos dois classificadores.
3. Reprodutível em CPU gratuita, em minutos.

## F. Pontos fracos
1. Modelo de ameaça implícito.
2. Sem comparação com os baselines oficiais do desafio e sem resultado por ataque (A07–A19).
3. O ataque de silêncio (cortar ou preencher silêncio) é proposto, mas não executado.

## G. O que mudar para a versão final
- **Obrigatório:**
  - Anonimizar a versão de submissão: autor, afiliação, e-mail e nota com link do repositório.
  - Preencher a declaração de uso de IA generativa.
  - Adicionar 2 a 3 linhas de modelo de ameaça na Metodologia (texto sugerido abaixo).
  - Adicionar 1 frase sobre uso dual em Ameaças à validade (texto sugerido abaixo).
- **Sugerido:**
  - Citar os baselines oficiais do ASVspoof 2019 LA (CQCC-GMM e LFCC-GMM) para situar as EERs.
  - Mencionar semente e versões de scikit-learn e pyAudioAnalysis.
  - Se sobrar espaço, figura com taxa de detecção por ataque.

### Texto sugerido (cabe no limite se trocar por frases equivalentes)

**Modelo de ameaça (Metodologia):**
> \textbf{Modelo de ameaça.} O adversário quer que um áudio sintético seja aceito como legítimo. Ele controla a amostra enviada, pode usar um gerador de voz que o detector não viu e pode editar o sinal (por exemplo, o silêncio), mas não conhece o detector nem tem acesso a ele (caixa-preta, sem consultas).

**Uso dual (Ameaças à validade):**
> Como o atalho de silêncio também indica como burlar detectores, relatamos o achado junto da recomendação de defesa (remover o silêncio antes da extração), sem publicar áudios modificados.

## H. Bandeiras vermelhas
☒ Quebra de anonimato (só na versão atual, que tem o nome da autora).
Explique: resolver gerando uma versão anônima para a revisão por pares e mantendo a versão identificada para o portfólio.

## I. Recomendação geral
☒ +1 Aceitação fraca (passa a +2 com as mudanças obrigatórias)

**Confiança geral:** ☒ 2 média (autoavaliação)

**Bom para premiação de melhor artigo curto?** ☒ Não

## J. Comentários confidenciais
> Autoavaliação: os números foram conferidos contra `resultados.json` do notebook da Aula 3.

## K. Declaração do revisor
☒ Usei IA generativa (Claude) para apoiar esta autoavaliação, revisada pela autora.
