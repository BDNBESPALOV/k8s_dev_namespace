# Роль `k8s_dev_namespace`

Роль создаёт отдельные **dev**-пространства для разработчиков в Kubernetes со своими учётками и лимитами:

- Namespace
- ServiceAccount (`<ns>-sa`)
- Role + RoleBinding (разрешения только внутри своей namespace)
- ResourceQuota (ограничения по ресурсам)
- LimitRange (лимиты по контейнерам)
- kubeconfig со **долгоживущим токеном** для доступа

Работает в **offline / air-gap** среде — использует `kubectl apply -f -`, не требует `pip install kubernetes` ни на нодах, ни на контроллере.

---

## Требования

На **контроллере** (где запускается Ansible):

| Компонент | Условие |
|----------|---------|
| Ansible | >= 2.12 |
| Коллекция | `kubernetes.core` |
| kubectl | если нет — роль сама скачает с control-plane |

На **control-plane узле**:

| Путь | Для чего |
|------|---------|
| `/etc/kubernetes/admin.conf` | доступ от имени администратора |
| `/etc/kubernetes/pki/ca.crt` | сертификат CA |

---

## Пример плейбука

`create-dev-ns.yaml`:

```yaml
---
- name: Create dev namespaces for team
  hosts: c1
  gather_facts: false

  vars:
    k8s_api_server: "https://192.168.0.110:6443"
    k8s_cluster_name: "prod"
    k8s_kubeconfig_output_dir: "/root/kubeconfigs"

    k8s_dev_namespaces:
      - name: dev-dmitry
        create_kubeconfig: true
        cpu_requests: "4"
        mem_requests: "8Gi"
        cpu_limits: "8"
        mem_limits: "16Gi"
        pods: 20
        pvc: 5
        storage: "100Gi"

      - name: dev-olga
        create_kubeconfig: true
        cpu_requests: "2"
        mem_requests: "4Gi"
        pods: 10

  roles:
    - k8s_dev_namespace
```

---

## Проверка после выполнения

```sh
kubectl --kubeconfig /tmp/admin-c1.conf get ns dev-dmitry dev-olga
kubectl --kubeconfig /tmp/admin-c1.conf -n dev-dmitry get sa,role,rolebinding,resourcequota,limitrange

# Проверка прав разработчика
export KUBECONFIG=/root/kubeconfigs/dev-dmitry.kubeconfig

# Кластерная область — запреты (и это норма):
kubectl get nodes       # Forbidden ✅
kubectl get namespaces  # Forbidden ✅

# В своей namespace — доступ разрешён:
kubectl get pods,cm,secret,sa

# Создадим тестовый деплой:
kubectl create deploy demo --image=nginx
kubectl expose deploy demo --port 80
kubectl logs deploy/demo -f

# Проверим лимиты и квоты:
kubectl get resourcequota,limitrange
kubectl describe resourcequota dev-dmitry-quota
kubectl describe limitrange dev-dmitry-limits

# Проверка прав:
kubectl auth can-i create deployment
kubectl auth can-i delete configmap
kubectl auth can-i get nodes   # no (и это правильно)

```

## Файлы находятся здесь:

```/root/kubeconfigs/*.kubeconfig```


### Разработчик работает так:

```
export KUBECONFIG=./dev-dmitry.kubeconfig
kubectl get pods
```

### Удаление namespace
```sh
kubectl delete ns dev-dmitry
kubectl delete ns dev-olga
```
 






