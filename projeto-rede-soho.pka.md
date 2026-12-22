# Projeto de Rede SOHO: Projeto, Configuração e Segurança no Cisco Packet Tracer

Projeto final guiado do curso **Protocolo e Configuração de Rede** (**IBM**): projetar, configurar, proteger e testar a rede de um pequeno escritório em ambiente simulado.

![Topologia final da rede](prints/00-topologia.png)

---

## 1. Resumo

Este projeto implementa a rede de um escritório com **12 funcionários**, preparada para **até 20 dispositivos**, com conexões cabeadas e sem fio, rede de visitantes separada, firewall ativo em todos os dispositivos e armazenamento em rede (NAS) com servidor web. Ao final, a rede foi validada com `ping`, `telnet` e acesso web à internet simulada.

**Ferramentas:** Cisco Packet Tracer, linha de comando (`ipconfig`, `ping`, `telnet`), firewall em dispositivos finais.

---

## 2. Cenário e requisitos

Uma pequena empresa em crescimento, que lida com informações sensíveis, está se mudando para um novo escritório.

| Requisito | Como foi atendido |
|---|---|
| Até 20 dispositivos | Rede `192.168.0.0/24` com endereçamento dinâmico (DHCP) para os clientes |
| Conexões cabeadas e sem fio | Hub com 3 dispositivos cabeados e Wi-Fi 2,4 GHz no roteador |
| Wi-Fi seguro (mínimo WPA2) | WPA2-PSK com criptografia AES |
| Rede de visitantes separada | SSID dedicado (`SOHO Guest 2.4G`) com senha própria |
| Firewall em todos os dispositivos | Ativado em Laptop 0, Laptop 1, Laptop 2, PC 1 e NAS |
| Portas 80 e 443 liberadas | Regras TCP nas portas 80 e 443 em cada firewall |
| `ping` entre dispositivos da LAN | Regra ICMP liberada nos firewalls |
| NAS com servidor web | Servidor com IP estático e HTTP/HTTPS habilitados |
| Escalabilidade | Componentes modulares e substituíveis (ver seção 9) |

---

## 3. Topologia

```
 Servidor Web ──── Cloud (ISP) ──coaxial── Cable Modem ──── Roteador Wireless ──── NAS
 (23.1.2.2)                                                    │      │
                                                               │      └─ Wi-Fi: Laptop 0
                                                              Hub
                                                     ┌─────────┼─────────┐
                                                  Laptop 1   Laptop 2    PC 1
```

A rede foi montada **de fora para dentro**: internet simulada, depois o dispositivo de borda (modem) e, por fim, a LAN. Assim, cada trecho pôde ser testado antes de avançar.

---

## 4. Dispositivos e endereçamento

| Dispositivo | Modelo | Função | Endereço IP |
|---|---|---|---|
| Web Server | Server-PT | Servidor web na internet simulada | `23.1.2.2` (estático) |
| Cloud0 | PT-Cloud | Simula o provedor (ISP) | n/a |
| Cable Modem | Cable-Modem-PT | Conexão com a internet | n/a |
| Wireless Router | HomeRouter-PT-AC | Roteamento, DHCP, Wi-Fi | WAN `23.1.2.1/24`, LAN `192.168.0.1` |
| Hub0 | Hub-PT | Concentra os dispositivos cabeados | n/a |
| NAS | Server-PT | Armazenamento e servidor web da rede | `192.168.0.3` (estático) |
| Laptop 1 e Laptop 2 | Laptop-PT | Estações cabeadas | DHCP |
| PC 1 | PC-PT | Desktop cabeado | DHCP |
| Laptop 0 | Laptop-PT (placa wireless) | Estação sem fio | DHCP |

**Decisão de projeto:** o NAS usa IP **estático**, fora da faixa de endereços distribuídos pelo DHCP, para ser sempre encontrado no mesmo endereço e evitar conflitos.

**Parâmetros da interface Internet do roteador:** máscara `255.255.255.0`, gateway `23.1.2.2` e DNS `23.1.2.2`.

---

## 5. Rede sem fio

| Rede | SSID | Autenticação | Criptografia | Finalidade |
|---|---|---|---|---|
| Principal | `SOHO 2.4G` | WPA2-PSK | AES | Funcionários e dispositivos móveis |
| Visitantes | `SOHO Guest 2.4G` | WPA2-PSK | AES | Acesso à internet sem acesso à rede interna |

As senhas foram definidas conforme o roteiro do curso e **não são publicadas** neste repositório.

---

## 6. Segurança: regras de firewall

O firewall foi ativado em **todos** os dispositivos finais, com regras de permissão explícitas.

**Laptop 0, Laptop 1, Laptop 2 e PC 1**

