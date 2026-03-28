This project deploys a WordPress application with a MySQL database on Kubernetes using Minikube.
MySQL is deployed using a StatefulSet to ensure stable identity and persistent storage.
A headless service is used so WordPress can connect to MySQL using DNS.
Database credentials are stored securely using Kubernetes Secrets.
WordPress is deployed using a Deployment with multiple replicas for scalability.
A ConfigMap is used to manage database configuration like host and name.
A NodePort service is created to expose the WordPress application.
Due to Docker driver limitations, kubectl port-forward is used to access the app.
Self-healing and persistence were tested by deleting pods and verifying data remains.
This project demonstrates key Kubernetes concepts like storage, networking, scaling, and debugging.