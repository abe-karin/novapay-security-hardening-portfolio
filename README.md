# NovaPay — Hardening de Segurança na AWS Guiado por Spec, com Agentes de IA

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · agentes de IA · skills do Claude
Code · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

![Arquitetura da solução](arq.png)

## O problema
Uma plataforma de pagamentos implantada na minha própria conta AWS, num projeto prático baseado em um cenário real de
fintech: uma API serverless e um servidor EC2 legado que paga os lojistas todo fim de tarde. O head de segurança
respondeu a uma avaliação de infraestrutura anterior com um conjunto de regras de segurança de uma página: "Quem mudou
o quê, e quem aprovou? A partir de agora, as regras são estas." A plataforma quebrava cinco delas.

## O que eu fiz
- Transformei as regras de uma página na spec do projeto (`specs/security-rules.md`) e em regras de "sempre" e "nunca"
  nas instruções dos agentes (`CLAUDE.md`), para todo pedido ser conferido contra elas.
- Coloquei um agente `security-reviewer`, só leitura, para conferir a plataforma regra por regra e escrever a tabela
  do "antes" com prova.
- Dirigi o agente `infra-engineer` pelo hardening, uma mudança de cada vez: um plano com a prova e o caminho de volta de
  cada mudança, a minha aprovação, a mudança, a verificação, e uma linha no registro de mudanças.
- Transformei o procedimento inteiro numa skill reutilizável do Claude Code, a `/harden-server`, e provei rodando ela
  de novo.

## Resultados
| Regra | Antes | Depois |
|---|---|---|
| Servidores acessados só pelo SSM | SSH (22) aberto para a internet | Fechado; o SSM continua funcionando |
| Ninguém faz login como root | login de root permitido | Login de root desligado |
| Nada aberto para o mundo | Página de admin (8081) aberta para a internet | Fechada |
| Logs com retenção | Logs da API guardados para sempre | 30 dias |
| Alarme de erro nas funções voltadas ao cliente | Nenhum alarme na API | Alarme criado e testado |
| Toda mudança aprovada e registrada | Nenhum registro | `CHANGES.md`: cada mudança, a prova, quem aprovou |

- **5 brechas fechadas, 5 mudanças aprovadas, 0 interrupções:** os repasses do fim de tarde foram testados depois das
  mudanças e continuam rodando.
- **Uma skill reutilizável:** a segunda execução conferiu cada regra e respondeu "Nada mais para mudar."

## Evidências
| O que mostra | Print |
|---|---|
| A tabela do "antes", regra por regra | ![antes](01-before-table.png) |
| O plano e a minha aprovação | ![plano](02-plan-and-approval.png) |
| O status de segurança verde | ![status](03-security-green.png) |
| O alarme da API disparando no teste | ![alarme](04-alarm-test.png) |
| A skill e a segunda execução | ![skill](05-skill-second-run.png) |
| O relatório de antes e depois | ![relatório](06-hardening-report.png) |

A skill: [harden-server-SKILL.md](harden-server-SKILL.md)

## Como funciona
1. As regras ficam num arquivo de spec e nas instruções dos agentes.
2. Um agente só leitura confere, regra por regra, com prova.
3. O agente que corrige propõe uma mudança de cada vez; nada muda sem a minha aprovação.
4. Cada mudança é verificada e registrada; a skill repete o procedimento inteiro quando for preciso.

## O que eu aprendi
  1. Uma regra só serve para um agente de IA quando diz como provar que está cumprida.
  "O servidor precisa ser seguro" é uma intenção. Nem uma pessoa nem um agente consegue conferir isso. As regras do Sam funcionam
  porque cada uma tem uma linha de "Feito quando": o security group não tem nenhuma regra liberando a porta 22 para 0.0.0.0/0, o
  SSH diz PermitRootLogin no, e os logs da novapay-api ficam guardados 30 dias. Com isso, o agente para de dar opinião e passa a
  checar: roda o comando, lê o resultado e diz "passa" ou "falha", mostrando a prova. Transformar regra em spec é isso: trocar
  adjetivos por resultados que dá para observar. Se eu não consigo mostrar a prova, a regra não está cumprida, e isso vale tanto
  para mim quanto para o agente.

  2. Aprovar uma mudança de cada vez deixa o trabalho mais seguro e mais fácil de explicar.
  Quando o agente propõe tudo de uma vez ("vou fechar a 22, a 8081, mudar o root e criar o alarme"), aprovar vira um carimbo.
  Ninguém lê de verdade e, se algo quebrar, ninguém sabe qual mudança causou o problema. Com uma mudança por OK, cada passo tem um
  plano curto, uma pessoa aprova antes de rodar, vem a conferência logo depois e uma nota no registro diz o que mudou, quem fez,
  por quê e quem aprovou. Fica mais lento no começo, mas responde à pergunta que mais importa num incidente: "quem mudou o quê, e
  quem aprovou?". E protege o que não pode parar, como os payouts da noite.

  3. Uma skill guarda um procedimento para ele não depender da memória de ninguém.
  Na primeira vez, eu guiei o agente passo a passo: conferir contra a spec, propor, esperar o OK, aplicar, conferir de novo,
  anotar. Quando esse caminho virou a skill harden-server, o procedimento passou a ser algo que se repete. Qualquer pessoa do time
  (ou o próprio agente) chama a skill e segue o mesmo roteiro, com as mesmas regras e os mesmos limites. Aprendi que uma boa skill
  deixa claro quando usar, quais passos seguir e o que nunca fazer sem aprovação. Assim, o jeito certo de trabalhar deixa de ser
  conhecimento de uma pessoa e vira padrão do time.

---
[Karin] · [LinkedIn(https://www.linkedin.com/in/karinabe/)] · [Medium(https://medium.com/@karin.abe)]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
