# 📘 Anotações – Arquitetura do Sidecar no Kubernetes

## 🎯 Visão geral

Agora que o conceito de **sidecar** está claro, a aula explica **como o sidecar é estruturado dentro do Kubernetes** e como ele é injetado nos Pods para funcionar junto com a aplicação dentro de um Service Mesh.

---

# 🧩 1. Pods podem executar múltiplos containers

* Um Pod **pode rodar N containers**.
* No módulo de Kubernetes, vimos que **rodar múltiplas aplicações no mesmo Pod NÃO é boa prática**.

  * Exemplo ruim: aplicação A + aplicação B dentro do mesmo Pod.
  * Motivos:

    * Disputa de recursos.
    * Dificuldade de roteamento.
    * Dificuldade de escalar adequadamente.
* A boa prática:

  * **Um Pod por aplicação**.
  * ReplicaSets separados para cada aplicação.

---

# 🧱 2. Por que o sidecar é exceção a essa regra?

* Sidecar **não é uma aplicação**, mas sim um **proxy auxiliar infraestrutural**.
* É um container adicional que roda **ao lado da aplicação**, no mesmo Pod.
* Estrutura típica de um Pod com Service Mesh:

  * **Container 1:** aplicação
  * **Container 2:** sidecar (proxy, ex: Istio Envoy)

📌 *Diferentemente de aplicações, sidecars fazem parte da mesma unidade lógica e fazem sentido no mesmo Pod.*

---

# ➕ 3. É possível ter mais de um sidecar?

* Sim. Não é incomum ter múltiplos sidecars.

  * Exemplo:

    * 1 sidecar do Service Mesh (ex: Istio)
    * 1 sidecar do Vault (para segredos)
* No curso, será utilizado **apenas o sidecar do Service Mesh**.

---

# 🏗 4. Estrutura do Pod com Sidecar

Dentro de um Pod teremos dois containers principais:

1. **Container da Aplicação**
2. **Container do Sidecar (Proxy)**

Eles:

* Roda juntos.
* São **isolados**, ou seja, a aplicação não sabe que o sidecar existe.
* Compartilham o Pod, mas **não compartilham implementação**.

---

# 📜 5. Como isso funciona no Deployment (YAML)?

* No Kubernetes, você **pode** declarar vários containers no `.spec.template.spec.containers`, mas:

  * **Manualmente não escala bem.**
  * Exigiria colocar o sidecar em cada YAML de cada aplicativo.
  * Arriscado esquecer, difícil manter e padronizar.

---

# 🔄 6. Usando *injeção automática de sidecar*

Para escalar, usamos a **injeção automática do Sidecar**, oferecida pelo Service Mesh (ex: Istio).

### Você pode configurar:

* **Por namespace**, exemplo:

  * Namespace `rocketseat`:
    toda aplicação que subir nele já recebe o sidecar automaticamente.
* **Por cluster**, definindo políticas que funcionam para todo o cluster.

### Benefícios:

* Padronização.
* Evita erro humano.
* Escala facilmente.
* Todas as aplicações novas já nascem integradas ao service mesh.

---

# 🕸 7. Resultado: o service mesh está sempre presente

Ao usar injeção automática:

* Qualquer aplicação que subir:

  * Recebe o sidecar.
  * Passa a fazer parte da malha (Mesh).
  * Todo tráfego será gerenciado via proxy.

Isso garante:

* mTLS,
* Observabilidade,
* Controle de tráfego,
* Balanceamento inteligente,
* Resiliência,
* E outras funcionalidades do Mesh.

---

# 📌 8. Próxima etapa

Na próxima aula, o curso entra no tema:

* Como **gerenciar** isso dentro do cluster.
* Mais detalhes sobre **Istio** nesse contexto.

