# 📝 **Anotações – Arquitetura do Istio (Visão Teórica)**

## 🎯 **1. O Istio é um CRD (Custom Resource Definition)**

* O Istio **estende a API do Kubernetes**.
* Seus manifestos são escritos em **YAML**, como no Kubernetes, porém usando **APIs próprias do Istio**.
* Esse modelo garante **alta integração com o Kubernetes**.
* Dessa forma, novos recursos e comportamentos são adicionados ao cluster sem alterar o Kubernetes original.

---

## 🔓 **2. Open Source e História**

* Criado originalmente por **IBM**, **Google** e **Lyft**.
* Lançado em **2017**.
* Em **2022** ganhou suporte ao **Ambient Mode**.
* Atualmente é mantido pela **CNCF (Cloud Native Computing Foundation)**.
* CNCF também cuida de outras Service Meshes: **Kuma, Cilium, Linkerd**, etc.

---

## 🔌 **3. Modos de Funcionamento do Istio**

### 🔸 **Sidecar Mode (o mais comum)**

* Cada Pod recebe um segundo container (proxy Envoy) ao lado da aplicação.
* É o modo tradicional e mais amplamente usado.

### 🔸 **Ambient Mode (mais novo)**

* Eliminou o sidecar.
* Não há dois containers por Pod.
* A lógica da malha é movida para uma camada mais associada ao **nó (node)**.
* Ainda pouco difundido comparado ao Sidecar.

---

## 🧩 **4. Add-ons do Istio**

* O Istio oferece **vários add-ons** que ampliam suas funcionalidades:

  * observabilidade,
  * dashboards,
  * métricas,
  * logs,
  * tracing.
* O fluxo típico é:

  * Instalar o Istio → Instalar add-ons → Habilitar features extras.

---

## 🧠 **5. Arquitetura: Control Plane e Data Plane**

### 📘 **Control Plane**

* Responsável por:

  * configuração,
  * políticas,
  * regras de tráfego,
  * segurança.
* Similar ao conceito de Control Plane do Kubernetes.

### 📗 **Data Plane**

* Responsável por:

  * tráfego de dados,
  * comunicação entre serviços,
  * observabilidade e segurança aplicadas ao tráfego.

---

## 🌐 **6. Instalações Multicluster e Multitenant**

* **Suportado oficialmente** pelo Istio.
* Pode-se ter:

  * uma única malha em vários clusters,
  * múltiplas malhas em um único cluster (multilocatário).
* Adequado para empresas com ambientes grandes ou segmentados.

---

## 🧱 **7. Conclusão dessa Parte Teórica**

* Istio amplia o Kubernetes de forma nativa via CRDs.
* É modular, open source e amplamente utilizado no mercado.
* Possui dois modelos de implantação: **Sidecar** e **Ambient Mode**.
* É composto por **Control Plane + Data Plane**.
* Preparação importante antes de ir para a parte prática:

  * instalação,
  * habilitar sidecar injection,
  * entender Envoy,
  * entender os componentes que formam o Control/Data Plane.
