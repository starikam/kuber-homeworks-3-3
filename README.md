# Домашнее задание к занятию «Как работает сеть в K8s - Викторов Михаил»

### Задание 1. Создать сетевую политику или несколько политик для обеспечения доступа

1. Создать deployment'ы приложений frontend, backend и cache и соответсвующие сервисы.
2. В качестве образа использовать network-multitool.
3. Разместить поды в namespace App.
4. Создать политики, чтобы обеспечить доступ frontend -> backend -> cache. Другие виды подключений должны быть запрещены.
5. Продемонстрировать, что трафик разрешён и запрещён.

------

## Решение

## Задание 1. Создать сетевую политику или несколько политик для обеспечения доступа

### Кластер и манифесты

На учебном kubeadm-кластере с Kubernetes `v1.36.8` обновил ядро до `5.15.0-139-generic` и заменил Flannel на Calico `v3.33.1`. Использовал VXLAN с пулом Подов `10.244.0.0/16` и стандартный режим iptables. [Требования Calico](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements), [настройка VXLAN](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/config-options#switching-from-ip-in-ip-to-vxlan)

- [Наложение Kustomize для Calico](calico/kustomization.yaml).
- [Пространство имён, Deployment и Service](manifests/workloads.yaml).
- [Сетевые политики](manifests/network-policies.yaml).

![Пять нод с Calico, пул VXLAN и работающий CoreDNS](shots/01-calico.png)

Развернул `frontend`, `backend` и `cache` из `wbitt/network-multitool`. У каждого приложения один под и свой `ClusterIP` Service на порту `80`. [Правила имён Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-label-names)

### Правила доступа

- `default-deny` изолирует входящий и исходящий трафик всех Подов в `app`.
- `frontend-egress` разрешает `frontend` исходящее соединение к `backend` по TCP `80`.
- `backend-ingress-egress` разрешает `backend` принимать TCP `80` от `frontend` и открывать соединение к `cache` по TCP `80`.
- `cache-ingress` разрешает `cache` принимать TCP `80` от `backend`.

Для разрешённого соединения должны совпасть исходящая политика источника и входящая политика назначения. Ответный трафик по установленному соединению разрешён автоматически. DNS внутри `app` в политиках не разрешён. [Kubernetes о поведении NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

### Проверка трафика

До применения политик все шесть направлений между тремя Service вернули HTTP `200`. HTTPS к IP Пода `backend` также вернул `200`.

![Подготовленные приложения и проверка доступности до применения политик](shots/02-before.png)

После применения политик каждый запрос выполнил из Пода соответствующего приложения.

| Источник | Назначение | Результат по TCP `80` |
| --- | --- | --- |
| `frontend` | `backend` | HTTP `200` |
| `backend` | `cache` | HTTP `200` |
| `frontend` | `cache` | Тайм-аут |
| `backend` | `frontend` | Тайм-аут |
| `cache` | `frontend` | Тайм-аут |
| `cache` | `backend` | Тайм-аут |

Оба разрешённых соединения вернули `200` по IP Service и непосредственно по IP Пода назначения.

![Разрешённые запросы через Service и напрямую к Подам](shots/03-allowed.png)

Дополнительно проверил запрещённые запросы из `frontend` к IP Пода `cache`, к Service из пространства имён `kubeadm-check` и к TCP `443` Пода `backend`. Все они завершились тайм-аутом `curl` с кодом `28`.

![Запрещённые запросы к Service, напрямую к Подам и на TCP 443](shots/04-denied.png)
