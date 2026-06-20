# Investigando uma possível degradação de DHCP em um FortiGate

## Introdução

Durante a rotina operacional em um ambiente corporativo, foi observado um comportamento curioso e recorrente: diariamente, por volta das **09:00 da manhã**, novos dispositivos deixavam de obter endereço IP via DHCP.

O padrão observado era sempre semelhante:

* Dispositivos que já possuíam endereço IP continuavam operando normalmente;
* Novos dispositivos recebiam endereço APIPA (`169.254.x.x`);
* O serviço retornava gradualmente ao normal após algum tempo.

A princípio, isso sugeria que o servidor DHCP não estava completamente indisponível, mas sim sofrendo algum tipo de degradação parcial.

A hipótese inicial levantada foi simples:

> O FortiGate pode estar executando alguma tarefa interna agendada que impacta temporariamente o serviço DHCP.

Para investigar essa possibilidade, montei um laboratório utilizando uma VM do FortiGate e tentei reproduzir o comportamento observado em produção.

---

# Parte 1 — Montando o laboratório

## O que é o FortiGate?

O FortiGate é um firewall de próxima geração (NGFW) desenvolvido pela Fortinet. Além das funções tradicionais de firewall, ele também pode fornecer diversos serviços de infraestrutura, incluindo:

* DHCP
* DNS
* VPN
* NAT
* Controle de acesso
* Inspeção de tráfego

Para este laboratório foi utilizada a imagem oficial do FortiGate para VMware.

**Link para download:** `https://support.fortinet.com/Download/VMImages.aspx`

Uma observação importante: configurar o FortiGate em ambiente virtual pode exigir alguma paciência. Durante meus testes encontrei alguns comportamentos inesperados, especialmente relacionados à configuração inicial do DHCP.

Minha recomendação é utilizar:

* 2 GB de RAM
* 1 vCPU
* Apenas 3 interfaces de rede habilitadas

Por padrão, a imagem possui diversas interfaces adicionais que não serão necessárias para este cenário.

---

## Topologia utilizada

A estrutura adotada foi:

* `port1` → WAN (recebendo IP via DHCP do NAT do VMware)
* `port2` → LAN interna
* Clientes Debian e Windows conectados à LAN

Após o primeiro login, o FortiGate solicita a alteração da senha padrão e realiza uma reinicialização.

Concluído esse processo, iniciamos a configuração das interfaces.

---

## Configurando a interface LAN

A interface LAN será responsável por atender os clientes internos e fornecer o serviço DHCP.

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

A partir deste momento o FortiGate já responde no endereço:

```text
192.168.10.1
```

---

## Configurando a interface WAN

A interface WAN será configurada para obter endereço IP automaticamente.

```bash
config system interface
edit port1
set mode dhcp
set allowaccess ping
set role wan
next
end
```

Podemos verificar as configurações através do comando:

```bash
get sys interface physical
```

Para validar a conectividade externa:

```bash
execute ping 1.1.1.1
```

---

## Configurando o servidor DHCP

Com as interfaces configuradas, podemos habilitar o servidor DHCP.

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

As configurações podem ser verificadas posteriormente através da interface gráfica ou via CLI.

---

## Um comportamento inesperado

Aqui surgiu o primeiro problema.

Mesmo após a configuração do DHCP, os clientes não recebiam endereço IP.

Inicialmente assumi que havia cometido algum erro de configuração, então configurei um endereço IP manual na mesma faixa de rede para acessar a interface web do equipamento.

Após diversas tentativas, optei por executar um reset de fábrica e repetir todo o processo.

Curiosamente, ao configurar o DHCP pela interface gráfica em vez da CLI, tudo passou a funcionar corretamente.

Os clientes Debian e Windows passaram a receber endereços IP normalmente.

Com o laboratório funcional, era hora de voltar ao problema original.

---

# Parte 2 — Entendendo o problema observado em produção

O comportamento observado em produção era bastante específico:

* Clientes antigos permaneciam conectados;
* Novos clientes não recebiam IP;
* O problema ocorria sempre no mesmo horário.

Isso me levou a suspeitar de algum evento interno do FortiGate, como:

* Tarefas agendadas;
* Processamento excessivo;
* Manutenção interna;
* Atualizações;
* Limpeza de tabelas.

Antes de tentar reproduzir a falha em laboratório, era necessário entender exatamente o que estava acontecendo na rede.

---

# Parte 3 — Análise do tráfego DHCP

Para a análise utilizei uma captura de pacotes aberta no Wireshark.

O protocolo DHCP segue a sequência conhecida como **DORA**:

