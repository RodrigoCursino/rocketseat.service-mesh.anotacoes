# 📝 **Anotações – Envoy Proxy (Fundamento do Istio)**

## 🎯 **1. O que é o Envoy Proxy**

* É a **base do Istio**.
* Desenvolvido originalmente pela **Lyft**.
* Atualmente é **open source** e mantido pela **CNCF**.
* É um **proxy de altíssimo desempenho**, projetado para ambientes modernos de microsserviços.

---

## ⚙️ **2. Em que camadas o Envoy atua?**

O Envoy opera em duas camadas fundamentais do modelo OSI:

* **Camada 4 – TCP**
* **Camada 7 – HTTP/GRPC**

Isso permite:

* Controle de tráfego em nível de protocolo (TCP)
* Inspeção e roteamento inteligente em nível de aplicação (HTTP/GRPC)
* Alto desempenho para tráfego interno entre serviços

---

## 🧩 **3. Design desacoplado**

* Criado desde o início para ser **completamente desacoplado da aplicação**.
* A aplicação **não precisa conhecer** nem interagir diretamente com o Envoy.
* Zero dependência do código.
* O Envoy funciona como um **proxy de rede independente**, mantendo:

  * Isolamento total
  * Flexibilidade
  * Implementação transparente para os desenvolvedores

---

## 🧠 **4. Abstração de rede**

* Oferece **alta abstração** dos detalhes de rede.
* O desenvolvedor **não precisa entender profundamente** sobre protocolos complexos, retries, timeouts, balanceamento etc.
* O Envoy encapsula:

  * Regras de tráfego
  * Conceitos avançados de networking
  * Observabilidade
  * Telemetria
  * Segurança

Isso facilita muito a construção de serviços distribuídos.

---

## 📡 **5. Papel no Istio: Data Plane**

* Dentro do Istio, o Envoy funciona exclusivamente no **Data Plane**.
* É responsável por:

  * Gerenciar o tráfego entre serviços
  * Aplicar políticas definidas pelo Control Plane
  * Coletar métricas e telemetria
  * Suportar recursos como mTLS, retries, circuit breaker, etc.

Por isso o vídeo apresenta primeiro o Envoy antes de explicar:

* **Control Plane**
* **Data Plane do Istio**

---

## 🧱 **6. Resumo rápido**

* Envoy = Proxy de alto desempenho criado pela Lyft.
* Atua em **L4 (TCP)** e **L7 (HTTP/GRPC)**.
* Base estrutural do Istio.
* Opera no **Data Plane**.
* Totalmente **desacoplado da aplicação**.
* Fornece **alta abstração** da infraestrutura de rede.
