# Projeto 02: Investigação de Brute Force SSH e Pos-Exploracao no Linux

## 1. Cenario e Objetivo
Triagem de alerta SOC N1 envolvendo multiplas falhas de login SSH no servidor srv-prod. O objetivo foi filtrar logs via CLI, identificar o IP atacante, separar falsos positivos de invasao real e escalonar para o SOC N2.

## 2. Comandos Utilizados
- grep "Failed password" auth_simulado.log | wc -l
- grep "Failed password" auth_simulado.log | awk '{print $11}' | sort | uniq -c | sort -nr
- grep "Accepted" auth_simulado.log
- grep "sudo:" auth_simulado.log

## 3. Achados da Investigacao
- Ruido bloqueado (185.220.101.4): 7 tentativas falhas sem sucesso.
- Falso Positivo (10.0.1.50): Acesso interno legitimo do usuario deploy via chave publica.
- Incidente Confirmado (45.33.32.156): Apos 6 falhas, invadiu a conta ubuntu as 02:10:14.
- Pos-exploracao: Criou conta backdoor svc_backup (02:11:02) e leu hashes de senha em /etc/shadow (02:11:45).

## 4. Recomendacao ao SOC N2
Bloquear IP 45.33.32.156 no firewall, isolar srv-prod, remover usuario svc_backup e rotacionar senhas.
