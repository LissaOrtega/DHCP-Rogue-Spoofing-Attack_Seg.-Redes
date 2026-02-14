# DHCP Rogue/Spoofing Attack Tool

## Descripción

Este es un script que puede ser utilizado como herramienta con fines educativos para realizar un ataque de DHCP Rogue/Spoofing en entornos de laboratorio, utilizando la herramienta Scapy para llevarlo a cabo.

## Objetivo del script

Implementar un servidor DHCP malicioso que suplante el servidor DHCP legítimo y así logre interceptar tráfico de la red. El script funciona de la siguiente manera:

1. Detecta DHCP Discovers y envía ofertas falsas.
2. Asigna gateway malicioso para MiTM.
3. Puede configurar DNS comprometido.

## Topología

![Topología de red](topology-diagram.png)

## Configuración dispositivos principales

| Dispositivo | Interfaz | IP | VLAN | Rol |
|------------|----------|-----|------|-----|
| Router (DHCP) | F0/0.20 | 20.24.11.129/26 | 20 | Servidor DHCP |
| Atacante (Kali) | Eth1 | 20.24.11.130/26 | 20 | DHCP Rogue |
| Víctima | Eth0 | 20.24.11.150/26 | 20 | DHCP Client |

### Configuración del Router

```cisco
hostname R1
!
int f0/0.10
encapsulation dot1q 10
ip address 20.24.11.65 255.255.255.192
ip helper-address 20.24.11.65
!
int f0/0.20
encapsulation dot1q 20
ip address 20.24.11.129 255.255.255.192
ip helper-address 20.24.11.129
!
int f0/0.99
encapsulation dot1q 99
ip address 20.24.11.1 255.255.255.192
!
int f0/0.88
encapsulation dot1q 88 native
!
ip dhcp excluded-address 20.24.11.65
ip dhcp excluded-address 20.24.11.127
ip dhcp pool VLAN10
network 20.24.11.64 255.255.255.192
default-router 20.24.11.65
dns-server 8.8.8.8
!
ip dhcp excluded-address 20.24.11.129
ip dhcp excluded-address 20.24.11.191
ip dhcp pool VLAN20
network 20.24.11.128 255.255.255.192
default-router 20.24.11.129
dns-server 8.8.8.8
```

### Configuración del Switch 1

```cisco
hostname SW1
!
vlan 99
name Administration
vlan 10
name Operations
vlan 20
name Users
vlan 999
name ParkingLot
vlan 88
name Native
!
int vlan 99
ip add 20.24.11.59 255.255.255.0
no shutdown
ip default-gateway 20.24.11.1
!
int e0/0
sw trunk encapsulation dot1q
sw mode trunk
sw trunk native vlan 88
no shutdown
!
int range e0/1-2
sw trunk encapsulation dot1q
sw mode trunk
sw trunk native vlan 88
no shutdown
```

### Configuración del Switch 2

```cisco
hostname SW2
!
vlan 99
name Administration
vlan 10
name Operations
vlan 20
name Users
vlan 999
name ParkingLot
vlan 88
name Native
!
int vlan 99
ip add 20.24.11.10 255.255.255.0
no shutdown
ip default-gateway 20.24.11.1
!
int range e0/1-2
sw trunk encapsulation dot1q
sw mode trunk
sw trunk native vlan 88
no shutdown
!
int e0/3
sw mode access
sw access vlan 20
no shutdown
exit
```

### Configuración del Switch 3

```cisco
hostname SW3
!
vlan 99
name Administration
vlan 10
name Operations
vlan 20
name Users
vlan 999
name ParkingLot
vlan 88
name Native
!
int vlan 99
ip add 20.24.11.20 255.255.255.0
no shutdown
ip default-gateway 20.24.11.1
!
int range e0/0-1
sw trunk encapsulation dot1q
sw mode trunk
sw trunk native vlan 88
no shutdown
!
int e0/2
sw mode access
sw access vlan 20
no shutdown
```

