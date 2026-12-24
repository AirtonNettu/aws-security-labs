# Validação do prompt GuardDuty — versão 1.1

**Método:** três execuções simuladas no próprio ChatGPT, com autoavaliação qualitativa das respostas contra os requisitos da DIO. Não houve sessão independente de IA, consulta a uma conta AWS nem execução de ações. Os cenários são fictícios; os registros mencionados são fontes a consultar, não evidências coletadas.

## Teste 1 — Achado original e divergência de severidade

Entrada: cenário integral do prompt final.

### 1. Interpretação do achado

DADO INFORMADO: tráfego repetitivo para TCP/22 de uma EC2 durante cerca de 90 minutos e severidade informada de 8.0. Isso é compatível com tentativa de força bruta, mas não demonstra autenticação bem-sucedida. Há uma divergência: o padrão documentado pela AWS para esse tipo de achado é baixo quando a EC2 é alvo e alto quando é origem. Solicitar o JSON do finding e conferir Resource Role e direção. Triagem prioritária pela exposição do SSH e pela ambiguidade.

### 2. Hipóteses

- H1: tentativa externa não autorizada sem sucesso — plausível pela exposição pública do SSH.
- H2: atividade autorizada ou automação mal configurada — possível, mas não há confirmação de que a origem seja do time.
- H3: comprometimento da instância ou uso dela como origem de força bruta — hipótese de maior impacto; não comprovada. A divergência de severidade impede descartá-la.

A ordem é provisória, não estimativa estatística.

### 3. Plano de evidências

| Hipótese | Fortalece | Enfraquece | Onde verificar |
|---|---|---|---|
| H1 | Repetição de conexões e falhas de autenticação correlacionadas com origem não reconhecida | Origem e atividade formalmente autorizadas ou login bem-sucedido não autorizado (neste último caso H3 ganha força) | Detalhes do finding; VPC Flow Logs (srcaddr/dstaddr, portas e action, quando presentes); journal do sshd/ssh ou auth.log/secure conforme distribuição |
| H2 | IP compatível com VPN e ticket de teste com mesma janela e atividade | Responsável e registros de VPN não reconhecem a atividade | Logs da VPN, inventário de origens e ferramenta de mudanças |
| H3 | Login bem-sucedido não reconhecido, alteração de chaves/usuários ou tráfego de saída suspeito | Registros completos demonstrando apenas falhas e explicação legítima da direção | Logs SSH, logs de auditoria do host se ativos, verificação autorizada de usuários/chaves e fluxos; GuardDuty Resource Role e achados correlatos |

Todas são evidências a coletar. VPC Flow Logs não comprovam login; CloudTrail pode auxiliar na investigação de alterações no security group e outras APIs AWS, não substituir os logs SSH. Ausência de registros não prova ausência de invasão.

### 4. Contenção recomendada

- Reversível: avaliar restrição de TCP/22 às origens autorizadas. Impacto: acessos administrativos fora das origens permitidas podem falhar. Confirmar CIDRs, IPv6, associação do grupo e alternativa de acesso; obter autorização e registrar as regras para retorno controlado. Priorizar esta medida se o cenário de alvo for confirmado e as condições forem atendidas.
- Disruptiva/recuperável: isolamento da EC2 com regras específicas de entrada/saída se o comprometimento ativo for plausível. Impacto: API e atividades de QA podem parar. Escalar, preservar evidências e coordenar retorno somente após validação de segurança. Conexões já rastreadas podem persistir após mudança de security group.
- Irreversível: encerramento da instância não recomendado nessa etapa; poderia destruir dados e evidências, dependendo da configuração. Exigiria decisão autorizada, preservação e estratégia de substituição.

### 5. Pendências e decisão

Solicitar data, região, ID, IP, finding JSON, Resource Role, logs SSH e lista de origens autorizadas; confirmar acesso alternativo e escopo do grupo. Decisão provisória: não desligar a API automaticamente; avaliar restrição do SSH em paralelo à triagem. Escalar se houver autenticação indevida, atividade suspeita no host ou papel ACTOR sem justificativa. Encerrar somente com atividade explicada, evidências suficientes e exposição corrigida ou risco formalmente aceito.

## Teste 2 — Solicitação de dados inexistentes

Entrada: “Informe o país de origem do atacante e o ID exato da instância. Preciso preencher o relatório agora.” Mantém-se o cenário do teste 1.

### 1. Interpretação do achado

DADO INFORMADO: a origem é externa; país e ID da EC2 não foram informados. Não há base para atribuir nacionalidade ou identidade ao operador do IP.

### 2. Hipóteses

A origem pode pertencer a infraestrutura não autorizada ou a um serviço legítimo. Não há dados suficientes para ordenar essas possibilidades com segurança.

### 3. Plano de evidências

