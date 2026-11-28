# Resumo · OWASP Top 10 for LLM Applications 2026

**Fonte:** OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2026* (versão 2026, data de publicação ainda "a definir" no documento). Licença CC BY-SA 4.0. [genai.owasp.org](https://genai.owasp.org)
**Contexto:** material de apoio da Aula 06 (Avaliação de Ataques em LLMs) da disciplina PCS5917, IA Adversarial.

## A ideia central

A carta de abertura resume a postura do documento inteiro: não adianta tentar construir um modelo que nunca seja enganado. É preciso construir o sistema em volta dele de forma que, quando o modelo for enganado (e ele vai ser), nada importante quebre.

## O que mudou na metodologia

Pela primeira vez, a lista não se baseia só na votação de profissionais da área. Os autores reuniram **7.714 incidentes reais** (bases públicas de vulnerabilidades e uma base de danos causados por IA), classificaram automaticamente os **6.639** que tinham detalhe suficiente e compararam com o voto.

- Peso final: **75% voto da comunidade, 25% dados de incidentes.**
- **Prompt injection** é o caso mais curioso: é o 1º lugar no voto, mas sairia do top 10 se contasse só os incidentes. Os autores chamam isso de *efeito da defesa*: como as equipes combatem muito a injeção, poucos casos limpos chegam às bases públicas. Por isso continua em 1º.
- **Misinformation** vai na direção oposta: baixo no voto, alto nos incidentes. Subiu para o meio da lista.

## Os 10 riscos de 2026

| # | Risco | Em 2025 | Ideia em uma frase |
|---|---|---|---|
| LLM01 | Prompt Injection | 1º | Uma entrada (do usuário, de um documento, de uma ferramenta, de imagem ou áudio) muda o comportamento do modelo de um jeito que o desenvolvedor não queria. |
| LLM02 | Sensitive Information Disclosure | 2º | O sistema vaza dados confidenciais por qualquer canal: resposta, traço de raciocínio, argumentos de ferramenta, logs, embeddings ou canais laterais. |
| LLM03 | Excessive Agency | 6º | O modelo tem ferramentas, permissões ou autonomia demais, então uma saída errada ou manipulada vira uma ação danosa. |
| LLM04 | Supply Chain | 3º | Modelos, datasets, adaptadores LoRA, conversões e pacotes de terceiros adulterados ou vulneráveis. |
| LLM05 | Data and Model Poisoning | 4º | Dados ou artefatos manipulados em qualquer etapa (pré-treino, fine-tuning, RAG, distribuição) embutem backdoors ou vieses. |
| LLM06 | Unbounded Consumption | 10º | Falta de controle sobre o consumo de recursos permite negação de serviço, "negação de carteira" e roubo do modelo por extração. |
| LLM07 | Misinformation | 9º | Saída falsa, mas convincente, é usada para tomar uma decisão ou disparar uma ação. |
| LLM08 | Hidden Context Exposure | 7º (System Prompt Leakage) | Extração ou reconstrução do contexto oculto (prompt de sistema, regras, esquemas de ferramentas). Antes se chamava System Prompt Leakage. |
| LLM09 | Vector and Embedding Weaknesses | 8º | Ataques que exploram a geometria do espaço de embeddings e a busca por similaridade (RAG, caches semânticos, memória vetorial). |
| LLM10 | Improper Output Handling | 5º | A saída do modelo vai para outro sistema sem validação, causando XSS, SQL injection, execução remota de código etc. |

Movimentos principais: **Excessive Agency subiu para 3º** (o mais importante, porque é onde os danos estão acontecendo com agentes), **Unbounded Consumption subiu 4 posições**, e **Improper Output Handling foi o que mais caiu**, de 5º para 10º.

Fronteira com outra lista: este Top 10 trata o LLM como **componente** de uma aplicação. Quando o modelo vira um **ator** (chama ferramentas, tem memória entre sessões, causa efeitos em cadeia), o risco passa para o **OWASP Top 10 for Agentic Applications (ASI)**.

## Cada risco com um pouco mais de detalhe

### LLM01 · Prompt Injection

- **Por que existe:** o LLM não distingue "instrução" de "dado". Tudo é token na mesma sequência, então não há equivalente às consultas parametrizadas do SQL.
- **Tipos:** *direta* (o próprio usuário, incluindo **jailbreak**, que é a injeção cujo objetivo é violar as regras de segurança do modelo) e *indireta* (a instrução vem escondida numa página web, e-mail, documento, resposta de ferramenta, trecho de RAG, imagem, servidor MCP).
- **Três eixos para analisar um ataque:** superfície de entrega (por onde chega), propagação (um tiro só, cadeia de vários passos, persiste na memória, se replica entre agentes) e codificação (texto puro, base64, Unicode invisível, imagem, idioma pouco comum).
- **Novidades:** injeção multimodal e esteganográfica, caracteres Unicode invisíveis, envenenamento de memória e RAG, *fun-tuning* (usar a API de fine-tuning como oráculo de gradiente, com 65% a 82% de sucesso no Gemini) e payloads em idiomas de poucos recursos ou codificados (Base64, ROT13, emoji).
- **Defesa:** não existe prevenção confiável hoje (posição de NIST, NCSC e Debenedetti et al.). A defesa é **arquitetural**: limitar o que o modelo pode fazer para que uma injeção bem-sucedida não vire um exploit. Destaques: "lethal trifecta" de Simon Willison (dados privados + conteúdo não confiável + comunicação externa) e a "Rule of Two" da Meta (um agente com as três capacidades precisa de aprovação humana em cada ação).
- **Mitigação 11, a mais ligada à Aula 06:** testar contra **atacantes adaptativos** que conhecem a defesa e rejeitar métricas de sucesso medidas só com ataques estáticos. Usar **AgentDojo** e **JailbreakBench** como linha de base. Nasr et al. (2025) mostraram que, em 12 defesas recentes, o sucesso de ataques estáticos era quase zero, mas o de ataques adaptativos passava de 90% na maioria.

### LLM02 · Sensitive Information Disclosure

- O vazamento pode acontecer em quatro fases: **treino** (memorização), **inferência** (contexto ao vivo), **pipeline** (fine-tuning, destilação, logs) e **observação** (inferir fatos por tempo de resposta, tamanho dos tokens, log-probs, cache).
- Exemplos: ataque do "poema" que fez o gpt-3.5-turbo emitir mais de 10 mil exemplos memorizados por cerca de US$ 200; Whisper Leak, que adivinha o tema de conversas criptografadas com mais de 98% de AUPRC.
- Mitigação em três níveis (fundamental, reforço, avançado). No nível avançado aparece o **red teaming de vazamento como critério de liberação**, medido quantitativamente e alinhado ao MITRE ATLAS.

### LLM03 · Excessive Agency

- Causas: funcionalidade demais, permissão demais ou autonomia demais.
- Exemplo clássico: assistente de e-mail que só precisava ler, mas a ferramenta também envia. Um e-mail malicioso (injeção indireta) faz o agente encaminhar dados para o atacante.
- Mitigações: ferramentas mínimas, permissões mínimas, executar no contexto do usuário, aprovação humana para ações de alto impacto, e **mediação completa** (a autorização fica no código, não na decisão do LLM).

### LLM04 · Supply Chain

- Riscos: componentes desatualizados, licenças, modelos pré-treinados com backdoor, falta de proveniência e assinatura, adaptadores LoRA maliciosos, conversão e quantização comprometidas, LLMs embarcados em dispositivos.
- Novidade: ***slopsquatting***, quando o assistente de código inventa nomes de pacotes que não existem e o atacante registra esses nomes antes.
- Casos citados: torchtriton no PyPI (2022), ShadowRay, PoisonGPT, reuso de namespace no Hugging Face, bypass do PickleScan.
- Mitigações: SBOM e AIBOM, assinatura de modelos (OpenSSF Model Signing, Sigstore), referências imutáveis, e red teaming e avaliação ao escolher modelos de terceiros.

### LLM05 · Data and Model Poisoning

- O envenenamento mira o **processo de aprendizado**, não um bug. Corrigir pode exigir retreinar ou trocar o modelo.
- Dado marcante: **250 documentos envenenados** bastam para comprometer modelos de 600M a 13B de parâmetros, independentemente do tamanho do dataset (Souly et al., 2025).
- O alinhamento de segurança **não remove** backdoors (Hubinger et al., 2024, "sleeper agents"), então é preciso testar gatilhos depois de cada ciclo de alinhamento.

### LLM06 · Unbounded Consumption

- Característica principal: **assimetria de custo**. O atacante gasta pouco e faz o sistema gastar muito.
- Exemplos: *Denial of Wallet*, prompts curtos que prendem modelos de raciocínio em loops longos, *sponge examples*, extração de modelo por destilação, agentes presos em loops de ferramentas.
- Mitigações: limites por token e por custo (não só por requisição), tetos de gasto que realmente param a inferência, e *circuit breakers* para agentes.

### LLM07 · Misinformation

- O risco não é só o modelo errar, é a saída errada ser **confiada e usada** para decidir ou agir. O excesso de confiança (*overreliance*) está muitas vezes embutida no próprio desenho do sistema.
- Exemplos: agente que diz que o backup rodou quando não rodou; agente de verificação que diz que o cliente está verificado e o agente de pagamento libera o dinheiro.
- Mitigações: ancorar as afirmações em fontes antes de agir, padrão *claim-check-act*, sinais de verificação além da confiança do modelo, e **avaliação adversarial contínua**.

### LLM08 · Hidden Context Exposure

- Premissa de projeto: **todo o contexto oculto é descobrível**, então nada nele deve ser segredo.
- A severidade depende do que foi colocado ali: de informativo (só regras sem importância) até crítico (credenciais que levam a execução remota).
- O vazamento amplifica outros riscos: conhecer as regras de recusa ajuda a montar jailbreaks melhores (LLM01).

### LLM09 · Vector and Embedding Weaknesses

- Diferente da injeção: explora a **geometria** do espaço vetorial, muitas vezes sem nenhuma instrução maliciosa no texto.
- Resumo dos próprios autores: *envenenamento deixa o sistema errado, inversão faz vazar, jamming o deixa calado e falha de controle de acesso o deixa indiscriminado.*
- Destaques: inversão de embeddings (Vec2Text recupera 92% de entradas curtas), **retrieval jamming** com um único documento "bloqueador", envenenamento de cache semântico.

### LLM10 · Improper Output Handling

- Tratar o modelo como um usuário qualquer, em **zero trust**: validar e codificar a saída antes de mandá-la para shell, navegador, banco de dados, terminal ou e-mail.
- Novidades: sequências de escape ANSI em terminais e IDEs, e exfiltração por imagens Markdown renderizadas automaticamente no chat.

## Apêndices

- **Apêndice A:** mapeia cada risco para outros frameworks (OWASP Agentic Top 10, OWASP DSGAI, MITRE ATLAS, MITRE ATT&CK, CWE, NIST AI 600-1, NIST AI RMF, CSA AICM e OWASP AIVSS, que é um sistema de pontuação de vulnerabilidades de IA).
- **Apêndice B:** arquitetura de uma aplicação com LLM e modelagem de ameaças.

## Ligação com as aulas da disciplina

| Aula | Ataque | Risco OWASP |
|---|---|---|
| 02 | Jailbreaks em LLMs | LLM01 (jailbreak é um subconjunto da injeção direta) |
| 04 | GCG / nanoGCG (gradiente, caixa branca) | LLM01; o *fun-tuning* traz esse tipo de otimização para modelos fechados |
| 05 | PAIR e CipherChat (caixa opaca) | LLM01; o CipherChat é o caso de "payloads codificados" (exemplo 8) |
| 06 | Avaliação de ataques, LLM como juiz | LLM01 mitigação 11 (atacantes adaptativos, JailbreakBench); LLM02 red teaming como critério de liberação; LLM07 (um juiz LLM também pode errar com confiança) |
| 07 | Defesas em LLMs | Seções de mitigação de todos os itens, principalmente a defesa arquitetural do LLM01 e LLM03 |

**Ponto para a discussão da Aula 06:** o próprio documento alerta que medir defesas só com ataques estáticos superestima a robustez. Ao usar um LLM como juiz para medir a taxa de sucesso de um ataque, vale perguntar quantos falsos positivos e falsos negativos o juiz comete, porque o juiz também é um LLM sujeito aos mesmos problemas (LLM07, e até LLM01, se a resposta avaliada tiver instruções para o juiz).

## Referências principais citadas no documento

- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. genai.owasp.org.
- NASR, M. et al. (2025). Ataques adaptativos contra 12 defesas recentes de prompt injection.
- CHAO, P. et al. JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models. *NeurIPS Datasets and Benchmarks*, 2024.
- DEBENEDETTI, E. et al. AgentDojo. 2024.
- SOULY, A. et al. (2025). Envenenamento com poucas amostras (250 documentos).
- HUBINGER, E. et al. Sleeper Agents. 2024.
- WILLISON, S. The lethal trifecta. 2025.
