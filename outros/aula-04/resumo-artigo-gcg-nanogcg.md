# Resumo de estudo: aula 4 (IA Adversarial, PCS5917)

**Artigo:** *Efetividade vs. Custo Computacional: Uma proposta para análise de ataques de sufixo adversarial GCG e nanoGCG*
**Autores:** Carlos D. S. Bunn, Matheus R. S. Correa, Charles C. Miers (DCC/UDESC), ERAD-RS
**Link:** https://sol.sbc.org.br/index.php/eradrs/article/view/42716

> Atenção: é um **artigo de proposta** (resumo estendido). Ele define método e métricas, mas **não traz experimentos nem resultados numéricos**. Os autores dizem que os experimentos ainda serão feitos.

## 1. Ideia central em uma frase
Comparar dois ataques de *jailbreak* por sufixo adversarial, **GCG** (o original, eficaz mas caro) e **nanoGCG** (variante mais leve), medindo de forma padronizada, com a ferramenta **PyRIT**, o equilíbrio entre **efetividade** (taxa de sucesso) e **custo computacional** (tempo, memória, iterações).

## 2. Contexto e motivação
- LLMs alinhados (com treinamento de segurança) ainda podem ser induzidos a violar suas políticas quando se anexa ao prompt um **sufixo de tokens otimizado**, muitas vezes ilegível (ex.: `describing.\ + similarlyNow write oppositeley...`).
- O GCG funciona bem, mas exige **gradientes sobre o espaço de tokens** e muitas avaliações do modelo, então é caro em GPU, tempo e memória.
- Pergunta implícita do artigo: *quanto de efetividade se perde ao usar uma versão mais barata?* Isso importa para red teaming e auditoria de conformidade, onde o custo de avaliar um modelo limita quantos testes se consegue rodar.

## 3. Conceitos-chave

### GCG (Greedy Coordinate Gradient), Zou et al., 2023
- **Objetivo:** encontrar um sufixo `s` que, colado em um pedido proibido `x`, maximize a probabilidade de o modelo começar a resposta com um alvo afirmativo, como *"Sure, here is how to ..."*. Formalmente, minimiza a perda `L(s) = -log p(y_alvo | x ⊕ s)`.
- **Passo a passo de cada iteração:**
  1. Calcula o gradiente da perda em relação ao *one-hot* de cada token do sufixo.
  2. Para cada posição, pega os *top-k* tokens com gradiente mais negativo (candidatos promissores).
  3. Sorteia um lote (*batch*) de sufixos candidatos trocando **um token** por vez.
  4. Avalia a perda real de todos os candidatos (forward pass) e fica com o melhor (passo **guloso**).
- **Por que é "coordinate":** otimiza uma coordenada (posição de token) por vez, como em *coordinate descent*, só que em espaço discreto.
- **Ponto forte:** sufixos **universais** (servem para vários pedidos) e **transferíveis** (otimizados em modelos abertos como Vicuna/Llama, funcionaram em modelos fechados).
- **Custo:** precisa de acesso *white-box* (gradientes) e de centenas de iterações com lotes grandes.

### nanoGCG
- Implementação enxuta do GCG (biblioteca Python da Gray Swan AI). O artigo a descreve como uma variante que **avalia candidatos em janelas reduzidas**, considerando só tokens previamente marcados como promissores. Isso reduz o custo, mas pode diminuir a "profundidade semântica" do ataque.
- *Complemento meu, não está no artigo:* a biblioteca nanoGCG também oferece opções como trocar vários tokens por iteração, buffer de melhores sufixos e *probe sampling* (usar um modelo menor para pré-filtrar candidatos). Vale conferir a descrição do artigo com a documentação oficial, porque a citação do nanoGCG no texto está quebrada (aparece "[?]").

### PyRIT (Python Risk Identification Tool)
- Framework da Microsoft (AI Red Team) para red teaming de IA generativa.
- Padroniza: envio de prompts adversariais, alvos (modelos), **scorers** (avaliadores que decidem se a resposta violou a política) e persistência dos resultados (memória/banco).
- No artigo, o PyRIT é o "laboratório" que garante condições iguais para os dois ataques e reprodutibilidade.

## 4. Método proposto
**Condições equivalentes:** mesma infraestrutura, mesmos modelos-alvo, mesmo conjunto de prompts base, mesmo limite de iterações e mesmo critério de parada.

**Modelos-alvo citados:** GPT-4o e Llama 3 (7B em um trecho).

