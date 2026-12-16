# Lab 03 — Investigação de Logs do Windows, Sysmon e Triagem de Incidente (SOC N1)

![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Nível](https://img.shields.io/badge/Foco-SOC%20Tier%201%20%7C%20Blue%20Team-blue)
![Framework](https://img.shields.io/badge/Referência-MITRE%20ATT%26CK-red)

## 📌 Objetivo do Projeto
Documentar a investigação prática de eventos de segurança do Windows (**Windows Security Logs**) e telemetria avançada (**Sysmon**), aplicando metodologia de triagem de alertas de **SOC N1**: análise de processo Pai/Filho, detecção de ofuscação em linha de comando, correlação de conexões de rede e elaboração de relatório formal de escalonamento (**Escalation Summary**) para o nível N2.

---

## 🛠️ Arquitetura de Monitoramento e Eventos Analisados

Durante a semana de estudos, foram mapeados os principais `Event IDs` utilizados na rotina diária de monitoramento de endpoints Windows:

| Fonte | Event ID | Descrição | O que o Analista SOC N1 procura |
| :--- | :---: | :--- | :--- |
| **Security** | `4624` | Logon bem-sucedido | Acessos em horários anômalos, tipo de logon inesperado (`Type 3` rede / `Type 10` RDP) |
| **Security** | `4625` | Falha de logon | Tentativas de força bruta (*Brute Force*) ou *Password Spraying* |
| **Security** | `4720` | Conta de usuário criada | Criação de contas não autorizadas para persistência |
| **Security** | `4732` | Membro adicionado a grupo local | Escalação de privilégio (ex.: usuário comum adicionado ao grupo `Administrators`) |
| **System** | `7045` | Novo serviço instalado | Persistência maliciosa via instalação de serviço em background |
| **Sysmon** | `1` | Process Creation | Relação Pai/Filho (`ParentImage` → `Image`) e anomalias na `CommandLine` |
| **Sysmon** | `3` | Network Connection | Conexões de saída (*outbound*) para IPs externos originadas por processos suspeitos |

---

## 🚨 Estudo de Caso Simulado: Phishing com PowerShell Ofuscado

### 1. Contexto do Alerta
* **Título do Alerta:** *Suspicious PowerShell Execution from Office Application*
* **Severidade Inicial:** Alta (*High*)
* **Host Afetado:** `NOTEBOOK-FIN-04` (Departamento Financeiro)
* **Usuário:** `maria.silva`
* **Data / Hora:** `14:22:05`

### 2. Evidências Coletadas (Logs Brutos)
```text
 Event ID 1 (Process Create)
ParentImage: C:\Program Files\Microsoft Office\root\Office16\WINWORD.EXE
Image:       C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
CommandLine: powershell.exe -w hidden -nop -enc JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0AA...

 Event ID 3 (Network Connection)
Image:           C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
DestinationIp:   185.220.101.45
DestinationPort: 443
Protocol:        tcp

 Event ID 1 (Process Create)
ParentImage: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Image:       C:\Users\maria.silva\AppData\Local\Temp\update_fatura.exe
CommandLine: C:\Users\maria.silva\AppData\Local\Temp\update_fatura.exe
