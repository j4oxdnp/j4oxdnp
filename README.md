<p align="center">
  <img src="assets/header.svg" alt="João Pedro Diniz, Infrastructure Specialist: AWS, FinOps, Observability, Security" width="100%">
</p>

<p align="center">
  <a href="https://j4oxdnp.github.io/portfolio/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-22d3ee?style=for-the-badge&logo=githubpages&logoColor=04121a" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/joao-biscassi"><img src="https://img.shields.io/badge/LinkedIn-3b82f6?style=for-the-badge" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Campinas%20%C2%B7%20SP-0f172a?style=for-the-badge" alt="Campinas, SP">
</p>

São mais de 12 anos em TI e infraestrutura. Hoje cuido de ambientes híbridos, lidero um time N3 e tenho foco na **AWS**: descobrir para onde o dinheiro vai, descrever o ambiente em código e deixar rotinas rodando sem alguém precisar apertar o botão.

```yaml
agora:
  foco:       [AWS, FinOps, Terraform, Observabilidade]
  resultado:  "-33% na fatura mensal da AWS, ago → nov/2026"
  estudando:  [AWS Solutions Architect Associate, CKA]
  evoluindo:  Cloud, com práticas de SRE e DevOps
```

## 💸 FinOps automatizado na AWS

Uma plataforma própria que pega a fatura bruta, descobre a qual sistema cada recurso pertence e entrega o que dá para cortar.

```mermaid
flowchart LR
    CUR[(Cost and Usage<br/>Report)] --> COL
    API[AWS APIs +<br/>Cost Optimization Hub] --> COL
    COL[Coleta<br/>ECS Fargate] --> BASE[Base de custos<br/>Python]
    BASE --> ATR{De quem é<br/>o recurso?}
    ATR -->|tag, nome, tipo, criador| REL[Painel web<br/>TVs do time<br/>Deck executivo]
    ATR -->|sem dono| FILA[Fila de<br/>identificação]
    FILA -.->|novas regras| BASE
    REL --> ACAO[Savings Plans<br/>gp3 e rightsizing<br/>Tags via Terraform]
```

- **Só mês fechado entra em comparação.** Mês em curso aparece como projeção.
- **Produção e homologação nunca se misturam**, cada conta tem a própria apuração.
- **Sem access keys nas máquinas**: a coleta usa roles do IAM e a infraestrutura é Terraform.

## 🧩 Plataformas que eu criei

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/atlas.png" alt="Painel inicial do Atlas com dados fictícios"><br>
<b>Atlas</b> · em produção<br>
Base de conhecimento auto-hospedada para TI. Cada página tem dono e prazo de revisão, e a obsoleta aponta para a substituta. Tem cofre cifrado, auditoria e backup com ensaio de restauração.<br><br>
<code>Next.js</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Docker</code> <code>Helm</code>
</td>
<td width="50%" valign="top">
<img src="assets/interviewlab.png" alt="Questão de cloud no InterviewLab com a resposta corrigida"><br>
<b>InterviewLab</b> · em produção<br>
Avaliação e capacitação técnica para TI. São 48 módulos, mais de 3.900 questões e simulações, simulados AWS e Azure e retorno didático a cada resposta.<br><br>
<code>Node.js</code> <code>Express</code> <code>PostgreSQL</code> <code>Docker</code>
</td>
</tr>
</table>

## 🚀 Outros projetos

| Projeto | O que faz | Stack |
|:--|:--|:--|
| **Disaster Recovery como código** | Recria um ambiente de ERP a partir das imagens diárias, pagando só quando aciona | `Terraform` `EC2` `AMI` |
| **Hardening web com WAF** | Regras próprias, bloqueio geográfico e rate limit, ajustados com tráfego real | `AWS WAF` `ALB` `Python` |
| **Alertas de ameaça multirregião** | Leva achados do GuardDuty ao time em formato legível | `EventBridge` `Lambda` `SNS` |
| **Segmentação multi-conta** 🚧 | Acesso por papéis entre produção, homologação e desenvolvimento | `IAM` `STS` `MFA` |
| **Dashboards de NOC como código** | Gera painéis Grafana em Python a partir da API do Zabbix | `Python` `Grafana` `Zabbix` |

🚧 em desenvolvimento

### Código aberto por aqui

- 🔐 [**guacamole-secure-access**](https://github.com/j4oxdnp/guacamole-secure-access): acesso remoto pelo navegador com HTTPS, LDAP e MFA, sem expor RDP/SSH
- 🌐 [**Network-Configuration-Backup**](https://github.com/j4oxdnp/Network-Configuration-Backup): LibreNMS + Oxidized para monitorar a rede e guardar a configuração dos switches
- 🛡️ [**vpn-proxy-wpad**](https://github.com/j4oxdnp/vpn-proxy-wpad): OpenVPN e proxy Squid com WPAD em Docker Compose

## 🧰 Stack

**Cloud & IaC**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Observabilidade**<br>
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![LibreNMS](https://img.shields.io/badge/LibreNMS-1f6feb?style=flat-square) ![Wazuh](https://img.shields.io/badge/Wazuh-3585F9?style=flat-square)

**Automação**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square)

**Plataformas**<br>
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?style=flat-square) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Active Directory](https://img.shields.io/badge/AD%20%2B%20Entra%20ID-0f6cbd?style=flat-square) ![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?style=flat-square) ![Hyper-V](https://img.shields.io/badge/Hyper--V-00188F?style=flat-square) ![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)

**Segurança**<br>
![EDR/XDR](https://img.shields.io/badge/EDR%20%2F%20XDR-0f172a?style=flat-square) ![WAF](https://img.shields.io/badge/WAF-0f172a?style=flat-square) ![SIEM](https://img.shields.io/badge/SIEM-0f172a?style=flat-square) ![Hardening](https://img.shields.io/badge/Hardening%20%2F%20CIS-0f172a?style=flat-square) ![RADIUS](https://img.shields.io/badge/RADIUS-0f172a?style=flat-square)

<p align="center">
  <img src="https://streak-stats.demolab.com?user=j4oxdnp&theme=tokyonight&hide_border=true&locale=pt_BR" alt="Sequência de contribuições no GitHub">
</p>

<p align="center">
  <a href="https://j4oxdnp.github.io/portfolio/"><b>Ver o portfólio completo →</b></a>
</p>
