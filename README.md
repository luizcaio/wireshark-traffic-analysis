# wireshark-traffic-analysis
Laboratório de análise de tráfego de rede e detecção de anomalias/varreduras com Wireshark/tcpdump.
# Wireshark Traffic Analysis

Laboratório prático de captura e análise de tráfego de rede com `tcpdump`, `tshark` e Wireshark, voltado para triagem de eventos e investigação inicial em ambientes SOC N1 / Júnior.

## Objetivo
- Capturar pacotes de rede em arquivos `.pcap` no laboratório Linux (`Ubuntu 26.04.1 LTS` em VirtualBox).
- Aplicar filtros de inspeção para identificar consultas DNS, requisições HTTP, pacotes `TCP SYN` e tráfego ICMP.
- Consolidar um guia rápido de filtros em [`filters.md`](filters.md).

## Como Reproduzir o Laboratório

```bash
mkdir -p ~/wireshark-traffic-analysis && cd ~/wireshark-traffic-analysis
sudo tcpdump -i any -w capture_lab.pcap -c 25 -Z vboxuser &
sleep 1
ping -c 3 8.8.8.8 >/dev/null || true
nslookup example.com >/dev/null 2>&1 || true
sleep 2
tshark -r capture_lab.pcap -Y "dns or icmp or tcp.flags.syn==1"
```

## Referência de Filtros
Veja a lista completa de expressões de filtro em [`filters.md`](filters.md).
