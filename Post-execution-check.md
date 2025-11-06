Проверка после выполнения
kubectl --kubeconfig /tmp/admin-c1.conf get ns dev-dmitry dev-olga
kubectl --kubeconfig /tmp/admin-c1.conf -n dev-dmitry get sa,role,rolebinding,resourcequota,limitrange

Проверка прав разработчика
export KUBECONFIG=/root/kubeconfigs/dev-dmitry.kubeconfig

Кластерная область — запреты (и это норма):
kubectl get nodes       # Forbidden ✅
kubectl get namespaces  # Forbidden ✅

В своей namespace — доступ разрешён:
kubectl get pods,cm,secret,sa

Создадим тестовый деплой:
kubectl create deploy demo --image=nginx
kubectl expose deploy demo --port 80
kubectl logs deploy/demo -f

Проверим лимиты и квоты:
kubectl get resourcequota,limitrange
kubectl describe resourcequota dev-dmitry-quota
kubectl describe limitrange dev-dmitry-limits

Проверка прав:
kubectl auth can-i create deployment
kubectl auth can-i delete configmap
kubectl auth can-i get nodes   # no (и это правильно)

Файлы находятся здесь:

/root/kubeconfigs/*.kubeconfig


Разработчик работает так:

export KUBECONFIG=./dev-dmitry.kubeconfig
kubectl get pods

Удаление namespace
kubectl delete ns dev-dmitry
kubectl delete ns dev-olga
