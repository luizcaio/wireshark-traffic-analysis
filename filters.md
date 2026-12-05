# Filtros de Triagem de Rede — Wireshark / Tshark

- **Tráfego DNS (consultas e respostas):** `dns`
- **Tráfego ICMP (ping / diagnóstico / sweeps):** `icmp`
- **Novas conexões TCP (handshake / port scan):** `tcp.flags.syn==1 and tcp.flags.ack==0`
- **Filtrar por IP específico (origem ou destino):** `ip.addr == 8.8.8.8`
- **Tráfego HTTP não criptografado:** `http`