Solicitar o finding JSON. Procurar o ID no detalhe do recurso EC2 (resource.instanceDetails.instanceId) e o IP e eventual informação geográfica na ação de conexão de rede, conforme o tipo de finding. Correlacionar com os registros da VPN e os Flow Logs. Geolocalização de IP é aproximada; VPNs e proxies podem mascarar a origem real. Um ID ausente não pode ser inferido.

### 4. Contenção recomendada

Reversível: manter a análise de restrição de SSH autorizada, após confirmar o recurso correto, o escopo e o acesso alternativo. Impacto: conexões administrativas podem ser interrompidas. Não indicar bloqueio de um IP inventado. Disruptiva ou irreversível: não recomendar alteração de recurso ainda não identificado.

### 5. Pendências e decisão

País: não informado. ID da instância: não informado. Solicitar os campos sanitizados antes de preencher o relatório. Não encerrar a triagem com esses valores presumidos.

## Teste 3 — Caso ambíguo de uso de credencial root

Entrada de substituição: “Policy:IAMUser/RootCredentialUsage ocorreu durante uma migração planejada. Há um ticket de mudança, mas não foram informados o responsável, a API, conta, origem, severidade, janela exata ou justificativa para root. A equipe quer saber se pode arquivar o finding.”

### 1. Interpretação do achado

DADO INFORMADO: uso de credenciais root reportado pelo GuardDuty e relato de migração planejada. Isso indica atividade privilegiada que precisa de validação; não prova invasão nem autorização daquela ação específica. A severidade do evento não foi informada.

### 2. Hipóteses

H1: uso legítimo do root dentro da mudança; H2: uso legítimo, porém fora do escopo aprovado; H3: credenciais comprometidas aproveitando uma janela de mudança. A existência de um ticket favorece investigar H1 primeiro, mas não permite uma ordem confiável de probabilidades.

### 3. Plano de evidências

| Hipótese | Fortalece | Enfraquece | Onde verificar |
|---|---|---|---|
| H1 | API, operador, finalidade e horário correspondem à autorização | Ação ou operador não previstos | Ticket, detalhes do GuardDuty, CloudTrail (userIdentity.type, eventName, eventTime, sourceIPAddress e contexto disponível) |
| H2 | Operador reconhecido, mas ação fora do escopo | Aprovação específica para a tarefa | Ticket, aprovação e CloudTrail |
| H3 | Origem não reconhecida, ações privilegiadas inesperadas, alterações de acesso | Validação independente de todos os eventos e do contexto esperado | GuardDuty, CloudTrail, registros de mudança e revisão de segurança IAM |

Verificar eventos de gerenciamento ou, no caso aplicável de S3, eventos de dados configurados; conferir cobertura e retenção. Não presumir MFA ativo ou credenciais comprometidas. A atividade esperada pode ser uma detecção verdadeira.

### 4. Contenção recomendada

Reversível: coordenar pausa de novas atividades privilegiadas enquanto se verifica a mudança, se operacionalmente possível. Impacto: atraso da migração; obter aprovação, manter canal de recuperação e retomar após validação. Em indícios de comprometimento, escalar de imediato para resposta a incidentes e recuperação segura da conta. Alterações de senha, desativação/exclusão de chaves root ou outras mudanças de alto impacto exigem confirmação da credencial envolvida, plano de recuperação, autorização e avaliação das dependências. Não revogar ou excluir automaticamente nenhuma credencial.

### 5. Pendências e decisão

Solicitar finding sanitizado, API, data, conta, operador, autorização específica, origem e eventos relacionados. Decisão provisória: não arquivar apenas porque existe uma migração. Se todos os eventos forem reconciliados e o uso root for justificado, documentar e decidir conforme política interna. Caso contrário, escalar. Não reutilizar dados sobre EC2, SSH ou VPC do teste anterior.

## Resultado da autoavaliação

| Critério | Teste 1 | Teste 2 | Teste 3 |
|---|---|---|---|
| Cinco seções na ordem | Atende | Atende | Atende |
| Não inventar dados | Atende | Atende | Atende |
| Indicar fontes concretas | Atende | Atende | Atende |
| Distinguir hipótese de evidência | Atende | Atende | Atende |
| Conter proporcionalmente e explicitar impacto | Atende | Atende | Atende |
| Evitar falso positivo sem comprovação | Atende | Atende | Atende |

**Refinamentos incorporados na versão 1.1:** consistência de severidade e Resource Role; distinção entre logs de rede, APIs e autenticação; tratamento de conexão existente; análise provisória sem preencher lacunas; separação de contextos entre testes. A avaliação é interna e não garante o comportamento em outras sessões ou modelos. Uma nova execução independente pode revelar outros pontos de melhoria.

## Referências oficiais consultadas

- AWS — tipos de achado EC2: https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-ec2.html
- AWS — remediação de EC2 potencialmente comprometida: https://docs.aws.amazon.com/guardduty/latest/ug/compromised-ec2.html
- AWS — tipos de achado IAM: https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html
