Aqui estão **anotações organizadas, claras e diretas** baseadas na transcrição — prontas para consulta posterior:

---

# 📘 Anotações — Gerenciamento do Istio e Sidecar no Kubernetes

## 🎯 Visão Geral

Nesta aula, o foco é entender **como acontece o gerenciamento do Sidecar e do Istio dentro de um cluster Kubernetes**, incluindo instalação, injeção automática e modos de operação.

---

# 🚀 1. Instalação do Istio (Dia Zero)

### ✔ Como instalar

O Istio pode ser instalado de duas formas:

1. **kubectl**
2. **Helm (recomendado no curso)**

   * Helm = *package manager* para Kubernetes.
   * Permite empacotar YAMLs e instalar como um *chart*.
   * Facilita a gerência de versões e atualizações.

### ✔ Uso do Helm

* Permite gerenciar o Istio como um **pacote**, não apenas como YAMLs soltos.
* Mais prático para ambientes reais.

---

# 🔧 2. Injeção Automática de Sidecar

### ✔ Por que habilitar?

* Evita ter que declarar manualmente o sidecar em todos os Deployments.
* Facilita a escalabilidade da configuração.
* Garante que qualquer aplicação nova no namespace terá o sidecar automaticamente.

### ✔ Como funciona

* A injeção acontece via **admission webhook**.
* Quando um pod é admitido:

  * O Istio verifica se o namespace tem injeção habilitada.
  * Se sim, injeta automaticamente o **container proxy** no pod.

### ✔ Caso não habilite

* Precisa declarar manualmente o sidecar em cada YAML → **não escala bem**.

---

# 🗂 3. Descoberta de Serviços

### ✔ Como o Istio descobre serviços?

* Utiliza **a própria API do Kubernetes**.
* Aproveita recursos nativos:

  * *Match Labels*
  * *Selectors*
  * Serviços do Kubernetes (Service)

---

# 📦 4. Namespace do Istio

### ✔ Onde ficam os componentes?

Todos os componentes instalados do Istio ficam no namespace:

```
istio-system
```

* É o namespace recomendado pela documentação.
* Pode ser outro nome, mas não é comum.
* Ali ficam control plane, webhooks, proxy injector, etc.

### ✔ Monitoramento

* O namespace pode ser monitorado separadamente.
* Existem ferramentas integráveis para observar o funcionamento da malha.

---

# 🛠 5. CLI do Istio — `istioctl`

### ✔ Para que serve?

* Ferramenta oficial do Istio para:

  * Diagnóstico
  * Instalação local
  * Inspeção da malha
  * Gerenciamento de recursos do Istio

### ✔ No curso

* Será usada principalmente em ambiente local.
* Em produção normalmente existem abstrações extras.

---

# 🟦 6. Ambient Mode (Modo Ambiente)

### ✔ O que é?

* Modo alternativo de operação do Istio.
* **Não usa Sidecar**.
* Remove a necessidade de rodar dois containers no mesmo pod.
* Arquitetura diferente, ligada ao **nó Kubernetes**.

### ✔ Situação atual

* Ainda **pouco difundido**.
* O curso foca principalmente no modo **Sidecar**, mas abordará o Ambient Mode no final.

---

# 🎛 7. Diferenças: Sidecar vs Ambient Mode

| Característica    | Sidecar         | Ambient Mode       |
| ----------------- | --------------- | ------------------ |
| Containers no pod | 2 (app + proxy) | Apenas app         |
| Escopo            | Pod             | Nó                 |
| Popularidade      | Muito difundido | Ainda pouco usado  |
| Overhead          | Maior           | Menor              |
| Arquitetura       | Proxy por pod   | Proxy centralizado |

---

# 🧩 8. Resumo Final

* Istio deve ser instalado no cluster antes de qualquer coisa.
* Utilize Helm para melhor gerenciamento.
* Habilite a **injeção automática** do sidecar para evitar configuração manual.
* O Istio usa a API do Kubernetes para descobrir serviços.
* Todos os componentes ficam no namespace **istio-system**.
* `istioctl` será usado para administração durante o curso.
* Dois modos de operação:

  * **Sidecar (principal)**
  * **Ambient Mode (sem sidecar)**
