# 🚀 Initial Access Lab

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em%20Desenvolvimento-orange?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-TA0001-red?style=for-the-badge" alt="MITRE ATT&CK">
  <img src="https://img.shields.io/badge/Security-Red%20Team-blue?style=for-the-badge" alt="Red Team">
  <img src="https://img.shields.io/badge/Ambiente-Laborat%C3%B3rio%20Pr%C3%B3prio-green?style=for-the-badge" alt="Laboratório próprio">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20Cloud-informational?style=for-the-badge" alt="Plataformas">
</p>

# 🎯 Initial Access Lab

Um laboratório completo e controlado para estudar, documentar e simular técnicas de **Acesso Inicial (Initial Access)** em ambientes de **Bug Bounty**, **Pentest** e **Red Team**.

Todas as atividades são executadas exclusivamente em **infraestrutura própria, isolada e autorizada**, com objetivo educacional, defensivo e de desenvolvimento profissional.

**Tática MITRE ATT&CK:** [TA0001 — Initial Access](https://attack.mitre.org/tactics/TA0001/)

**Projeto:** [Self-Hacking & Red Team Lab](https://github.com/edenzafire/Red_Team_Repo/tree/main)

---

## 📖 Visão Geral

Este repositório documenta um laboratório prático para validação de vetores de entrada em ambientes corporativos e pessoais simulados.

O foco é entender como atacantes obtêm o primeiro acesso a um ambiente, quais controles podem falhar e como essas falhas podem ser detectadas, prevenidas e mitigadas.

As simulações seguem referências como:

- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [PTES — Penetration Testing Execution Standard](http://www.pentest-standard.org/)

**Objetivo:** validar vetores de entrada em ambientes controlados, testando técnicas como exploração de vulnerabilidades conhecidas, serviços expostos, ataques web, phishing, engenharia social, APIs, containers, IoT e cenários avançados de Red Team.

---

## ⚠️ Uso Ético e Legal

Este projeto é destinado exclusivamente a:

- Estudos de segurança ofensiva e defensiva
- Laboratórios próprios e isolados
- Simulações autorizadas
- Pesquisa, aprendizado e desenvolvimento de habilidades
- Construção de portfólio profissional

**Não utilize qualquer técnica, payload, script ou procedimento deste repositório contra sistemas, redes, aplicações ou dispositivos de terceiros sem autorização explícita e documentada.**

No Brasil, atividades não autorizadas podem configurar crimes previstos na [Lei nº 12.737/2012 — Lei Carolina Dieckmann](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12737.htm).

---

## 🗂️ Estrutura do Repositório

```bash
initial-access-lab/
├── 01_Known_Vulnerability_Exploits/       # Exploração de CVEs conhecidos
├── 02_Exposed_Services/                   # RDP, SSH, FTP, SMB e outros serviços expostos
├── 03_Web_Application_Attacks/            # SQLi, XSS, SSRF, IDOR e falhas web
├── 04_Credential_Attacks/                 # Brute force, password spraying e credential stuffing
├── 05_IoT_Embedded_Systems/               # IoT, firmware, UART e dispositivos embarcados
├── 06_USB_Drop/                           # BadUSB, Rubber Ducky e cenários físicos controlados
├── 07_API_Attacks/                        # IDOR, JWT, GraphQL, BOLA e falhas de API
├── 08_Containers_Kubernetes/              # Docker, Kubernetes e misconfigurations
├── 09_Supply_Chain/                       # Dependências maliciosas e riscos de supply chain
├── 10_Vulnerability_Research/             # Fuzzing, análise e pesquisa de vulnerabilidades
├── 11_Phishing/                           # Phishing simulado e campanhas controladas
├── 12_Social_Engineering/                 # Pretexting, baiting e awareness
├── 13_Wireless_Attacks/                   # Wi-Fi, Bluetooth e redes sem fio
├── 14_Network_Attacks/                    # DNS, ARP, MITM e ataques de rede
├── 15_Red_Team_Specific/                  # Técnicas avançadas pós-exploração
│   ├── Defense_Evasion/
│   ├── Persistence/
│   ├── Lateral_Movement/
│   ├── Credential_Collection/
│   ├── Pivoting/
│   └── Data_Exfiltration/
├── custom-tooling/                        # Scripts, payloads e ferramentas próprias
├── infrastructure-as-code/                # Terraform, Ansible e provisionamento de labs
├── social-engineering/                    # Templates e materiais de conscientização
├── win10/                                 # Artefatos para Windows 10
├── win7/                                  # Artefatos para Windows 7
└── README.md
```

> **Nota:** as pastas de *Red Team Specific* cobrem fases posteriores ao acesso inicial, como execução, persistência, movimento lateral, coleta de credenciais e exfiltração. Elas são mantidas aqui como parte do laboratório completo de Red Team.

---

## 🔥 Vetores de Acesso Inicial

| # | Técnica | Tática MITRE ATT&CK | Dificuldade | Contexto |
|---|---------|---------------------|-------------|----------|
| 01 | Known Vulnerability Exploits | TA0001 — Initial Access | ⭐⭐⭐⭐ | Exploração de CVEs conhecidos em serviços vulneráveis |
| 02 | Exposed Services | TA0001 — Initial Access | ⭐⭐ | RDP, SSH, FTP, SMB e serviços mal configurados |
| 03 | Web Application Attacks | TA0001 — Initial Access | ⭐⭐⭐ | SQLi, XSS, SSRF, IDOR e falhas de autenticação |
| 04 | Credential Attacks | TA0006 — Credential Access | ⭐⭐ | Brute force, password spraying e credential stuffing |
| 05 | IoT and Embedded Systems | TA0001 — Initial Access | ⭐⭐⭐⭐ | Câmeras, roteadores, firmware e dispositivos embarcados |
| 06 | USB Drop | TA0001 — Initial Access | ⭐⭐⭐ | BadUSB, Rubber Ducky e cenários físicos controlados |
| 07 | API Attacks | TA0001 — Initial Access | ⭐⭐⭐ | IDOR, BOLA, JWT, GraphQL e falhas de autorização |
| 08 | Containers and Kubernetes | TA0001 — Initial Access | ⭐⭐⭐⭐ | APIs expostas, RBAC, misconfigurations e escape |
| 09 | Supply Chain | TA0001 — Initial Access | ⭐⭐⭐⭐ | Dependências maliciosas, CI/CD e pacotes comprometidos |
| 10 | Vulnerability Research | TA0001 — Initial Access | ⭐⭐⭐⭐⭐ | Fuzzing, análise e desenvolvimento de exploits |
| 11 | Phishing | TA0001 — Initial Access | ⭐⭐ | Spear phishing, AiTM e campanhas simuladas |
| 12 | Social Engineering | TA0001 — Initial Access | ⭐⭐⭐ | Pretexting, baiting e conscientização |
| 13 | Wireless Attacks | TA0001 — Initial Access | ⭐⭐⭐ | Wi-Fi, Bluetooth e redes sem fio |
| 14 | DNS Spoofing / MITM | TA1557 — Adversary-in-the-Middle | ⭐⭐⭐⭐ | DNS, ARP, LLMNR e interceptação controlada |
| 15 | ARP Spoofing / MITM | TA1557 — Adversary-in-the-Middle | ⭐⭐⭐ | Interceptação e análise de tráfego em laboratório |
| 16 | DoS / Resource Exhaustion | TA0040 — Impact | ⭐ | Testes de disponibilidade em ambiente isolado |
| 17 | SNMP Enumeration | TA0007 — Discovery | ⭐⭐ | Enumeração de dispositivos e configurações SNMP |
| 18 | LDAP Enumeration | TA0007 — Discovery | ⭐⭐⭐ | Enumeração de diretórios e objetos no AD |
| 19 | NFS Misconfiguration | TA0001 — Initial Access | ⭐⭐⭐ | Compartilhamentos NFS mal configurados |
| 20 | RPC Enumeration | TA0007 — Discovery | ⭐⭐ | Enumeração de serviços e endpoints RPC |

---

## 🛠️ Ferramentas Utilizadas

| Categoria | Ferramentas |
|-----------|-------------|
| Reconhecimento | Nmap, Masscan, Amass, Sublist3r, theHarvester, Maltego |
| Phishing | GoPhish, Evilginx, Modlishka, King Phisher |
| Exploração | Metasploit, SQLMap, Burp Suite, custom exploits |
| C2 / Red Team | Sliver, Mythic, custom C2 |
| Brute Force | Hydra, Medusa, Patator, Burp Intruder |
| Wireless | Aircrack-ng, Wifite, Bettercap, Btlejack |
| DNS / MITM | DNSChef, Ettercap, Responder, Impacket |
| Containers | Trivy, Falco, kube-hunter, Docker Bench |
| Supply Chain | Dependency-Track, Snyk, OWASP Dependency-Check |
| Vulnerability Research | AFL++, Radamsa, WinAFL, custom fuzzers |

> **Nota:** ferramentas como Cobalt Strike são mencionadas apenas como referência de mercado. Para fins de estudo e portfólio, priorize alternativas open-source e laboratórios próprios.

---

## 🎯 Roadmap de Estudo

### 🔹 Fase 1 — Fundamentos

- Reconhecimento com Nmap, Amass e theHarvester
- Enumeração de serviços expostos
- Ataques básicos a aplicações web
- Brute force e password spraying controlados
- Phishing simulado com GoPhish
- Documentação de achados e mitigações

### 🔹 Fase 2 — Avançado

- IoT, firmware e dispositivos embarcados
- BadUSB e cenários físicos controlados
- Ataques a APIs e manipulação de tokens
- Containers, Docker e Kubernetes
- Supply chain e dependências maliciosas
- Fuzzing e pesquisa de vulnerabilidades
- Engenharia social e campanhas de awareness
- Ataques wireless e MITM em laboratório
- Técnicas avançadas de Red Team

### 🔹 Fase 3 — Simulação Completa

- Cenário corporativo fictício com múltiplas camadas de defesa
- Objetivo: acesso inicial → execução → persistência → movimento lateral → exfiltração
- Uso de C2 open-source e infraestrutura própria
- Documentação de indicadores de compromisso (IOCs)
- Propostas de detecção, resposta e mitigação

---

## 📌 Metodologia

✅ **Ambiente Controlado** — todas as simulações ocorrem em laboratório próprio e isolado.

✅ **MITRE ATT&CK Mapping** — cada técnica é mapeada para a matriz ATT&CK.

✅ **Dificuldade Progressiva** — CTF (fácil) → Bug Bounty (médio) → Red Team (avançado).

✅ **Documentação Completa** — cada pasta contém objetivos, ferramentas, comandos, evidências, mitigações e referências.

✅ **Foco em Defesa** — além da exploração, o projeto documenta controles preventivos, detecção e resposta.

---

## 📚 Referências

- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [MITRE ATT&CK — Initial Access (TA0001)](https://attack.mitre.org/tactics/TA0001/)
- [MITRE ATT&CK — Credential Access (TA0006)](https://attack.mitre.org/tactics/TA0006/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [HackTricks](https://book.hacktricks.xyz/)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [Red Team Ops — TCM Security](https://academy.tcm-sec.com/)
- [The Cyber Mentor — Practical Ethical Hacking](https://www.youtube.com/c/TheCyberMentor)

---

## 🤝 Contribuições

- **Issues:** relate bugs, sugestões ou melhorias
- **Pull Requests:** adicione novas técnicas, scripts ou documentação
- **Discussions:** compartilhe experiências, dúvidas e ideias

---

## 📜 Licença

Este projeto é distribuído sob a [MIT License](https://github.com/edenzafire/Red_Team_Repo/blob/main/LICENSE).

O uso é livre para fins educacionais, desde que respeitados os limites legais e éticos. **Não é permitido utilizar o conteúdo para atividades maliciosas, invasivas ou não autorizadas.**

---

## 🚀 Próximos Passos

```bash
git clone [https://github.com/edenzafire/Red_Team_Repo.git](https://github.com/edenzafire/Red_Team_Repo/tree/main/03-Initial-Access)
cd initial-access-lab
```

1. Escolha uma técnica dentro das pastas numeradas.
2. Leia o `README.md` correspondente.
3. Execute os procedimentos apenas em seu laboratório.
4. Documente os resultados em `lab-notes.md`.
5. Registre mitigações, detecções e lições aprendidas.

```bash
tree -L 2 -I '*.git|*.md'
```

---

## 📌 Mantido por

**Éden Zafire**  
🌐 Site: [A fazer]   
💼 LinkedIn: [ LinkedIn](https://linkedin.com/in/seu-usuario)

---

## 🎉 Agradecimentos

- Comunidade de cibersegurança por compartilhar conhecimento.
- Autores e mantenedores de ferramentas open-source.
- Você, por estudar e praticar de forma ética.


