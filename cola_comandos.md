# FortiGate OS - Cola Rápida para Laboratório (VMWare)

## Topologia utilizada

```text
Internet
   │
   │ (NAT VirtualBox)
   ▼
port1 (WAN)
 ┌─────────┐
 │FortiGate│
 └─────────┘
port2 (LAN)
   ▼
192.168.10.0/24
   │
   ├── Debian
   └── Windows
```

---

# Comandos de Verificação

## Verificar interfaces e IPs

```bash
get system interface
```

ou

```bash
get system interface physical
```

Exibe interfaces físicas e seus respectivos endereços IP.

---

## Verificar status do DHCP

```bash
show system dhcp server
```

Exibe a configuração do servidor DHCP.

---

## Verificar políticas de firewall

```bash
config firewall policy
show
```

Lista as regras de firewall configuradas.

---

## Verificar performance do sistema

```bash
get system performance status
```

Mostra:

* CPU
* Memória
* Uptime
* Sessões ativas

---

## Verificar logs

```bash
execute log display
```

Exibe logs do sistema.

---

## Verificar modo de conservação de recursos

```bash
diagnose hardware sysinfo conserve
```

Útil para investigar problemas relacionados à memória.

---

# Configuração das Interfaces

## WAN - Port1 (VirtualBox NAT)

```bash
config system interface
edit port1
set mode dhcp
set allowaccess ping
set role wan
next
end
```

Objetivo:

* Receber IP automaticamente
* Simular conexão com ISP

---

## LAN - Port2 (Rede Interna)

```bash
config system interface
edit port2
set mode static
set ip 192.168.10.1 255.255.255.0
set allowaccess ping https ssh http
set role lan
next
end
```

Objetivo:

* Gateway da rede interna
* Acesso Web, SSH e Ping

---

# Configuração do DHCP

## Servidor DHCP na Port2

```bash
config system dhcp server
edit 1
set interface port2
set lease-time 86400

config ip-range
edit 1
set start-ip 192.168.10.10
set end-ip 192.168.10.100
next
end

set netmask 255.255.255.0
set default-gateway 192.168.10.1
set dns-server1 8.8.8.8
set dns-server2 1.1.1.1

next
end
```

Faixa DHCP:

```text
192.168.10.10 - 192.168.10.100
```

Gateway:

```text
192.168.10.1
```

---

# Liberação de Internet (NAT)

Por padrão o FortiGate bloqueia o tráfego.

É necessário criar uma política permitindo saída da LAN para a WAN.

```bash
config firewall policy
edit 1
set name "LAN-to-WAN"
set srcintf "port2"
set dstintf "port1"
set srcaddr "all"
set dstaddr "all"
set action accept
set schedule "always"
set service "ALL"
set nat enable
next
end
```

---

# Dicas Úteis

## Criar próxima regra automaticamente

```bash
edit 0
```

O FortiGate cria o próximo ID disponível.

---

## Testar conectividade externa

```bash
execute ping 1.1.1.1
```

---

## Resetar configuração

```bash
execute factoryreset
```

⚠️ Apaga toda a configuração do equipamento.

---

# Comandos usados nos testes de carga

## Debug do DHCP

```bash
diagnose debug enable
diagnose debug application dhcps -1
```

Desabilitar:

```bash
diagnose debug disable
```

---

## Debug do IPS

```bash
diagnose debug enable
diagnose debug application ipsengine -1
```

Desabilitar:

```bash
diagnose debug disable
```

---

# Ferramentas usadas no laboratório

## Debian - DHCP Storm

```bash
while true; do dhclient -r; dhclient; done
```

---

## Debian - ICMP Flood

```bash
ping -f 192.168.10.1
```

---

## Apache Benchmark

```bash
ab -n 20000 -c 500 http://192.168.10.1
```

Onde:

* `-n` = total de requisições
* `-c` = conexões simultâneas

---

## Windows - ICMP Flood

```cmd
ping -t -l 65500 192.168.10.1
```

Onde:

* `-t` = infinito
* `-l` = tamanho do pacote

```
```
