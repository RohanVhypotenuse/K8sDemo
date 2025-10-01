To build Docker image :
 docker build -t demo-image .

To check imahes :
 docker images

To check Minikube status :
  minikube status

To start Minikube (If stopped) :
  minikube start

to create or update resources defined in pod.yml on your Kubernetes cluster :
  kubectl apply -f pod.yml

To check pods :
  kubectl get pods

To forward port :
  kubectl port-forward demoapi 5000:80
