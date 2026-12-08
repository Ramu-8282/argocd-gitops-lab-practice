# Argo CD GitOps Lab
A lightweight Nginx website for learning GitOps on Kubernetes. Requires a working cluster, kubectl, Argo CD installed in argocd, Git and access to the container registry. No cloud load balancer is created by this application.

## Publish
Create an empty GitHub repository named argocd-gitops-lab (public for easiest lab setup, or configure Argo CD credentials for private access). From this extracted directory run:
```bash
git init -b main
git add .
git commit -m "Add GitOps practice lab"
git remote add origin https://github.com/Ramu-8282/argocd-gitops-lab.git
git push -u origin main
```
Authenticate with GitHub as required. Change the URL in argocd/application.yaml before committing if using another repository.

## Deploy
In Argo CD create an app named gitops-web, project default, repository URL above, revision main, path manifests, destination https://kubernetes.default.svc, namespace gitops-lab, manual sync, Create Namespace enabled. Alternatively run `kubectl apply -f argocd/application.yaml` from the extracted directory. Do not do both. Click Sync and Synchronize. The namespace manifest is included explicitly.
```bash
kubectl get ns gitops-lab
kubectl get all -n gitops-lab
kubectl rollout status deployment/gitops-web -n gitops-lab --timeout=180s
kubectl get endpointslices -n gitops-lab
```
## Access
Preferred: run `kubectl port-forward -n gitops-lab svc/gitops-web 8081:80` on EC2 and keep it running. On Windows PowerShell in another terminal run `ssh -i "C:\path\key.pem" -N -L 8081:127.0.0.1:8081 ec2-user@YOUR_EC2_PUBLIC_DNS` (replace placeholders). Open http://localhost:8081. If kubectl runs locally, no SSH tunnel is needed. Alternatively use http://WORKER_PUBLIC_IP:30081 if the worker has a public IP and its security group permits TCP 30081 from your IP only. Private workers require a tunnel. Change nodePort if already allocated.

## Exercises
1. Inspect application tree, deployment, service, pod events and logs (`kubectl logs -n gitops-lab deployment/gitops-web`).
2. Change replicas from 2 to 3 in manifests/02-deployment.yaml, commit and push, refresh Argo CD and manually sync. Check rollout and pods.
3. Enable automated sync in Argo CD. Change Release v1 to Release v2 in the ConfigMap, commit and push. Wait for reconciliation and mounted ConfigMap propagation (can take a few minutes); refresh browser. No subPath is used.
4. Enable self-heal in addition to auto-sync. Run `kubectl scale deployment gitops-web -n gitops-lab --replicas=1`. Observe it return to Git's replica count. Deleting a pod tests ReplicaSet recovery, not Argo CD self-healing.
5. Create a disposable ConfigMap in manifests/04-prune-demo.yaml with apiVersion v1, kind ConfigMap, metadata name prune-demo and namespace gitops-lab, and data test: "true". Commit/push, sync and verify. Enable auto-prune, delete that file in Git, commit/push and verify the ConfigMap disappears. Do not remove the namespace or core resources for this exercise.
6. Revert the release-change commit using `git revert COMMIT_SHA` and `git push`. Verify the previous website version returns. Prefer Git revert over dashboard rollback with auto-sync enabled.
7. Observe actual CPU/memory with `kubectl top pods -n gitops-lab` and `kubectl top nodes` (requires functioning Metrics Server). The website is static, not a live monitoring dashboard.

## Troubleshooting
`kubectl get pods -n gitops-lab -o wide`, `kubectl describe pods -n gitops-lab`, `kubectl get events -n gitops-lab --sort-by=.lastTimestamp`. Check image pull, scheduling, readiness and service endpoints. Synced does not guarantee website reachability. Check Argo CD destination namespace and project permissions if namespace is missing. If NodePort is unavailable, use port-forward. Avoid exposing Argo CD or NodePort to the entire internet.

## Cleanup
Delete the gitops-web application in Argo CD using cascading deletion, then check `kubectl get ns gitops-lab`. If still present, delete the namespace only if it contains no other workloads: `kubectl delete namespace gitops-lab`. For a disposable kOps cluster verify cluster name/state store before deleting it and check AWS resources afterward.

## Portfolio evidence
Capture synced/healthy application, running pods, website v1/v2, Git commit history and self-healing before/after. Document actual results, not unperformed exercises.