## Requisitos para utilizar la herramienta

### Software

- Python 3.8+
- Scapy 2.5.0+
- GNS3 2.2+
- VM Linux

### Instalación y uso de herramienta Scapy

```bash
# Instalar Scapy
sudo pip3 install scapy

# Verificar
python3 -c "from scapy.all import *"

# Identificar interfaz
ip a

# Ejecución básica
sudo python3 Scapy_dhcp_spoofing.py
```

### Personalización del script

```python
IFACE = "eth1" # Tu interfaz de red
SPOOFED_ROUTER = "20.24.11.130" # Gateway falso o IP del atacante (para MITM)
FAKE_IP_OFFER = "20.24.11.150" # IP para víctima
SERVER_IP = "20.24.11.130" # IP del atacante (servidor DHCP)
DNS_SERVER = "20.24.11.130" # DNS malicioso o IP del atacante
("subnet_mask", "255.255.255.192"), # /26
("lease_time", 3600), # 1hora
("renewal_time", 1800),
("rebinding_time", 3000),
```

### Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| IFACE | Interfaz de red |
| SPOOFED_ROUTER | Gateway falso (MITM) |
| FAKE_IP_OFFER | IP para víctima |
| SERVER_IP | IP del atacante |
| DNS_SERVER | DNS malicioso |

## Setup MiTM

Comandos para que la PC atacante se vuelva un router transparente que intercepta y reenvía tráfico (MiTM):

```bash
# Activar IP forwarding/configurar NAT:
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 20.24.11.128/26 -o eth1 -j MASQUERADE
sudo iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -j ACCEPT
```

## Resultados esperados

### Antes del Ataque

![Antes del ataque](before-attack.png)

Se muestra la IP legítima de la PC víctima, con el Gateway legítimo.

### Durante el Ataque

![Durante el ataque - Script](during-attack-script.png)

![Durante el ataque - Víctima](during-attack-victim.png)

Al renovar la IP de la víctima, ahora el atacante le asigna una IP falsa y como Gateway obtiene la IP de la máquina atacante.

![Ataque exitoso](attack-success.png)

Desde la máquina atacante, se observa que el ataque fue exitoso.

### Captura de Tráfico realizada

![Captura de tráfico](traffic-capture.png)

En otra terminal de la máquina atacante, al ejecutar el comando `sudo tcpdump -i eth1 host 20.24.11.150`, el atacante captura el tráfico que se genera cuando la víctima hace ping a 8.8.8.8, en este caso.

## Medidas de Mitigación

### 1. DHCP Snooping

Se utiliza para evitar que dispositivos maliciosos falsifiquen mensajes DHCP e interrumpan la conectividad de la red. Funciona al examinar los mensajes DHCP y solo permite aquellos mensajes que provienen de fuentes confiables. Ejemplo de aplicación:

```cisco
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 20
Switch(config)# interface Gi0/1
Switch(config-if)# ip dhcp snooping trust
Switch(config)# interface range Gi0/2 - 24
Switch(config-if-range)# ip dhcp snooping limit rate 5
```

### 2. Port Security

Limita el número de direcciones MAC permitidas por puerto del switch.

```cisco
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation shutdown
```

### 3. 802.1X (NAC)

Estándar IEEE para el Control de Acceso a la Red (NAC) basado en puertos, diseñado para autenticar dispositivos antes de permitirles el acceso a una red cableada o inalámbrica. Ejemplo de aplicación:

```cisco
Switch(config)# aaa new-model
Switch(config)# dot1x system-auth-control
Switch(config)# interface range FastEthernet0/1-24
Switch(config-if-range)# dot1x port-control auto
```

### 4. Segmentación con VLANs

Hace más difícil los ataques de DHCP Rogue/Spoofing.

## Disclaimer

**Uso exclusivo para:**

- Laboratorios GNS3/PNETLab
- Educación en ciberseguridad

**Responsabilidad:** El autor NO se responsabiliza por uso indebido.
