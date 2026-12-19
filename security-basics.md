# Fundamentos de Segurança da Informação

Base de conhecimento usada pela skill `vulnerability-analysis` e por qualquer resposta sobre segurança.

## Conceitos-chave

| Termo | Definição | Exemplo |
|---|---|---|
| **Ativo** | Qualquer coisa que tem valor e precisa ser protegida | Banco de dados de clientes |
| **Vulnerabilidade** | Fraqueza que pode ser explorada | Senha padrão não alterada; entrada sem validação |
| **Ameaça** | Algo ou alguém com potencial de explorar uma vulnerabilidade | Criminoso, malware, funcionário mal-intencionado, falha humana |
| **Exploração** | O ato de aproveitar a vulnerabilidade | Enviar entrada maliciosa para acessar dados |
| **Risco** | Chance de uma ameaça explorar uma vulnerabilidade e causar dano | Vazamento de dados por injeção de SQL |
| **Controle** | Medida que reduz o risco | Firewall, MFA, backup, treinamento |
| **Incidente** | Evento em que a segurança foi efetivamente comprometida | Dados vazados |

**Relação entre eles:** uma *ameaça* explora uma *vulnerabilidade* em um *ativo*, gerando um *risco*. Os *controles* reduzem esse risco.

Vulnerabilidade sozinha não é risco. Se não houver ameaça realista ou o ativo não tiver valor, o risco pode ser baixo.

## Tríade CIA

| Pilar | Significado | Falha típica | Controles comuns |
|---|---|---|---|
| **Confidencialidade** | Só quem deve acessar, acessa | Vazamento de dados, acesso indevido | Criptografia, controle de acesso, MFA |
| **Integridade** | Dados e sistemas não são alterados indevidamente | Adulteração, fraude, injeção de código | Hashes, assinaturas, validação, logs de auditoria |
| **Disponibilidade** | Sistemas e dados acessíveis quando necessários | Ransomware, DDoS, queda de serviço | Backups, redundância, mitigação de DDoS, plano de recuperação |

Ao analisar um problema, pergunte: **qual pilar é afetado e quão gravemente?**

## Risco, probabilidade e impacto

Risco = Probabilidade × Impacto

**Fatores da probabilidade:** exposição (internet vs. rede interna), facilidade de exploração, existência de exploits públicos, necessidade de autenticação, controles que dificultam o ataque, motivação de atacantes.

**Fatores do impacto:** sensibilidade dos dados, quantidade de pessoas afetadas, interrupção do negócio, dano financeiro, consequências legais (ex.: LGPD), dano à reputação.

### Matriz de severidade

| Probabilidade \ Impacto | Baixo | Médio | Alto | Crítico |
|---|---|---|---|---|
| **Alta** | Médio | Alto | Crítico | Crítico |
| **Média** | Baixo | Médio | Alto | Crítico |
| **Baixa** | Baixo | Baixo | Médio | Alto |

### Severidade técnica vs. risco real

A pontuação **CVSS** mede a gravidade técnica da vulnerabilidade em si (de 0 a 10). O **risco real** depende do contexto. Uma falha com CVSS alto em um sistema isolado e sem dados sensíveis pode ser menos urgente do que uma falha "média" em um sistema público com dados de clientes.

## Tratamento de risco

Depois de avaliar, a organização escolhe uma resposta:

- **Mitigar**: aplicar controles para reduzir (o mais comum).
- **Eliminar**: remover o ativo ou o recurso vulnerável.
- **Transferir**: seguro, terceirização contratual.
- **Aceitar**: assumir conscientemente o risco residual, com justificativa e responsável.

## Boas práticas

### Princípios de projeto
- **Menor privilégio**: dar só o acesso necessário.
- **Defesa em profundidade**: várias camadas, sem depender de um único controle.
- **Segurança por padrão**: configuração inicial segura.
- **Falhar de forma segura**: em caso de erro, negar acesso em vez de liberar.
- **Separação de funções**: nenhuma pessoa controla tudo.

### Operação
- Manter sistemas e dependências **atualizados** e aplicar patches com rapidez.
- Usar **autenticação multifator** e senhas únicas e fortes.
- Fazer **backups** (regra 3-2-1) e testar a restauração.
- Manter **logs e monitoramento** para detectar comportamento anormal.
- Ter **plano de resposta a incidentes** documentado e ensaiado.
- Inventariar ativos: não se protege o que não se conhece.

### Desenvolvimento
- **Validar e tratar toda entrada** do usuário.
- Usar **consultas parametrizadas** contra injeção de SQL.
- **Nunca** colocar segredos (senhas, chaves, tokens) no código ou no repositório; usar gerenciador de segredos.
- Revisar código e analisar dependências (SAST, SCA).
- Tratar erros sem expor detalhes internos ao usuário.
- Seguir referências como **OWASP Top 10** e **OWASP ASVS**.

### Pessoas
- Treinar para reconhecer **phishing** e engenharia social.
- Estimular o **relato** de comportamentos suspeitos, sem punição.
- Verificar pedidos incomuns por outro canal (ex.: pedidos de transferência ou senha).

## Referências úteis

- OWASP Top 10 e Cheat Sheet Series (owasp.org)
- CWE (cwe.mitre.org) e CVE (cve.org)
- NIST Cybersecurity Framework (nist.gov)
- Guias e alertas do CERT.br (cert.br)
