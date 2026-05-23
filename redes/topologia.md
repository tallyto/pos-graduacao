# 🌐 Diagrama da Topologia - Fast Internet

## Diagrama Mermaid

```mermaid
graph TB
    PC1["🖥️ PC1"]
    PC2["🖥️ PC2"]
    PC3["🖥️ PC3"]
    Andressa["🖥️ Andressa"]
    
    Fernanda["🔧 Router FERNANDA<br/>200.201.46.192/27"]
    Rafael["🔧 Router RAFAEL<br/>200.201.46.130/27"]
    Leonardo["🔧 Router LEONARDO<br/>200.201.46.33/27"]
    
    CloudPT["☁️ Cloud-PT<br/>Frame Relay"]
    
    %% Conexões LAN
    PC1 -->|Fa 0/0<br/>200.201.46.192/27| Fernanda
    PC2 -->|Fa 0/1<br/>200.201.46.224/27| Fernanda
    PC3 -->|Fa 0/0<br/>200.201.46.33/27| Leonardo
    Andressa -->|Sub-rede 4<br/>200.201.46.97/27| Leonardo
    
    %% Conexões Serial
    Fernanda -->|PPP - Se 0/1/0<br/>200.201.46.129/27<br/>2001:201:46:2000::1/53| Rafael
    Rafael -->|PPP - Se 0/1/0<br/>200.201.46.130/27<br/>2001:201:46:2000::2/53| Fernanda
    
    Rafael -->|Frame Relay - Se 0/1/1<br/>200.201.46.66/27<br/>DLCI 100| CloudPT
    Leonardo -->|Frame Relay - Se 0/1/0.1<br/>200.201.46.65/27<br/>DLCI 100| CloudPT
    
    Leonardo -->|Frame Relay - Se 0/1/0.2<br/>200.201.46.97/27<br/>DLCI 101| Andressa
    
    style Fernanda fill:#e1f5ff
    style Rafael fill:#e1f5ff
    style Leonardo fill:#e1f5ff
    style PC1 fill:#fff9c4
    style PC2 fill:#fff9c4
    style PC3 fill:#fff9c4
    style Andressa fill:#fff9c4
    style CloudPT fill:#f3e5f5
```

---

## Descrição da Topologia

### 🖧 **Roteadores**

| Roteador | Função | Interfaces |
|----------|--------|-----------|
| **FERNANDA** | Acesso LAN | Fa 0/0, Fa 0/1, Se 0/1/0 (PPP) |
| **RAFAEL** | Intermediário | Se 0/1/0 (PPP), Se 0/1/1 (Frame Relay) |
| **LEONARDO** | Núcleo Frame Relay | Fa 0/0, Se 0/1/0 (mestre), Sub-interfaces |

---

### 🔌 **Conexões**

#### **Link PPP: Fernanda ↔ Rafael**
- **Tipo**: Point-to-Point Protocol
- **Sub-rede 5**: 200.201.46.128/27
- **Fernanda**: 200.201.46.129 (gateway do PPP)
- **Rafael**: 200.201.46.130 (outro lado do PPP)
- **Clock Rate**: 64000 bps
- **IPv6**: 2001:201:46:2000::/53

#### **Link Frame Relay: Rafael ↔ Leonardo**
- **Tipo**: Frame Relay via Cloud-PT
- **Sub-rede 3**: 200.201.46.64/27
- **Rafael (Se 0/1/1)**: 200.201.46.66 (DLCI 100)
- **Leonardo (Se 0/1/0.1)**: 200.201.46.65 (DLCI 100)
- **IPv6**: 2001:201:46:1000::/53

#### **Link Frame Relay: Leonardo ↔ Andressa**
- **Tipo**: Frame Relay via Cloud-PT
- **Sub-rede 4**: 200.201.46.96/27
- **Leonardo (Se 0/1/0.2)**: 200.201.46.97 (DLCI 101)
- **Andressa**: 200.201.46.98
- **IPv6**: 2001:201:46:1800::/53

---

