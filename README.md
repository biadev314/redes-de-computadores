<div align="center">

# 🌐 Redes de Computadores

### Guia visual e direto ao ponto para entender como a internet e as redes funcionam

![Nível](https://img.shields.io/badge/n%C3%ADvel-iniciante-brightgreen?style=for-the-badge)
![Tema](https://img.shields.io/badge/tema-redes-blue?style=for-the-badge)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-yellow?style=for-the-badge)
![Contribui%C3%A7%C3%B5es](https://img.shields.io/badge/contribui%C3%A7%C3%B5es-bem--vindas-ff69b4?style=for-the-badge)

</div>

---

### 📑 Sumário

1. [O que é uma rede?](#-o-que-é-uma-rede)
2. [Componentes de uma rede](#-componentes-de-uma-rede)
3. [Tipos de rede (por abrangência)](#-tipos-de-rede-por-abrangência)
4. [Topologias](#-topologias)
5. [Modelo OSI](#-modelo-osi)
6. [Modelo TCP/IP](#-modelo-tcpip)
7. [Endereçamento: IP, MAC e máscara](#-endereçamento-ip-mac-e-máscara)
8. [Protocolos e portas comuns](#-protocolos-e-portas-comuns)
9. [Dispositivos de rede](#-dispositivos-de-rede)
10. [Meios de transmissão](#-meios-de-transmissão)
11. [O que acontece ao abrir um site?](#-o-que-acontece-ao-abrir-um-site)
12. [Comandos úteis](#-comandos-úteis)
13. [Noções de segurança](#-noções-de-segurança)
14. [Para continuar estudando](#-para-continuar-estudando)

---

### 🧠 O que é uma rede?

Uma **rede de computadores** é um conjunto de dispositivos (computadores, celulares, servidores, impressoras, câmeras, etc.) conectados entre si para **trocar dados e compartilhar recursos**, como arquivos, impressoras e acesso à internet.

```mermaid
graph LR
    A["💻 Notebook"] --- R(("🔀 Roteador"))
    B["📱 Celular"] --- R
    C["🖨️ Impressora"] --- R
    D["🖥️ Desktop"] --- R
    R --- I(("☁️ Internet"))
```

**Para que servem?**

| Objetivo | Exemplo |
|---|---|
| 📂 Compartilhar arquivos | Pasta compartilhada no escritório |
| 🖨️ Compartilhar dispositivos | Uma impressora para vários computadores |
| 🌍 Acessar a internet | Navegar, streaming, jogos online |
| 💬 Comunicação | E-mail, chamadas de vídeo, mensageiros |
| 🗄️ Centralizar serviços | Servidores de banco de dados e aplicações |

---

### 🧩 Componentes de uma rede

Toda rede é composta, basicamente, por quatro peças:

```mermaid
graph TD
    R["🌐 Rede"] --> H["🖥️ Hosts<br/>(quem envia e recebe dados)"]
    R --> D["🔀 Dispositivos de rede<br/>(switch, roteador...)"]
    R --> M["🔌 Meios de transmissão<br/>(cabo, fibra, Wi-Fi)"]
    R --> P["📜 Protocolos<br/>(regras de comunicação)"]
```

- **Hosts:** computadores, celulares, servidores, IoT.
- **Dispositivos de rede:** equipamentos que conectam e direcionam o tráfego.
- **Meios de transmissão:** o caminho físico (ou sem fio) por onde os dados passam.
- **Protocolos:** o "idioma" em comum que permite que todos se entendam (HTTP, TCP, IP...).

---

### 📡 Tipos de rede (por abrangência)

As redes são classificadas pelo **tamanho da área** que cobrem.

| Sigla | Nome | Alcance | Exemplo |
|:---:|---|---|---|
| **PAN** | Personal Area Network | ~1 a 10 m | Fone Bluetooth com o celular |
| **LAN** | Local Area Network | Casa, escritório, escola | Rede do seu Wi-Fi de casa |
| **WLAN** | Wireless LAN | Igual à LAN, sem fio | Wi-Fi de uma cafeteria |
| **CAN** | Campus Area Network | Campus ou conjunto de prédios | Rede de uma universidade |
| **MAN** | Metropolitan Area Network | Cidade ou região metropolitana | Rede de uma prefeitura |
| **WAN** | Wide Area Network | País, continente, mundo | **A internet** |
| **SAN** | Storage Area Network | Datacenter | Rede dedicada a armazenamento |
| **VPN** | Virtual Private Network | Qualquer (é "virtual") | Acesso seguro à rede da empresa de casa |

#### Visualizando a escala

```mermaid
graph TD
    PAN["📶 PAN<br/>Pessoal"] --> LAN["🏠 LAN<br/>Local"]
    LAN --> CAN["🏫 CAN<br/>Campus"]
    CAN --> MAN["🏙️ MAN<br/>Metropolitana"]
    MAN --> WAN["🌍 WAN<br/>Global"]
```

#### Detalhando cada uma

<details>
<summary><b>📶 PAN — Rede Pessoal</b></summary>

Conecta dispositivos muito próximos de uma pessoa. Normalmente usa **Bluetooth**, **NFC** ou **USB**. Exemplo: smartwatch + celular + fone de ouvido.
</details>

<details>
<summary><b>🏠 LAN — Rede Local</b></summary>

A mais comum no dia a dia. Alta velocidade, baixo custo e geralmente administrada por uma única pessoa ou organização. Usa **switches** e **roteadores**, via cabo (Ethernet) ou Wi-Fi.
</details>

<details>
<summary><b>🏫 CAN — Rede de Campus</b></summary>

Interliga várias LANs dentro de uma área limitada, como um campus universitário ou um complexo industrial.
</details>

<details>
<summary><b>🏙️ MAN — Rede Metropolitana</b></summary>

Cobre uma cidade inteira. Muito usada por provedores de internet, órgãos públicos e empresas com várias unidades na mesma cidade.
</details>

<details>
<summary><b>🌍 WAN — Rede de Longa Distância</b></summary>

Conecta redes em grandes distâncias, usando infraestrutura de operadoras (cabos submarinos, satélites, fibra). **A internet é a maior WAN do mundo.**
</details>

<details>
<summary><b>🔒 VPN — Rede Privada Virtual</b></summary>

Cria um "túnel" criptografado sobre uma rede pública (a internet), permitindo acessar recursos privados com segurança.

```mermaid
graph LR
    U["🏡 Funcionário em casa"] -- "🔐 Túnel criptografado" --> I(("☁️ Internet"))
    I -- "🔐" --> E["🏢 Rede da empresa"]
```
</details>

---

### 🕸️ Topologias

**Topologia** é a forma como os dispositivos estão organizados e conectados.

#### ⭐ Estrela (a mais usada hoje)

Todos se conectam a um ponto central (switch).

```mermaid
graph TD
    SW(("🔀 Switch")) --- A["💻 PC 1"]
    SW --- B["💻 PC 2"]
    SW --- C["💻 PC 3"]
    SW --- D["🖨️ Impressora"]
```

✅ Fácil de administrar, falha de um cabo não derruba todos
❌ Se o switch central cai, toda a rede para

#### 🚌 Barramento

Todos compartilham um único cabo principal.

```mermaid
graph LR
    A["💻 PC 1"] --- B["💻 PC 2"] --- C["💻 PC 3"] --- D["💻 PC 4"]
```

✅ Barato e simples
❌ Se o cabo principal falha, tudo para. Praticamente em desuso.

#### 🔄 Anel

Cada dispositivo se conecta a dois vizinhos, formando um círculo.

```mermaid
graph LR
    A["💻 PC 1"] --- B["💻 PC 2"] --- C["💻 PC 3"] --- D["💻 PC 4"] --- A
```

✅ Desempenho previsível
❌ Uma falha pode interromper o anel

#### 🕸️ Malha (Mesh)

Cada dispositivo se conecta a vários outros.

```mermaid
graph LR
    A["💻 A"] --- B["💻 B"]
    A --- C["💻 C"]
    A --- D["💻 D"]
    B --- C
    B --- D
    C --- D
```

✅ Muito redundante e confiável (a internet funciona assim)
❌ Caro e complexo

#### 🌳 Árvore

Combinação de estrelas ligadas hierarquicamente.

```mermaid
graph TD
    R(("🔀 Switch Principal")) --- S1(("🔀 Switch 1"))
    R --- S2(("🔀 Switch 2"))
    S1 --- A["💻"]
    S1 --- B["💻"]
    S2 --- C["💻"]
    S2 --- D["💻"]
```

#### 📊 Comparativo

| Topologia | Custo | Tolerância a falhas | Uso atual |
|---|:---:|:---:|---|
| Estrela | Médio | Média | ⭐⭐⭐⭐⭐ Muito comum |
| Barramento | Baixo | Baixa | ⭐ Raro |
| Anel | Médio | Baixa | ⭐⭐ Específico |
| Malha | Alto | Alta | ⭐⭐⭐⭐ Backbones e Wi-Fi mesh |
| Árvore | Médio | Média | ⭐⭐⭐⭐ Redes corporativas |

---

### 🧱 Modelo OSI

O **modelo OSI** (Open Systems Interconnection) divide a comunicação em **7 camadas**, cada uma com uma responsabilidade. É um modelo de referência para estudar e diagnosticar problemas.

```mermaid
graph TD
    L7["7 · Aplicação<br/>HTTP, DNS, SMTP"]
    L6["6 · Apresentação<br/>Criptografia, compressão, formatos"]
    L5["5 · Sessão<br/>Abertura e controle de sessões"]
    L4["4 · Transporte<br/>TCP, UDP"]
    L3["3 · Rede<br/>IP, roteamento"]
    L2["2 · Enlace<br/>Ethernet, MAC, Wi-Fi"]
    L1["1 · Física<br/>Cabos, sinais, bits"]
    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

| Camada | Nome | Unidade de dados | O que faz | Exemplos |
|:---:|---|---|---|---|
| 7 | **Aplicação** | Dados | Interface com o usuário/aplicativo | HTTP, HTTPS, FTP, DNS, SMTP |
| 6 | **Apresentação** | Dados | Formatação, criptografia, compressão | TLS/SSL, JPEG, ASCII |
| 5 | **Sessão** | Dados | Estabelece e encerra sessões | NetBIOS, RPC |
| 4 | **Transporte** | Segmento / Datagrama | Entrega confiável (ou rápida) entre processos | TCP, UDP |
| 3 | **Rede** | Pacote | Endereçamento lógico e roteamento | IP, ICMP, roteadores |
| 2 | **Enlace** | Quadro (Frame) | Entrega entre dispositivos vizinhos | Ethernet, Wi-Fi, switches |
| 1 | **Física** | Bits | Transmissão do sinal | Cabos, fibra, hubs, rádio |

> 💡 **Dica para decorar (de cima para baixo):**
> **A**ntes **A**presentar **S**e **T**omar **R**efresco **E**m **F**amília ✅
> (Aplicação, Apresentação, Sessão, Transporte, Rede, Enlace, Física)

---

### 🔁 Modelo TCP/IP

É o modelo **realmente usado** na internet. Tem **4 camadas** (algumas fontes consideram 5).

```mermaid
graph LR
    subgraph OSI
        o1["Aplicação"]
        o2["Apresentação"]
        o3["Sessão"]
        o4["Transporte"]
        o5["Rede"]
        o6["Enlace"]
        o7["Física"]
    end
    subgraph TCPIP["TCP/IP"]
        t1["Aplicação"]
        t2["Transporte"]
        t3["Internet"]
        t4["Acesso à rede"]
    end
    o1 --> t1
    o2 --> t1
    o3 --> t1
    o4 --> t2
    o5 --> t3
    o6 --> t4
    o7 --> t4
```

| Camada TCP/IP | Equivale no OSI | Protocolos |
|---|---|---|
| **Aplicação** | 5, 6 e 7 | HTTP, HTTPS, DNS, SSH, SMTP |
| **Transporte** | 4 | TCP, UDP |
| **Internet** | 3 | IP, ICMP, ARP |
| **Acesso à rede** | 1 e 2 | Ethernet, Wi-Fi |

#### ⚔️ TCP vs UDP

| | **TCP** | **UDP** |
|---|---|---|
| Conexão | Orientado a conexão (handshake) | Sem conexão |
| Confiabilidade | Garante entrega e ordem | Não garante |
| Velocidade | Mais lento | Mais rápido |
| Usado em | Web, e-mail, transferência de arquivos | Streaming, jogos, chamadas de voz, DNS |

**Three-way handshake do TCP:**

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    C->>S: SYN (quero conectar)
    S-->>C: SYN-ACK (ok, pode conectar)
    C->>S: ACK (conexão estabelecida)
    Note over C,S: Dados podem ser trocados
```

---

### 🏷️ Endereçamento: IP, MAC e máscara

#### Endereço MAC (camada 2)

Identificador **físico** da placa de rede, gravado de fábrica. Tem 48 bits.
Exemplo: `00:1A:2B:3C:4D:5E`

#### Endereço IP (camada 3)

Identificador **lógico** do dispositivo na rede. Muda conforme a rede em que você está.

| | **IPv4** | **IPv6** |
|---|---|---|
| Tamanho | 32 bits | 128 bits |
| Exemplo | `192.168.0.10` | `2001:db8::1` |
| Quantidade | ~4,3 bilhões | Praticamente ilimitada |

#### IPs privados (IPv4)

Usados dentro de redes locais, não roteáveis na internet:

| Faixa | CIDR | Uso típico |
|---|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | Grandes redes |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | Redes médias |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | Redes domésticas |

#### Máscara de sub-rede e CIDR

A máscara define **qual parte do IP é a rede** e qual é o host.

| CIDR | Máscara | Hosts utilizáveis |
|:---:|---|---:|
| `/8` | `255.0.0.0` | 16.777.214 |
| `/16` | `255.255.0.0` | 65.534 |
| `/24` | `255.255.255.0` | 254 |
| `/30` | `255.255.255.252` | 2 |

> Exemplo: `192.168.1.10/24` → rede `192.168.1.0`, hosts de `.1` a `.254`, broadcast `192.168.1.255`.

#### Outros conceitos essenciais

- **Gateway padrão:** o roteador que leva seus dados para fora da rede local.
- **DHCP:** atribui IPs automaticamente aos dispositivos.
- **DNS:** traduz nomes (`google.com`) em IPs.
- **NAT:** permite que vários dispositivos com IP privado compartilhem um único IP público.

```mermaid
graph LR
    A["💻 192.168.0.10"] --> NAT{{"🔀 Roteador com NAT<br/>IP público: 203.0.113.5"}}
    B["📱 192.168.0.11"] --> NAT
    C["📺 192.168.0.12"] --> NAT
    NAT --> I(("☁️ Internet"))
```

---

### 🔌 Protocolos e portas comuns

| Protocolo | Porta | Transporte | Função |
|---|:---:|:---:|---|
| **HTTP** | 80 | TCP | Navegação web (sem criptografia) |
| **HTTPS** | 443 | TCP | Navegação web segura |
| **FTP** | 20/21 | TCP | Transferência de arquivos |
| **SSH** | 22 | TCP | Acesso remoto seguro |
| **Telnet** | 23 | TCP | Acesso remoto (inseguro) |
| **SMTP** | 25 / 587 | TCP | Envio de e-mail |
| **DNS** | 53 | UDP/TCP | Resolução de nomes |
| **DHCP** | 67/68 | UDP | Atribuição automática de IP |
| **POP3** | 110 | TCP | Recebimento de e-mail |
| **IMAP** | 143 | TCP | Recebimento de e-mail (sincronizado) |
| **RDP** | 3389 | TCP | Área de trabalho remota (Windows) |

---

### 🖧 Dispositivos de rede

| Dispositivo | Camada OSI | O que faz |
|---|:---:|---|
| 🔌 **Hub** | 1 | Repete o sinal para todas as portas (obsoleto) |
| 🔀 **Switch** | 2 (ou 3) | Encaminha quadros apenas para o destino correto, usando o MAC |
| 🧭 **Roteador** | 3 | Conecta redes diferentes e escolhe o melhor caminho usando o IP |
| 📶 **Access Point** | 2 | Fornece acesso Wi-Fi a uma rede cabeada |
| 🛡️ **Firewall** | 3 a 7 | Filtra o tráfego conforme regras de segurança |
| 📞 **Modem** | 1 | Converte o sinal do provedor (fibra, cabo, DSL) para a rede local |
| ⚖️ **Load Balancer** | 4 a 7 | Distribui o tráfego entre vários servidores |

**Como tudo se conecta em uma casa típica:**

```mermaid
graph LR
    ISP(("☁️ Provedor")) --> M["📞 Modem/ONU"]
    M --> R["🧭 Roteador + Wi-Fi"]
    R --> SW["🔀 Switch"]
    R -. "Wi-Fi" .-> P["📱 Celulares"]
    R -. "Wi-Fi" .-> N["💻 Notebooks"]
    SW --> PC["🖥️ Desktop"]
    SW --> TV["📺 Smart TV"]
```

---

### 🪢 Meios de transmissão

| Meio | Velocidade típica | Alcance | Observações |
|---|---|---|---|
| **Cabo par trançado** (Cat5e, Cat6) | 1 a 10 Gbps | até 100 m | Padrão em redes locais (conector RJ-45) |
| **Cabo coaxial** | Centenas de Mbps | Centenas de m | Usado em TV a cabo e alguns provedores |
| **Fibra óptica** | 10 Gbps a Tbps | Quilômetros | Usa luz, imune a interferência eletromagnética |
| **Wi-Fi** (802.11) | 100 Mbps a vários Gbps | Dezenas de metros | Prático, mas sujeito a interferência |
| **Bluetooth** | até ~3 Mbps | ~10 m | Dispositivos pessoais (PAN) |
| **Celular** (4G/5G) | 50 Mbps a Gbps | Quilômetros | Rede móvel |

#### Padrões Wi-Fi

| Padrão | Nome comercial | Frequência |
|---|---|---|
| 802.11n | Wi-Fi 4 | 2,4 / 5 GHz |
| 802.11ac | Wi-Fi 5 | 5 GHz |
| 802.11ax | Wi-Fi 6 / 6E | 2,4 / 5 / 6 GHz |
| 802.11be | Wi-Fi 7 | 2,4 / 5 / 6 GHz |

---

### 🌍 O que acontece ao abrir um site?

Ao digitar `exemplo.com` no navegador, acontece uma sequência de etapas em milissegundos:

```mermaid
sequenceDiagram
    participant N as 🌐 Navegador
    participant D as 📖 Servidor DNS
    participant S as 🖥️ Servidor Web
    N->>D: Qual é o IP de exemplo.com?
    D-->>N: É 93.184.216.34
    N->>S: TCP SYN
    S-->>N: TCP SYN-ACK
    N->>S: TCP ACK
    N->>S: Handshake TLS (HTTPS)
    S-->>N: Certificado e chaves
    N->>S: HTTP GET /
    S-->>N: 200 OK + HTML da página
    Note over N: O navegador renderiza a página
```

**Resumo:** DNS → conexão TCP → TLS → requisição HTTP → resposta → renderização.

#### Encapsulamento dos dados

Ao descer pelas camadas, cada uma adiciona seu **cabeçalho** aos dados:

```
┌─────────────────────────────────────────────────────────┐
│ Aplicação  │            DADOS (HTTP)                    │
├─────────────────────────────────────────────────────────┤
│ Transporte │ Cab. TCP │ DADOS                           │  → Segmento
├─────────────────────────────────────────────────────────┤
│ Rede       │ Cab. IP │ Cab. TCP │ DADOS                 │  → Pacote
├─────────────────────────────────────────────────────────┤
│ Enlace     │ Cab. Eth │ Cab. IP │ Cab. TCP │ DADOS │ FCS│  → Quadro
├─────────────────────────────────────────────────────────┤
│ Física     │ 0101001101010010101001010...               │  → Bits
└─────────────────────────────────────────────────────────┘
```

---

### 🛠️ Comandos úteis

| Comando | Sistema | Para que serve |
|---|---|---|
| `ping google.com` | Todos | Testa se um host responde e mede a latência |
| `ipconfig` / `ip a` | Windows / Linux | Mostra seus endereços IP e interfaces |
| `tracert` / `traceroute` | Windows / Linux | Mostra o caminho até o destino, salto a salto |
| `nslookup` / `dig` | Todos | Consulta DNS |
| `netstat -an` / `ss -tuln` | Windows / Linux | Lista conexões e portas abertas |
| `arp -a` | Todos | Mostra a tabela IP ↔ MAC |
| `curl -I https://exemplo.com` | Todos | Mostra os cabeçalhos HTTP de uma resposta |

**Exemplo:**

```bash
$ ping -c 3 google.com
PING google.com (142.250.78.14): 56 data bytes
64 bytes from 142.250.78.14: icmp_seq=0 ttl=117 time=12.3 ms
64 bytes from 142.250.78.14: icmp_seq=1 ttl=117 time=11.9 ms
64 bytes from 142.250.78.14: icmp_seq=2 ttl=117 time=12.1 ms
```

---

### 🔐 Noções de segurança

Conceitos básicos para proteger uma rede:

- 🔒 **Use HTTPS/TLS** sempre que possível.
- 🛡️ **Firewall** ativo para filtrar o tráfego indesejado.
- 🔑 **Senhas fortes** e **WPA3** (ou WPA2) no Wi-Fi.
- 🧱 **Segmente a rede** (por exemplo, rede separada para visitantes e dispositivos IoT).
- 🔄 **Mantenha firmware e sistemas atualizados.**
- 🚫 **Desative serviços que você não usa** (portas abertas desnecessárias).
- 🌐 **Use VPN** em redes públicas.

> ⚠️ **Aviso:** pratique segurança apenas em ambientes que você possui ou tem autorização explícita para testar.

---

### 📚 Para continuar estudando

**Cursos e canais**
- [Professor Messer (YouTube)](https://www.youtube.com/@professormesser): redes e Security+ gratuitos
- [Cisco Networking Academy](https://www.netacad.com/): cursos oficiais (CCNA)
- [Curso de Redes do Gustavo Guanabara](https://www.youtube.com/@CursoemVideo): em português

**Prática**
- [Cisco Packet Tracer](https://www.netacad.com/): simulador de redes
- [Wireshark](https://www.wireshark.org/): analisador de pacotes
- [TryHackMe](https://tryhackme.com/): trilha "Pre Security"

**Livros**
- *Redes de Computadores*: Andrew S. Tanenbaum
- *Redes de Computadores e a Internet*: Kurose & Ross

**Certificações**
- CompTIA Network+
- Cisco CCNA

---

### 🤝 Contribuindo

Sugestões e correções são bem-vindas!

1. Faça um **fork** do repositório
2. Crie uma branch: `git checkout -b minha-melhoria`
3. Commit: `git commit -m "Melhora seção X"`
4. Push: `git push origin minha-melhoria`
5. Abra um **Pull Request**

---

<div align="center">

⭐ Se este material te ajudou, deixe uma estrela no repositório!

</div>
