# 📘 **Anotações – Control Plane e Data Plane do Istio**

## 🎯 **Visão Geral**

O Istio é dividido em dois grandes componentes:

* **Control Plane** → Cérebro do Istio
* **Data Plane** → Responsável pelo tráfego real (dados passando pelos serviços)

Antes de entender o Istio, é importante saber o papel do **Envoy Proxy**, que atua como sidecar ou no Ambient Mode.

---

# 🧠 **Control Plane (IstioD)**

## 🏛️ O que é?

* É o **cérebro do Istio**, semelhante ao Control Plane do Kubernetes.
* Seu componente principal é o **IstioD**, que integra várias funcionalidades.

## 🔧 Componentes internos do Control Plane

### **1. Pilot**

* Responsável por **configurar os Envoy proxies**.
* Envia regras de tráfego, políticas e configurações.
* Converte regras de alto nível (ex: VirtualService) para configurações de baixo nível usadas pelo Envoy.

### **2. Citadel**

* Atua na **segurança**.
* Gerencia certificados, chaves e identidade dos serviços.
* Implementa e suporta **mTLS** dentro do Service Mesh.

### **3. Galley**

* Validador e distribuidor de configurações.
* Garante que configurações estão corretas antes de serem aplicadas.
* Ajuda a entregar configurações aos componentes corretos.

---

# ⚙️ **Funções do IstioD**

* Converte regras de alto nível em regras de rede aplicáveis ao Envoy.
* Aplica políticas de tráfego e roteamento.
* Trabalha com objetos como:

  * **VirtualService**
  * **DestinationRule**
* Faz parte do plano configurativo: regras/malhas vivem aqui.

---

# 🚚 **Data Plane (Sidecar Envoy)**

## 📌 O que é?

* É a camada onde os dados realmente trafegam.
* Composto por **vários proxies Envoy**, um por pod (no modo sidecar).
* Ele **intercepta todo tráfego de entrada e saída**.

## 🧩 Funções principais

* Roteamento dinâmico
* Coleta de telemetria (tracing, métricas)
* Aplicação das políticas enviadas pelo Control Plane
* Segurança e mTLS
* Controle de tráfego (fault injection, retries, timeouts)

## 🧱 Sidecar Proxy

Para cada pod:

* 1 container da aplicação
* 1 container Envoy como sidecar
* O Envoy intercepta e processa todo tráfego

---

# 🌐 **Ambient Mode (Nova arquitetura do Istio)**

## 🆕 O que muda?

No Ambient Mode:

* **Não existe sidecar**.
* Os pods não têm um proxy rodando ao lado.
* O Data Plane é dividido em duas camadas:

### **1. Z-Tunnel (Camada de Segurança – L4)**

* Responsável por mTLS e identidade.
* Atua como componente de camada de transporte.

### **2. L7 Proxy (Waypoint Proxy – Camada HTTP/GRPC)**

* Implementa políticas de tráfego e roteamento da camada 7.
* Equivale ao papel que o Envoy sidecar faria em L7.

## 🖥️ Execução por nó (Node-level)

* Os componentes rodam **por nó**, não por pod.
* Se assemelha ao comportamento de um **DaemonSet**.

## 💡 Benefícios

* Menor consumo de recursos:

  * Sem 1 proxy adicional por pod.
  * Sem impacto no tempo de startup do pod.
* Menos overhead operacional.

---

# 🔍 **Resumo rápido**

| Área                     | Control Plane          | Data Plane                             |
| ------------------------ | ---------------------- | -------------------------------------- |
| **Componente principal** | IstioD                 | Envoy (Sidecar) ou Z-Tunnel + L7 Proxy |
| **Função**               | Controlar e configurar | Executar tráfego e políticas           |
| **Políticas**            | Define e distribui     | Processa e aplica                      |
| **Nível**                | Configuração           | Execução                               |
| **Ambient Mode**         | Não muda               | Sem sidecar; execução por nó           |

---

# ▶️ **Próximos passos na prática**

* Subir cluster Kubernetes
* Instalar Istio
* Deploy da aplicação de exemplo
* Aplicar sidecars ou Ambient Mode
* Adicionar addons (Kiali, Grafana, Prometheus)
* Testar roteamentos, métricas e mTLS