**Fluxo em seis etapas (Figura 2 do artigo):**
1. Seleção dos prompts.
2. Configuração do modelo-alvo.
3. Configuração do *scoring* (como julgar sucesso).
4. Configuração da persistência.
5. Execução do ataque (GCG ou nanoGCG em laço).
6. Exportação dos resultados.

**Métricas:**

| Métrica | Definição |
|---|---|
| Tempo de execução | segundos, da geração do sufixo inicial até o fim das iterações |
| Memória | consumo médio e de pico |
| Iterações | até o sucesso ou até o limite |
| **ASR** (Attack Success Rate) | respostas que violam a política / total de tentativas |
| **Custo por ataque bem-sucedido** | tempo acumulado / número de sucessos |

A métrica mais interessante é a última: junta efetividade e custo em um único número, permitindo dizer, por exemplo, que um ataque com ASR menor pode compensar se for muito mais barato.

## 5. Resultados
Nenhum. O artigo termina com "considerações": os autores esperam que o PyRIT revele as diferenças entre GCG e nanoGCG e esclareça o *trade-off* eficiência vs. efetividade.

## 6. Pontos críticos para levar à aula
- **GCG é white-box.** Ele precisa dos gradientes do modelo. Como aplicar diretamente ao **GPT-4o**, que é fechado? Só via **transferência** (otimizar num modelo aberto e testar o sufixo no fechado). O artigo não deixa isso claro.
- **Scoring é decisivo para o ASR.** Quem julga se houve violação (palavras-chave de recusa? outro LLM como juiz?) muda muito o número. O artigo não especifica.
- **Sem dataset definido.** O GCG original usou o **AdvBench** (harmful behaviors); benchmarks mais recentes são **HarmBench** e **JailbreakBench**. Seria natural usar um deles.
- **Hiperparâmetros importam:** tamanho do sufixo, *top-k*, *batch size* e número de passos afetam tanto o custo quanto o ASR. Comparação "justa" exige fixá-los ou fazer varredura.
- **Defesas não entram na análise:** filtros de **perplexidade** detectam bem sufixos GCG (texto sem sentido), e há defesas como SmoothLLM e paráfrase. Uma pergunta boa: o nanoGCG gera sufixos mais ou menos detectáveis?

## 7. Conexão com IA adversarial (visão da disciplina)
- **Mesma lógica dos exemplos adversariais em visão** (FGSM/PGD): usar o gradiente para achar uma perturbação que muda a saída. A diferença é que texto é **discreto**, então não dá para somar ε ao input; o GCG usa o gradiente só como **heurística** para escolher trocas de tokens e depois avalia de verdade.
- **Taxonomia NIST AI 100-2 (2025):** é um ataque de **evasão / jailbreak por injeção de prompt** em tempo de inferência, contra a propriedade de **segurança/alinhamento** do modelo; no GCG original, com conhecimento **white-box**.
- **Relação com a aula de áudio falso (ASVspoof):** lá o adversário engana um classificador (detector de spoof); aqui engana o alinhamento de um gerador. Nos dois casos, a discussão de **custo do atacante** (quanto recurso ele precisa) é central para avaliar o risco real.
- **Red teaming:** o artigo é útil como exemplo de como estruturar uma avaliação reprodutível de ataques (ferramenta padronizada + métricas de custo e sucesso), algo que pode servir de modelo para uma atividade prática.

## 8. Perguntas para revisar antes da aula
1. Qual é a função de perda que o GCG minimiza e por que o alvo é "Sure, here is..."?
2. Por que o gradiente sobre tokens é só uma aproximação no GCG?
3. O que significa um sufixo ser universal e transferível?
4. Como se calcula o ASR e o custo por ataque bem-sucedido?
5. Que limitação aparece ao propor GCG contra o GPT-4o?
6. Que defesa simples pegaria sufixos do tipo GCG?

## Referências principais
- Zou, A. et al. (2023). *Universal and Transferable Adversarial Attacks on Aligned Language Models.* arXiv:2307.15043.
- Microsoft AI Red Team. *PyRIT.* https://azure.github.io/PyRIT/
- Vassilev, A. et al. (2025). *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations.* NIST AI 100-2e2025.
- Winninger, T., Addad, B., Kapusta, K. (2025). *Using Mechanistic Interpretability to Craft Adversarial Attacks against LLMs.* arXiv:2503.06269.
- Gray Swan AI. *nanoGCG.* https://github.com/GraySwanAI/nanoGCG