| Ação | Protocolo | Porta remota | Porta local | Objetivo |
|---|---|---|---|---|
| Allow | TCP | 80 | 80 | Tráfego HTTP |
| Allow | TCP | 443 | 443 | Tráfego HTTPS |
| Allow | UDP | 67 | 68 | Obter IP via DHCP |
| Allow | ICMP | n/a | n/a | Permitir `ping` na LAN |
| Allow | IP | n/a | n/a | Tráfego de internet |

**NAS**

| Ação | Protocolo | Porta remota | Porta local | Objetivo |
|---|---|---|---|---|
| Allow | TCP | 80 | 80 | Interface web |
| Allow | TCP | 443 | 443 | Interface web segura |
| Allow | IP | n/a | n/a | Tráfego IP |

---

## 7. Testes e resultados

| # | Teste | Comando / ação | Resultado esperado | Resultado obtido |
|---|---|---|---|---|
| 1 | Conectividade cabeado → sem fio | `ping` do Laptop 1 para o IP do Laptop 0 | Resposta (`Reply from ...`) | Aprovado |
| 2 | Porta aberta no NAS | `telnet 192.168.0.3 80` | `Open` | Aprovado |
| 3 | Porta não liberada no NAS | `telnet 192.168.0.3 3390` | `Connection refused` | Aprovado |
| 4 | Acesso à internet simulada | Navegador do Laptop 0 em `https://23.1.2.2` | Página do servidor web | Aprovado |

**Evidências**

![Ping](prints/01-ping.png)
![Telnet porta 80](prints/02-telnet-80.png)
![Telnet porta 3390](prints/03-telnet-3390.png)
![Página web](prints/04-web.png)

O teste 4 confirma toda a cadeia: Wi-Fi, roteador, modem, nuvem e servidor web, além do funcionamento da porta 443.

---

## 8. Análise crítica: limitações e riscos

Esta seção registra o que eu faria diferente em um ambiente real.

- **Hub:** retransmite todo o tráfego para todas as portas, o que facilita a captura de pacotes por um dispositivo malicioso e gera colisões. O enunciado exigia o hub, mas em produção o correto é um **switch gerenciável**, com VLANs e controle de portas.
- **Regra `Allow IP` nos firewalls:** libera praticamente todo o tráfego IP e reduz o efeito das regras específicas. Em produção, eu manteria apenas o necessário (negar por padrão) e criaria regras separadas por serviço.
- **Teste da porta 3390:** no simulador, a recusa também ocorre por não haver serviço escutando. Em um ambiente real, o firewall precisa bloquear a porta mesmo que exista um serviço ativo.
- **Isolamento da rede de visitantes:** a rede foi configurada com SSID e senha próprios, mas o isolamento em relação à rede interna **não foi testado** neste projeto. Em um ambiente real, eu validaria com um dispositivo conectado como visitante e verificaria se ele alcança `192.168.0.3`.
- **Acesso remoto ao NAS:** expor a porta 80 à internet é arriscado, pois o tráfego não é criptografado. A recomendação é usar **VPN** ou, no mínimo, HTTPS com autenticação forte.
- **Wi-Fi com senha compartilhada (PSK):** em empresas, o ideal é **WPA2/WPA3-Enterprise** (802.1X), com credenciais individuais.

---

## 9. Escalabilidade e melhorias futuras

1. Trocar o hub por um **switch gerenciável** e segmentar a rede em **VLANs** (funcionários, visitantes, servidores).
2. Adotar um **firewall dedicado** com política de negar por padrão e registro de eventos.
3. Acesso remoto via **VPN** e autenticação multifator.
4. **Monitoramento e logs** centralizados, com revisão periódica e firmware atualizado.
5. Adicionar **pontos de acesso** conforme o crescimento, sem alterar o restante da estrutura.
6. **Backup** do NAS seguindo a regra 3-2-1.

---

## 10. Competências demonstradas

- Princípios de design de redes (levantamento de requisitos, endereçamento, escalabilidade)
- Configuração de roteamento, DHCP, IP estático e Wi-Fi seguro (WPA2/AES)
- Hardening básico e regras de firewall em dispositivos finais
- Validação com `ping`, `telnet` e navegador
- Análise crítica de riscos e documentação técnica

---

## 11. Como abrir o projeto

1. Instale o **Cisco Packet Tracer** (gratuito pela Cisco Networking Academy).
2. Baixe o arquivo `.pka` deste repositório.
3. Abra-o no Packet Tracer e explore os dispositivos nas abas *Config* e *Desktop*.

---

## 12. Estrutura do repositório

```
├── README.md
├── projeto-rede-soho.pka
└── prints/
    ├── 00-topologia.png
    ├── 01-ping.png
    ├── 02-telnet-80.png
    ├── 03-telnet-3390.png
    └── 04-web.png
```

---

## Autora

**Rafaella Damas Cordeiro**: Psicóloga em transição para Cibersegurança Defensiva (Blue Team / SecOps).
LinkedIn: [rafaella-damas](https://www.linkedin.com/in/rafaella-damas-a29774220)