### 🖥️ **Computadores Finais**

| PC | Sub-rede | IPv4 | IPv6 | Gateway |
|----|----------|------|------|---------|
| **PC1** | 7 | 200.201.46.192-223/27 | 2001:201:46:3000::/53 | Fernanda (192) |
| **PC2** | 8 | 200.201.46.224-255/27 | 2001:201:46:3800::/53 | Fernanda (224) |
| **PC3** | 1 | 200.201.46.32-63/27 | 2001:201:46:0800::/53 | Leonardo (33) |
| **Andressa** | 4 | 200.201.46.96-127/27 | 2001:201:46:1800::/53 | Leonardo (97) |

---

### 📊 **Resumo de Sub-redes**

| Sub-rede | Faixa IPv4 | Descrição | IPv6 |
|----------|-----------|-----------|------|
| 1 | 200.201.46.32/27 | Leonardo LAN | 2001:201:46:0800::/53 |
| 3 | 200.201.46.64/27 | Frame Relay Rafael ↔ Leonardo | 2001:201:46:1000::/53 |
| 4 | 200.201.46.96/27 | Frame Relay Leonardo ↔ Andressa | 2001:201:46:1800::/53 |
| 5 | 200.201.46.128/27 | PPP Fernanda ↔ Rafael | 2001:201:46:2000::/53 |
| 7 | 200.201.46.192/27 | Fernanda LAN - PC1 | 2001:201:46:3000::/53 |
| 8 | 200.201.46.224/27 | Fernanda LAN - PC2 | 2001:201:46:3800::/53 |

---

### 🛣️ **Roteamento Sumarizado**

A sub-rede 7 (PC1) e sub-rede 8 (PC2) podem ser sumarizadas em:

```
200.201.46.192/26 (255.255.255.192)
```

**Benefício:** Reduz entradas na tabela de roteamento de Rafael e Leonardo.

---

## Extensões Recomendadas para VS Code

### 1. **Markdown Preview Mermaid Support** (Recomendado ⭐)
- **ID**: `bierner.markdown-mermaid`
- **Função**: Visualizar diagramas Mermaid direto no preview do markdown
- **Vantagem**: Nativa, sem dependências externas

### 2. **PlantUML** (para diagramas mais complexos)
- **ID**: `jebbs.plantuml`
- **Função**: Suporta UML, diagramas de sequência, componentes
- **Requer**: Java instalado

### 3. **Draw.io Integration** (Alternativa gráfica)
- **ID**: `hediet.vscode-drawio`
- **Função**: Editor gráfico integrado para diagramas
- **Vantagem**: Interface visual, exportação em múltiplos formatos

### 4. **Graphviz Preview** (Para grafos mais detalhados)
- **ID**: `EE.vscode-graphviz`
- **Função**: Visualizar diagramas em linguagem Graphviz
- **Requer**: Graphviz instalado no sistema

---

## Como Usar

### **Opção 1: Mermaid (Mais Simples)**

1. Instale: **Markdown Preview Mermaid Support**
2. Abra este arquivo (`topologia.md`) no VS Code
3. Clique em "Preview" ou pressione `Ctrl+Shift+V`
4. O diagrama será renderizado automaticamente

### **Opção 2: PlantUML**

1. Instale a extensão **PlantUML**
2. Crie um arquivo `.puml` ou `.plantuml`
3. Use as sintaxes PlantUML para desenhar
4. Visualize com `Alt+D`

### **Opção 3: Draw.io**

1. Instale a extensão **Draw.io**
2. Crie um arquivo `.drawio`
3. Edite graficamente
4. Exporte como PNG, SVG, PDF

---

## Comandos Úteis

```bash
# Exportar diagrama Mermaid para PNG (usando ferramentas CLI)
npx @mermaid-js/mermaid-cli -i topologia.md -o topologia.png

# Converter PlantUML para PNG
plantuml topologia.puml

# Converter Graphviz para PNG
dot -Tpng topologia.dot -o topologia.png
```

---

**Última atualização:** 23 de maio de 2026
