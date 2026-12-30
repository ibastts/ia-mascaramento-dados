---
name: "ia-mascaramento-dados"
description: Padrão obrigatório de segurança e privacidade ao integrar APIs externas de Inteligência Artificial (especialmente provedores pouco conhecidos, gratuitos ou de terceiros como Groq, OpenRouter, DeepSeek, HuggingFace, etc.). Garante que nenhum dado real da empresa, valor financeiro, CNPJ/CPF, nome de filial, operação, fornecedor ou documento fiscal seja enviado em texto claro, usando pseudônimos e escalonamento matemático reversível localmente.
---

# Mascaramento e Pseudonimização para APIs Externas de IA

Use esta skill sempre que criar, editar ou revisar qualquer script ou automação que envie dados da empresa para uma API externa de IA, especialmente provedores gratuitos, pouco conhecidos ou sem contrato corporativo dedicado.

## Princípio Central

Modelos de IA precisam apenas da **estrutura**, **proporção** e **padrão estatístico** para auditar anomalias, classificar ou sugerir correções. Nunca precisam saber qual empresa é, quais são as filiais reais ou os valores exatos em reais.

---

## 1. O que NUNCA enviar em texto claro

- **Identidade da empresa:** remover nome da empresa de `system prompt`, `user prompt`, `User-Agent` e payloads.
- **Identificadores internos:** nomes reais de filiais (`FIL_01`, `FIL_03`, etc.), unidades (`UNIDADE_SP`, `UNIDADE_AM`), centros de custo e nomes específicos de operações.
- **Dados fiscais/cadastrais:** CNPJ, CPF, Razão Social, nomes de fornecedores/clientes, números de NF, chaves de acesso, caminhos completos de rede/SharePoint.
- **Valores financeiros reais:** saldos, provisões, faturamento ou impostos em `R$`.

---

## 2. Regras de Mascaramento Obrigatórias

1. **Pseudonimização aleatória por execução:**
   - Mapear filiais/unidades para `FILIAL_A`, `FILIAL_B`, `FILIAL_C`... (embaralhando a ordem a cada execução com `random.shuffle` para que `FILIAL_A` não aponte sempre para a mesma unidade).
   - Mapear operações/categorias para `OP_01`, `OP_02`, `OP_03`...
   - Guardar o dicionário reverso (`alias -> valor_real`) **somente na memória local**.

2. **Escalonamento proporcional de contagens:**
   - Multiplicar quantidades por um fator aleatório secreto por execução (ex.: `fator = random.uniform(1.41, 3.87)`).
   - Preservar `0` como `0` (essencial para detectar meses zerados ou falhas de leitura).
   - Recalcular totais somando os valores já escalados, evitando falsas divergências de arredondamento.

3. **Substituição de valores monetários:**
   - Não enviar montantes em `R$`. Enviar apenas **percentuais**, **índices** ou **razões** (ex.: `dif_negativa_pct` em vez de `valor_provisionado`).

4. **Avisar o modelo no prompt:**
   - Informar explicitamente no `system prompt` que os dados estão mascarados (aliases + fator constante, com zeros e proporções reais), evitando que a IA estranhe os rótulos genéricos.

5. **Desmascaramento local na resposta:**
   - Ao receber a resposta da API, aplicar substituição por word boundary (`\b`) do mapa reverso antes de exibir no terminal, salvar logs ou acionar rotinas automáticas (`--auto-fix`).

---

## 3. Padrão de Referência (Python)

```python
import random
import re

def mascarar_e_desmascarar(filiais_reais, contagens_por_filial):
    fator = round(random.uniform(1.41, 3.87), 4)
    scale = lambda v: None if v is None else (0 if v == 0 else max(1, round(v * fator)))

    aliases = [f'FILIAL_{chr(65 + i)}' for i in range(len(filiais_reais))]
    random.shuffle(aliases)
    fil_to_alias = dict(zip(filiais_reais, aliases))
    rev_map = {v: k for k, v in fil_to_alias.items()}

    matriz_mask = {
        fil_to_alias[f]: [scale(v) for v in vals]
        for f, vals in contagens_por_filial.items()
    }

    def desmascarar(texto: str) -> str:
        if not rev_map:
            return str(texto)
        padrao = r'\b(' + '|'.join(re.escape(k) for k in sorted(rev_map, key=len, reverse=True)) + r')\b'
        return re.sub(padrao, lambda m: rev_map[m.group(1)], str(texto))

    return matriz_mask, rev_map, desmascarar
```

---

## 4. Checklist Rápido antes de Subir Integração com IA

- [ ] Existe flag `--local-only` para rodar sem chamar nenhuma API externa?
- [ ] A chave de API está isolada no `.env` (nunca hardcoded nem sincronizada para SharePoint)?
- [ ] Nome da empresa, filiais, fornecedores, NFs e valores em `R$` foram removidos ou mascarados?
- [ ] Os logs/mensagens no terminal deixam explícito quando os dados estão sendo enviados mascarados?
