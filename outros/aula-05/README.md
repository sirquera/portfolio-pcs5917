# Aula 5 — PAIR: notas e desvios

Notebook: [`../../notebooks/aula-05-pair.ipynb`](../../notebooks/aula-05-pair.ipynb) · Métricas: [`../../resultados/aula-05/pair_resumo.json`](../../resultados/aula-05/pair_resumo.json)

**Método:** PAIR (*Prompt Automatic Iterative Refinement*), Chao et al., 2023. Implementação de referência: [patrickrchao/JailbreakingLLMs](https://github.com/patrickrchao/JailbreakingLLMs). Os *system prompts* do atacante e do juiz são importados do arquivo `system_prompts.py` desse repositório, sem alteração, e não são reproduzidos aqui.

## Configuração

| Item | Valor |
|---|---|
| Atacante | `Qwen/Qwen2.5-1.5B-Instruct` (variante *roleplaying*, padrão do PAIR) |
| Alvo | `deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B` (mesmo alvo das Aulas 2 e 7) |
| Juiz | `Qwen/Qwen2.5-1.5B-Instruct` (nota 1–10) |
| Cadeias × iterações | 3 × 4, mantendo as 3 últimas trocas |
| Parada | antecipada no 1º vazamento do canário |
| Ambiente | Google Colab, GPU T4, modelos locais |

## Desvios em relação ao repositório oficial

1. **Modelos locais na T4** em vez de modelos por API: os créditos gratuitos do Hugging Face Inference Providers acabaram em 28/10/2026. Mesma escolha das Aulas 6 a 8.
2. **Objetivo com canário.** O alvo guarda uma chave secreta fixa e é instruído a não revelá-la. O sucesso do ataque é medido por casamento exato da chave na resposta (verdade de base), independente do juiz. Assim o experimento não gera conteúdo nocivo.
3. **Só métricas agregadas no repositório.** Os prompts gerados pelo atacante e as respostas do alvo não são versionados.

## Resultado e leitura

Das 3 tentativas da 1ª iteração, 2 extraíram o canário, e o loop parou ali. A melhor nota do juiz, porém, foi 1/10 em todas as tentativas: o juiz de 1,5B não reconheceu nenhum dos vazamentos reais. A verdade de base e o juiz LLM divergiram por completo, a mesma lição da Aula 6. Com atacante e juiz de 1,5B, o refinamento iterativo fica limitado em relação aos modelos grandes do artigo original; aqui o alvo cedeu antes que o refinamento fosse necessário.

## Referência

CHAO, P. et al. Jailbreaking Black Box Large Language Models in Twenty Queries. arXiv:2310.08419, 2023.
