# 🔗 SUMARIZAÇÃO DE REDES - Router Fernanda

## **SUMARIZAÇÃO DE REDES IPv4**

### **Objetivo:** Agrupar as sub-redes 7 e 8 em uma única rota summarizada

---

### **Passo 1: Identificar as Sub-Redes**

| Sub-Rede | Endereço | Máscara | Último Octeto |
|----------|----------|---------|---------------|
| **7** | 200.201.46.192 | /27 | 192 |
| **8** | 200.201.46.224 | /27 | 224 |

---

### **Passo 2: Converter para Binário (Último Octeto)**

```
Sub-rede 7 → 192 → 11000000
Sub-rede 8 → 224 → 11100000
              ↑↑
         Bits iguais
```

**O que tem em comum:** Os **6 primeiros bits** são iguais (`110000xx`)

---

### **Passo 3: Calcular a Rota Summarizada**

**Resultado dos bits em comum:** `11000000` = **192** em decimal

**Nova máscara:** 
- Bits em comum: 6
- Máscara de rede: `/26` ou `255.255.255.192`

**Rota Summarizada:**
```
200.201.46.192/26 (255.255.255.192)
```

Isso engloba:
- Sub-rede 7: 200.201.46.192 - 200.201.46.223
- Sub-rede 8: 200.201.46.224 - 200.201.46.255

---

### **Passo 4: Configurar no Router Rafael**

```
$ ip route 200.201.46.192 255.255.255.192 200.201.46.129
```

Assim uma **única rota** representa ambas as sub-redes! ✅

---

## **SUMARIZAÇÃO DE REDES IPv6**

### **Objetivo:** Agrupar as sub-redes 7 e 8 em uma única rota summarizada

---

### **Passo 1: Identificar as Sub-Redes**

| Sub-Rede | Endereço | Máscara |
|----------|----------|---------|
| **7** | 2001:201:46:3000:: | /53 |
| **8** | 2001:201:46:3800:: | /53 |

---

### **Passo 2: Converter para Binário (Último Segmento Hexadecimal)**

```
Sub-rede 7 → 3000 → 0011 0000 0000 0000
Sub-rede 8 → 3800 → 0011 1000 0000 0000
              ↑↑↑↑↑
         Bits iguais (5 primeiros bits)
```

**O que tem em comum:** Os **5 primeiros bits** são iguais (`00110`)

---

### **Passo 3: Calcular a Rota Summarizada**

**Bits em comum:** 5 bits no segmento atual

**Nova máscara:** 
- Prefixo base: /48 (até 2001:201:46:)
- + Bits em comum: 5
- **Máscara total: /52** ✅

**Notação longa:** `ffff:ffff:ffff:f000::`

---

### **Passo 4: Rota Summarizada**

```
2001:201:46:3000::/52
```

Isso engloba:
- Sub-rede 7: 2001:201:46:3000:: - 2001:201:46:3fff::
- Sub-rede 8: 2001:201:46:3800:: - 2001:201:46:3fff::

---

### **Passo 5: Configurar no Router Rafael**

```
$ ipv6 route 2001:201:46:3000::/52 2001:201:46:2000::2
```

Assim uma **única rota IPv6** representa ambas as sub-redes! ✅

---

## 📝 **MÉTODO RÁPIDO - PRÁTICO**

**PASSO 1:** Pegue os dois endereços das sub-redes

**PASSO 2:** Converta o último número em binário

**PASSO 3:** Conte quantos bits **IGUAIS** começam da esquerda

**PASSO 4:** Subtraia do prefixo atual (ex: /53 - bits diferentes)

**PASSO 5:** Pronto! Essa é a nova máscara

---

**EXEMPLO RESOLVIDO:**
```
3000 → 0011 0000 0000 0000
3800 → 0011 1000 0000 0000
        ^^^^^ iguais (5 bits)

/53 → /52 (reduz um porque 5 bits do segmento ≈ /52 total)
```

**⚠️ DICA FINAL:** Use a calculadora [ipcalc.org](https://ipcalc.org/) para verificar o resultado! Basta colar o endereço. ✅
