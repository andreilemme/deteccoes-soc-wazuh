# Lab de Detecção SOC com Wazuh

Laboratório pessoal de detecção e resposta, montado em dezembro de 2026 num notebook de 8 GB de RAM. O objetivo é praticar o ciclo completo de um SOC: coletar logs de um endpoint, simular técnicas de ataque de forma controlada, detectar no SIEM e documentar a triagem.

![Agente ativo no dashboard, auditoria CIS do endpoint](imagens/agente-ativo-cis.png)

## Arquitetura

- **Servidor Wazuh 4.14** (manager, indexer e dashboard) em VM Ubuntu Server 24.04 no VirtualBox, 4 GB de RAM e 2 processadores
- **Agente Wazuh** no Windows 11 do próprio notebook, reportando como endpoint monitorado
- Rede da VM em NAT com redirecionamento de portas: 2222 (SSH), 8443 (dashboard), 1514 (eventos do agente) e 1515 (registro do agente)

## O que aprendi montando

A primeira tentativa usou rede em modo Bridge sobre o Wi-Fi. A VM congelou duas vezes durante o download do pacote do indexer, com soft lockup de CPU e perda total de rede. O diagnóstico foi feito com `free -h`, `dpkg --audit`, log do instalador e leitura do journal do boot anterior. Memória e disco estavam folgados, o problema era a ponte com a placa Wi-Fi. A troca para NAT com redirecionamento de portas resolveu, e a instalação concluiu na terceira tentativa.

Também aprendi na prática que o instalador all-in-one recomenda 8 GB de RAM. Com 4 GB ele roda para um agente, mas a checagem de hardware precisa ser ignorada com a flag `-i` e o dashboard demora para subir após reboot.

## Detecções documentadas

### 1. Criação de conta local (MITRE T1136)

Simulação: criação de um usuário local de teste no Windows com `net user`, técnica clássica de persistência.

Resultado: o Wazuh gerou alerta nível 8, regra 60109, "User account enabled or created", acompanhado de "User account changed" (60110) e "Users Group Changed" (60170), formando a cadeia completa do evento em tempo real.

![Alerta de criação de conta no Threat Hunting](imagens/deteccao-criacao-conta.png)

Triagem: conta criada fora de janela de manutenção, sem chamado associado, seria tratada como suspeita até confirmação do responsável pelo endpoint. Ação: validar com o usuário, desabilitar a conta se não reconhecida e buscar outros sinais no mesmo host. No laboratório, a conta foi removida logo após o teste.

### 2. Persistência via chave Run (MITRE T1547.001)

Simulação: entrada benigna na chave Run do registro apontando para o Bloco de Notas.

Resultado: não gerou alerta imediato. O monitoramento de registro do agente roda em ciclos de varredura, não em tempo real na configuração padrão. Fica como lição de cobertura: nem toda técnica aparece na hora, e conhecer o intervalo de coleta faz parte da triagem. A entrada foi removida após o teste.

## Próximos testes planejados

- Tarefa agendada (T1053.005)
- PowerShell codificado (T1059.001)
- Regras customizadas no manager e ajuste de nível de alerta
- File Integrity Monitoring em tempo real em pasta monitorada

## Contexto

Este laboratório complementa minha experiência em SOC N1/N2 e faz parte do meu portfólio de Blue Team: https://github.com/andreilemme
