.PHONY: alertmanager

all: alertmanager

# Upload the alertmanager configuration to the Kubernetes cluster
alertmanager:
	kubectl create configmap -n monitoring alertmanager-config --from-file=alertmanager.yaml=alertmanager.yaml -o yaml --dry-run=client | kubectl apply -f -
