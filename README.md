# 📘 **Anotação Geral – Istio: Control Plane, Data Plane e Ambient Mode**

O Istio é uma malha de serviços (Service Mesh) composta basicamente por dois grandes blocos: **Control Plane** e **Data Plane**. Cada um possui responsabilidades distintas, mas complementares para garantir observabilidade, segurança e controle de tráfego dentro de um ambiente distribuído — geralmente Kubernetes.

---

## 🧠 **1. Control Plane – O Cérebro do Istio**

O Control Plane é responsável por gerenciar e configurar o comportamento da malha. O principal componente é o **IstioD**, que consolida funções antes distribuídas em serviços separados.

### 🔧 **Componentes principais**

* **Pilot:** Converte regras de alto nível (VirtualService, DestinationRule) em configurações aplicáveis aos proxies Envoy.
* **Citadel:** Gerencia chaves, certificados e identidades para mTLS.
* **Galley:** Valida e distribui configurações para garantir consistência.

### 📌 **Responsabilidades**

* Gerenciar políticas de tráfego.
* Distribuir configurações para o Data Plane.
* Controlar segurança (mTLS, identidade, certificados).
* Ajudar o Envoy a saber para onde e como rotear tráfego.

---

## 🚚 **2. Data Plane – Onde o Tráfego Acontece**

O Data Plane é composto por proxies Envoy. No modelo clássico, cada pod tem um **sidecar Envoy**, que intercepta e processa tráfego.

### 📌 **Funções do Envoy Sidecar**

* Aplicar roteamento (L7)
* Coletar métricas e logs
* Fornecer observabilidade (telemetria)
* Aplicar regras de segurança (mTLS)
* Fazer balanceamento, retries, timeouts, circuit breaker

### 🧱 **Arquitetura Sidecar**

* Pod contém:

  * Container da aplicação
  * Container Envoy
* Todo tráfego in/out passa pelo proxy

---

## 🌐 **3. Ambient Mode – Nova Arquitetura do Istio**

O Ambient Mode elimina o sidecar e distribui o Data Plane em camadas executadas **por nó** (node-level), reduzindo custo e melhorando performance.

### 🏗️ **Estrutura**

* **Z-Tunnel (L4):**

  * Responsável por identidade e mTLS.
  * Funciona como proxy de transporte.
* **L7 Waypoint Proxy:**

  * Implementa regras de camada 7.
  * É opcional e por serviço/namespace.

### ✔️ **Vantagens**

* Menor consumo de recursos (não há 1 proxy por pod).
* Simplifica upgrades e operações.
* Menos impacto no startup dos pods.
* Observabilidade e segurança mais leves.

---

# 🧠 **Mapa Mental (Markdown)**

Você pode copiar e colar em qualquer ferramenta de mapas mentais, Obsidian ou VSCode.

```
Istio
│
├── Control Plane (IstioD)
│   │
│   ├── Pilot
│   │   ├── Configura Envoys
│   │   └── Converte políticas (VS, DR)
│   │
│   ├── Citadel
│   │   ├── Certificados
│   │   ├── Identidade
│   │   └── mTLS
│   │
│   └── Galley
│       ├── Validação de configs
│       └── Distribuição
│
├── Data Plane
│   │
│   ├── Sidecar Mode
│   │   ├── Envoy Proxy (1 por pod)
│   │   ├── Roteamento L7
│   │   ├── Telemetria
│   │   ├── Segurança/mTLS
│   │   └── Balanceamento, retries, timeouts
│   │
│   └── Ambient Mode
│       │
│       ├── Z-Tunnel (L4)
│       │   ├── Identidade
│       │   └── mTLS
│       │
│       └── Waypoint Proxy (L7)
│           ├── Políticas avançadas
│           └── Roteamento HTTP/GRPC
│
└── Objetos principais
    ├── VirtualService
    ├── DestinationRule
    └── Gateways
```
