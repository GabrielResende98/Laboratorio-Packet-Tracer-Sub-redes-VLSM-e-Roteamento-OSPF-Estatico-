# Laboratorio-Packet-Tracer-Sub-redes-VLSM-e-Roteamento-OSPF-Estatico-
Exercício prático sobre a utilização do roteamento estático e sub-redes para comunicação entre hosts em diferentes LANs dentro de uma WAN.

## 🎯 Objetivos do Laboratório
* Dimensionar sub-redes sob medida (`/29` e `/30`) para evitar o desperdício de endereços IP.
* Configurar endereçamento IPv4, máscaras de sub-rede e *Default Gateway* nos hosts e roteadores.
* Implementar rotas estáticas (`ip route`) para permitir o tráfego entre redes locais separadas.
* Validar a conectividade ponta a ponta através de pacotes **ICMP** (*ping*).

---

## 🗺️ Topologia da Rede

![Topologia da Rede](link-ou-nome-da-sua-imagem.png)

A infraestrutura está dividida em **3 domínios de broadcast**:
1. **WAN (Ponto a Ponto):** Interligação entre `Router3` e `Router0`.
2. **LAN Esquerda:** Rede local com 2 estações de trabalho (`PC2` e `PC3`) conectadas ao `Switch2`.
3. **LAN Direita:** Rede local com 3 estações de trabalho (`PC0`, `PC1` e `PC4`) conectadas ao `Switch0`.

---

## 📊 Plano de Endereçamento (VLSM)

| Segmento | Endereço de Rede | Máscara Decimal | Capacidade Útil | Dispositivo / Interface | Endereço IP | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN (P2P)** | `10.0.0.0/30` | `255.255.255.252` | 2 hosts | `Router3` (`Gig0/0/0`) | `10.0.0.1` | — |
| **WAN (P2P)** | `10.0.0.0/30` | `255.255.255.252` | 2 hosts | `Router0` (`Gig0/0/1`) | `10.0.0.2` | — |
| **LAN Direita** | `192.168.1.0/29` | `255.255.255.248` | 6 hosts | `Router0` (`Gig0/0/0`) | `192.168.1.1` | — |
| **LAN Direita** | `192.168.1.0/29` | `255.255.255.248` | 6 hosts | `PC1` / `PC4` / `PC0` | `.2` / `.3` / `.4` | `192.168.1.1` |
| **LAN Esquerda** | `192.168.2.0/29` | `255.255.255.248` | 6 hosts | `Router3` (`Gig0/0/1`) | `192.168.2.1` | — |
| **LAN Esquerda** | `192.168.2.0/29` | `255.255.255.248` | 6 hosts | `PC2` / `PC3` | `.2` / `.3` | `192.168.2.1` |

---

## ⚙️ Configurações Aplicadas (Cisco IOS)

### Roteamento Estático no `Router3`
```ios
Router3(config)# ip route 192.168.1.0 255.255.255.248 10.0.0.2
```

### Roteamento Estático no `Router0`
```ios
Router0(config)# ip route 192.168.2.0 255.255.255.248 10.0.0.1
```

---

## ✅ Validação e Testes
* **Tabela de Roteamento:** Verificada com `show ip route`, confirmando o aprendizado das redes remotas marcadas com `S` (*Static*).
* **Conectividade:** Testes de envio de pacotes **ICMP** realizados entre os hosts da LAN Esquerda (`192.168.2.0/29`) e LAN Direita (`192.168.1.0/29`) com status **Successful**.