1. Discover
2. Offer
3. Request
4. Acknowledge

Aplicando o filtro:

```text
bootp || dhcp
```

<img width="1256" height="574" alt="wireshark1" src="https://github.com/user-attachments/assets/9fd4898d-1544-4d7e-b08d-ccbff9f95c58" />



foi possível observar múltiplas mensagens DHCP Discover enviadas por clientes sem endereço IP configurado.

O comportamento esperado seria a resposta do servidor através de mensagens DHCP Offer.

Entretanto, essas respostas não apareciam.

Durante a captura foi identificado um detalhe importante.

Mesmo sem responder aos Discover, o FortiGate continuava enviando mensagens DHCP ACK para clientes já provisionados anteriormente.

Isso indicava que:

* O serviço DHCP continuava ativo;
* Clientes antigos conseguiam renovar seus leases;
* Apenas novas solicitações estavam sendo ignoradas.

Esse cenário caracteriza uma degradação parcial do serviço.

---

## Investigando ARP

A próxima etapa foi analisar os pacotes ARP.

Filtro utilizado:

```text
arp && (arp.src.proto_ipv4 == 10.23.0.222 || arp.dst.proto_ipv4 == 10.23.0.222)
```

<img width="1194" height="486" alt="wireshark2" src="https://github.com/user-attachments/assets/be514871-8863-4563-a257-38ade8e0f747" />


Foi possível observar o FortiGate realizando sondagens ARP para verificar a disponibilidade de endereços IP antes de entregá-los aos clientes.

Na maioria dos casos não havia qualquer resposta.

Isso indicava que os IPs consultados estavam livres.

Mesmo assim, nenhum DHCP Offer era enviado.

Com isso foi possível descartar duas hipóteses importantes:

* Esgotamento do pool DHCP;
* Conflitos de endereço IP.

A suspeita voltou a recair sobre algum comportamento interno do equipamento.

---

# Parte 4 — Tentando reproduzir a falha

O objetivo do experimento era responder à seguinte pergunta:

> Uma carga elevada no FortiGate é capaz de degradar o serviço DHCP?

Para isso reduzi a memória da VM para **1.3 GB**.

Valores inferiores tornavam o sistema instável.

O lease time do DHCP também foi reduzido para **300 segundos**.

---

## Primeira tentativa — Carga geral

No Debian:

```bash
ping -f 192.168.10.1
```

Em paralelo:

```bash
ab -n 20000 -c 500 http://192.168.10.1
```

> O Apache Benchmark gera milhares de requisições HTTP concorrentes, pressionando CPU e tabela de sessões.

No FortiGate:

```bash
diagnose debug enable
diagnose debug application ipsengine -1
```

Esse comando ativa debug no mecanismo de inspeção (IPS), gerando alto volume de logs e I/O.

### Resultado

O serviço DHCP continuou funcionando normalmente.

---

## Segunda tentativa — Ataque direto ao DHCP

No Windows:

```cmd
ping -t -l 65500 192.168.10.1
```

> ICMP Flood

No Debian:

```bash
while true; do dhclient -r; dhclient; done
```

> DHCP Storm

Executado simultaneamente em múltiplos terminais.

No FortiGate:

```bash
diagnose debug enable
diagnose debug application dhcps -1
```

### Resultado

* DHCP permaneceu funcional;
* Pequeno atraso em renovações de endereço;
* Nenhuma indisponibilidade observada.

---

# Conclusão

Mesmo sob condições artificiais de carga elevada, o serviço DHCP permaneceu estável.

Os testes realizados não conseguiram reproduzir o comportamento observado em produção.

Isso sugere que o problema não está relacionado apenas ao consumo de CPU, memória ou volume de requisições.

A falha provavelmente depende de condições mais específicas, possivelmente associadas a:

* Eventos agendados;
* Interações internas do sistema;
* Bugs de software;
* Cenários particulares do ambiente produtivo.

---

# Considerações finais

Nem todo problema de infraestrutura pode ser reproduzido em laboratório.

Neste caso, a impossibilidade de reproduzir a falha acabou se tornando um resultado tão importante quanto reproduzi-la.

Ao final da investigação foi possível descartar diversas hipóteses e reduzir significativamente o conjunto de possíveis causas.

---

## Próximos passos

Algumas linhas de investigação que permanecem em aberto:

* Verificação de tarefas agendadas no FortiGate;
* Atualizações automáticas de assinaturas;
* Processos internos executados em horários específicos;
* Consumo de recursos em ambiente produtivo durante a ocorrência;
* Possíveis bugs relacionados à versão do FortiOS utilizada.

A investigação continua.
