# Skill: vulnerability-analysis

Skill que transforma o agente em um **analista de vulnerabilidades defensivo**. Em vez de responder direto ("isso é perigoso" ou "faça X"), o agente primeiro entende o contexto, avalia o risco e só então orienta a correção.

## O que ela faz

Dado um problema de segurança (relatório de scanner, trecho de código, configuração, comportamento suspeito), o agente:

1. **Entende o contexto**: o que está afetado, quais dados, quão exposto, em que ambiente.
2. **Classifica**: qual é a vulnerabilidade, qual ameaça a explora e quais pilares da tríade (confidencialidade, integridade, disponibilidade) são atingidos.
3. **Avalia**: probabilidade, impacto e severidade, cada um com justificativa.
4. **Orienta a correção**: contenção imediata, correção definitiva, verificação e prevenção.
5. **Prioriza**: quando há vários achados, diz o que resolver primeiro.

## Quando o agente usa esta skill

- Você descreve uma falha ou cola um relatório de scanner.
- Você mostra código ou configuração e pergunta se é seguro.
- Você pergunta "qual o risco disso?" ou "o que eu corrijo primeiro?".

Perguntas conceituais simples ("o que é XSS?") são respondidas direto, sem o processo completo.

## O que ela não faz

- Não cria exploits, malware nem provas de conceito de ataque.
- Não substitui um teste de invasão profissional nem uma auditoria formal.
- Não inventa CVEs. Para vulnerabilidades recentes, confirme nas fontes oficiais.

## Exemplo de uso

**Você:** "Meu site tem um formulário de login que monta a consulta SQL concatenando o texto digitado. É problema?"

**O agente (resumo do que faz):** pergunta se o site é público e quais dados ficam no banco, identifica injeção de SQL, classifica como alta probabilidade e impacto crítico (afeta confidencialidade e integridade), e orienta: restringir o acesso agora, trocar para consultas parametrizadas, testar a correção e adotar revisão de código e privilégios mínimos no banco.

## Estrutura de arquivos

```
skills/vulnerability-analysis/
├── SKILL.md     # instruções que o agente segue
└── README.md    # esta explicação, para pessoas

agent/knowledge/security-basics.md   # conceitos e boas práticas usados pela skill
```

## Como evoluir

- Adicione exemplos reais (anonimizados) de análises bem feitas ao `SKILL.md`.
- Amplie `security-basics.md` com referências do seu domínio (LGPD, normas internas, stack usada).
- Ajuste a matriz de severidade se sua organização usar critérios próprios.
