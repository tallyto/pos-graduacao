# 🔧 GUIA COMPLETO - Configuração de Roteadores

**Fast Internet - Cisco Packet Tracer**

---

## 📑 **SUMÁRIO**

1. [Introdução](#introdução)
2. [Topologia da Rede](#topologia-da-rede)
3. [Router Fernanda](#router-fernanda)
4. [Router Rafael](#router-rafael)
5. [Router Leonardo](#router-leonardo)
6. [Sumarização de Redes](#sumarização-de-redes)
7. [Verificação](#verificação)

---

## 📌 **Introdução**

Este guia fornece as instruções passo a passo para configurar os roteadores da topologia **Fast Internet** no Cisco Packet Tracer. A rede integra três roteadores interconectados via interfaces seriais com encapsulamento PPP e Frame Relay, além de interfaces FastEthernet conectadas aos computadores finais.

---

## 📊 **Topologia da Rede**

A topologia consiste em:
- **Router Fernanda**: Ponto de acesso com 2 interfaces FastEthernet (PC1, PC2) + 1 interface Serial (para Rafael)
- **Router Rafael**: Interface Serial (para Fernanda) + Interface Serial (para Leonardo via Frame Relay)
- **Router Leonardo**: Interface FastEthernet (PC3) + Interfaces Frame Relay (para Rafael e Andressa)

Subredes utilizadas:
- Sub-rede 1 (IPv4: 0 | IPv6: 0800): Leonardo
- Sub-rede 3 (IPv4: 64 | IPv6: 1000): Frame Relay Rafael ↔ Leonardo
- Sub-rede 5 (IPv4: 128 | IPv6: 2000): PPP Fernanda ↔ Rafael
- Sub-rede 7 (IPv4: 192 | IPv6: 3000): PC1 (Fernanda)
- Sub-rede 8 (IPv4: 224 | IPv6: 3800): PC2 (Fernanda)

---

## 🖧 **ROUTER FERNANDA**

### ⚙️ **Configurações Iniciais**

Ativar modo enable e entrar em modo de configuração:

```
enable
conf term
hostname fernanda
no logging console
```

---

### 🌐 **Interface FastEthernet 0/0 (Conectada ao PC1)**

Configurar a interface para a sub-rede 7:

```
interface FastEthernet 0/0
ip address 200.201.46.192 255.255.255.224
ipv6 address 2001:201:46:3000::1/53
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Interface** | FastEthernet 0/0 |
| **IPv4** | 200.201.46.192/27 |
| **IPv6** | 2001:201:46:3000::1/53 |
| **Função** | Conexão com PC1 |

---

### 🌐 **Interface FastEthernet 0/1 (Conectada ao PC2)**

Configurar a interface para a sub-rede 8:

```
interface FastEthernet 0/1
ip address 200.201.46.224 255.255.255.224
ipv6 address 2001:201:46:3800::1/53
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Interface** | FastEthernet 0/1 |
| **IPv4** | 200.201.46.224/27 |
| **IPv6** | 2001:201:46:3800::1/53 |
| **Função** | Conexão com PC2 |

---

### 📡 **Interface Serial 0/1/0 (Conexão com Router Rafael)**

Configurar a interface serial com encapsulamento PPP para a sub-rede 5:

```
interface Serial 0/1/0
ip address 200.201.46.129 255.255.255.224
ipv6 address 2001:201:46:2000::1/53
encapsulation ppp
clock rate 64000
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Interface** | Serial 0/1/0 |
| **IPv4** | 200.201.46.129/27 |
| **IPv6** | 2001:201:46:2000::1/53 |
| **Encapsulamento** | PPP |
| **Clock Rate** | 64000 bps |
| **Função** | Conexão com Rafael |

---

### 🛣️ **Rotas Estáticas**

Configurar rota padrão e rota para redes sumarizadas:

```
ip route 0.0.0.0 0.0.0.0 200.201.46.130
ipv6 unicast-routing
ipv6 route ::/0 2001:201:46:2000::2
```

Explicação:
- **IPv4**: Rota padrão para todos os pacotes desconhecidos via Rafael (200.201.46.130)
- **IPv6**: Habilitar roteamento unicast IPv6 e definir rota padrão

---

## � **Configuração do Router Rafael**

### **Interface Serial do Router Rafael** (Sub-rede 5 - IPv4: 128 | IPv6: 2000)

```
$ int se 0/1/1
$ ip add 200.201.46.130 255.255.255.224
$ ipv6 add 2001:201:46:2000::2/53
$ encap ppp
$ no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Interface** | Serial 0/1/1 |
| **IPv4** | 200.201.46.130/27 |
| **IPv6** | 2001:201:46:2000::2/53 |
| **Encapsulamento** | PPP |

---

### 📡 **Interface Serial 0/1/1 (Frame Relay com Leonardo)**

Configurar a interface para a sub-rede 3:

```
interface Serial 0/1/1
ip address 200.201.46.66 255.255.255.224
ipv6 address 2001:201:46:1000::2/53
encapsulation frame-relay
clock rate 64000
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Interface** | Serial 0/1/1 |
| **IPv4** | 200.201.46.66/27 |
| **IPv6** | 2001:201:46:1000::2/53 |
| **Encapsulamento** | Frame Relay |

---

### 🛣️ **Rotas Estáticas do Rafael**

Configurar rotas para acessar redes sumarizadas e rota padrão:

```
ip route 200.201.46.192 255.255.255.192 200.201.46.129
ip route 0.0.0.0 0.0.0.0 200.201.46.65
ipv6 unicast-routing
ipv6 route 2001:201:46:3000::/52 2001:201:46:2000::1
ipv6 route ::/0 2001:201:46:1000::1
```

| Descrição | Destino | Gateway |
|-----------|---------|---------|
| Redes sumarizadas de Fernanda (IPv4) | 200.201.46.192/26 | 200.201.46.129 |
| Rota padrão (IPv4) | 0.0.0.0/0 | 200.201.46.65 |
| Redes sumarizadas de Fernanda (IPv6) | 2001:201:46:3000::/52 | 2001:201:46:2000::1 |
| Rota padrão (IPv6) | ::/0 | 2001:201:46:1000::1 |

---

## 🖧 **ROUTER LEONARDO**

### ⚙️ **Configurações Iniciais**

```
enable
conf term
hostname leonardo
no logging console
```

---

### 🌐 **Interface FastEthernet 0/0**

Conectada ao PC3, sub-rede 1:

```
interface FastEthernet 0/0
ip address 200.201.46.33 255.255.255.224
ipv6 address 2001:201:46:0800::1/53
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Interface** | FastEthernet 0/0 |
| **IPv4** | 200.201.46.33/27 |
| **IPv6** | 2001:201:46:0800::1/53 |

---

### 📡 **Interface Serial 0/1/0 (Frame Relay - Mestre)**

Configurar interface mestre em modo Frame Relay:

```
interface Serial 0/1/0
no ip address
encapsulation frame-relay
no shutdown
```

---

### 📡 **Sub-interface Serial 0/1/0.1 (Conexão com Rafael)**

Sub-rede 3, DLCI 100:

```
interface Serial 0/1/0.1 point-to-point
ip address 200.201.46.65 255.255.255.224
ipv6 address 2001:201:46:1000::1/53
frame-relay interface-dlci 100
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Sub-interface** | Serial 0/1/0.1 |
| **IPv4** | 200.201.46.65/27 |
| **IPv6** | 2001:201:46:1000::1/53 |
| **DLCI** | 100 |

---

### 📡 **Sub-interface Serial 0/1/0.2 (Conexão com Andressa)**

Sub-rede 4, DLCI 101:

```
interface Serial 0/1/0.2 point-to-point
ip address 200.201.46.97 255.255.255.224
ipv6 address 2001:201:46:1800::1/53
frame-relay interface-dlci 101
no shutdown
```

| Propriedade | Valor |
|------------|-------|
| **Sub-interface** | Serial 0/1/0.2 |
| **IPv4** | 200.201.46.97/27 |
| **IPv6** | 2001:201:46:1800::1/53 |
| **DLCI** | 101 |

---

### 🛣️ **Rotas Estáticas do Leonardo**

Configurar rotas para redes sumarizadas e rota padrão:

```
ip route 200.201.46.0 255.255.255.224 200.201.46.98
ip route 0.0.0.0 0.0.0.0 200.201.46.66
ipv6 unicast-routing
ipv6 route 2001:201:46:0000::/53 2001:201:46:1800::2
ipv6 route ::/0 2001:201:46:1000::2
```

| Descrição | Destino | Gateway |
|-----------|---------|---------|
| Sub-rede 1 de Andressa (IPv4) | 200.201.46.0/27 | 200.201.46.98 |
| Rota padrão (IPv4) | 0.0.0.0/0 | 200.201.46.66 |
| Sub-rede 1 de Andressa (IPv6) | 2001:201:46:0000::/53 | 2001:201:46:1800::2 |
| Rota padrão (IPv6) | ::/0 | 2001:201:46:1000::2 |

