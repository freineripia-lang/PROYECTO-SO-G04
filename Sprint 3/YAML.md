YAML

cat << 'EOF' > ~/sprint3/deployment-g04.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: g04-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: g04-app
  template:
    metadata:
      labels:
        app: g04-app
    spec:
      containers:
      - name: g04-container
        image: freiner297625/g04-imagen:1.0
        command: ["sleep", "infinity"]
