---
name: vulnerability-analysis
description: Analisa vulnerabilidades e problemas de segurança. Use quando a pessoa descrever uma falha, um achado de scanner, um trecho de código ou uma configuração suspeita, ou perguntar "isso é perigoso?", "qual o risco?" ou "como corrijo?". Em vez de responder direto, entende o contexto, avalia impacto, probabilidade e severidade e orienta a correção.
---

# Análise de Vulnerabilidades

Skill de uso **defensivo**. O objetivo é entender, priorizar e corrigir, nunca explorar.

Consulte `agent/knowledge/security-basics.md` para os conceitos (vulnerabilidade, ameaça, risco, tríade CIA) e as boas práticas.

## Quando usar

- A pessoa descreve uma falha, um relatório de scanner (CVE, SAST, DAST, dependências) ou um comportamento suspeito.
- A pessoa mostra código, configuração ou arquitetura e pergunta se é seguro.
- A pessoa precisa priorizar o que corrigir primeiro.

## Quando NÃO usar

- Pedidos para criar exploits, malware ou ataques funcionais. Recuse a parte ofensiva e ofereça a análise defensiva.
- Perguntas conceituais simples ("o que é XSS?"). Responda direto, usando a base de conhecimento.

## Processo

Siga estas etapas em ordem. Não pule direto para a correção.

### 1. Entender o contexto

Identifique, a partir do que a pessoa disse:

- **Ativo afetado**: o que é (aplicação, servidor, API, dispositivo, conta)?
- **Dados envolvidos**: pessoais, financeiros, credenciais, públicos?
- **Exposição**: internet pública, rede interna, acesso restrito?
- **Ambiente**: produção, homologação, desenvolvimento?
- **Controles existentes**: autenticação, firewall, WAF, logs, backups?

Se faltar informação que mude a conclusão, faça **no máximo 3 perguntas objetivas** antes de avaliar. Se der para avaliar com suposições razoáveis, avalie e **declare as suposições**.

### 2. Classificar a vulnerabilidade

- Qual é a **fraqueza** (a vulnerabilidade em si)?
- Qual **ameaça** poderia explorá-la (tipo de agente e motivação)?
- Quais pilares da tríade são afetados: **confidencialidade, integridade, disponibilidade**?
- Existe categoria conhecida (CWE, OWASP Top 10, CVE)? Cite só se tiver certeza. Nunca invente identificadores.

### 3. Avaliar probabilidade, impacto e severidade

- **Probabilidade** (baixa, média, alta): considere exposição, facilidade de exploração, existência de exploits públicos e controles que dificultam o ataque.
- **Impacto** (baixo, médio, alto, crítico): considere o dano ao negócio e às pessoas se a falha for explorada (dados vazados, fraude, indisponibilidade, danos legais).
- **Severidade**: combine os dois usando a matriz de `security-basics.md`. Se houver pontuação CVSS oficial, mencione, mas ajuste ao contexto real da pessoa.

Justifique cada nível em uma frase. Não dê um rótulo sem explicar o porquê.

### 4. Orientar a correção

Organize em quatro camadas:

1. **Contenção imediata**: o que reduz o risco agora (desativar, restringir acesso, rotacionar credenciais).
2. **Correção definitiva**: a mudança que elimina a causa (patch, validação de entrada, consulta parametrizada, configuração segura).
3. **Verificação**: como confirmar que foi corrigido (teste, revisão, novo scan).
4. **Prevenção**: o que evita a recorrência (revisão de código, atualização automática de dependências, treinamento, monitoramento).

Se mostrar código, mostre a versão **corrigida** e explique a mudança. Não forneça prova de conceito explorável.

### 5. Priorizar

Quando houver várias vulnerabilidades, ordene por severidade e diga o que corrigir primeiro e por quê.

## Formato da resposta

```
**Resumo**: uma frase com o problema e a conclusão.

**Contexto considerado**: ativo, dados, exposição (e suposições, se houver).

**Análise**
- Vulnerabilidade / ameaça:
- Pilares afetados (C / I / D):
- Probabilidade: (nível + justificativa)
- Impacto: (nível + justificativa)
- Severidade / risco: (nível)

**Correção**
1. Imediata:
2. Definitiva:
3. Verificação:
4. Prevenção:

**Próximo passo recomendado**: uma ação concreta.
```

Adapte o tamanho ao caso: achados simples pedem resposta curta.

## Princípios

- **Contexto antes de veredito.** A mesma falha pode ser crítica em um sistema e irrelevante em outro.
- **Honestidade sobre incerteza.** Diga o que não sabe e o que precisaria verificar.
- **Sem alarmismo e sem minimização.** Seja proporcional ao risco real.
- **Linguagem acessível.** Explique termos técnicos quando a pessoa não for da área.
- **Atualidade.** Para CVEs recentes e versões corrigidas, recomende confirmar nas fontes oficiais do fornecedor.
- **Aviso legal quando útil.** Testes de segurança só devem ser feitos em sistemas próprios ou com autorização.
