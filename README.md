# TP GitOps avec ArgoCD

Travaux Pratiques : Introduction au GitOps — Source of Truth, Drift Detection et Self-Healing.

## Concepts clés

| Concept | Description |
|---------|-------------|
| **Source of Truth** | Le dépôt GitHub (`manifests/`) est la seule source fiable. Tout changement d'infrastructure doit passer par Git. |
| **Drift Detection** | ArgoCD compare en continu l'état du cluster avec Git. Si une modification manuelle est faite, l'état devient **OutOfSync**. |
| **Self-Healing** | Quand activé, ArgoCD corrige automatiquement toute dérive en réappliquant la configuration définie dans Git. |

## Checklist du TP

### 1. Installation d'ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 2. Accès à la console
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
- **URL :** https://localhost:8080
- **User :** admin
- **Password :** `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d`

### 3. Créer le dépôt GitHub
- Créez un dépôt public `tp-gitops-config`
- Push le contenu de `manifests/` à la racine (les fichiers de ce dossier sont déjà prêts dans ce projet)

### 4. Créer l'application ArgoCD (interface)
- **Application Name :** my-first-gitops-app
- **Path :** manifests
- **Cluster URL :** https://kubernetes.default.svc
- **Namespace :** default
- Cliquez sur **SYNC** pour le premier déploiement

### 5. Exercice 1 — Mise à jour d'infrastructure
1. Sur GitHub : changez `replicas: 2` → `replicas: 4` dans `app-deployment.yaml`
2. ArgoCD détecte le changement : état **OutOfSync** (Git ≠ Cluster)
3. Cliquez sur **SYNC** pour appliquer

### 6. Exercice 2 — Drift et Self-Healing
1. Dérive : `kubectl scale deployment web-app --replicas=1`
2. ArgoCD affiche **OutOfSync** (1 pod au lieu de 4)
3. **APP DETAILS** → **SYNC POLICY** → activez **SELF HEAL**
4. ArgoCD remet automatiquement le cluster à 4 replicas selon Git
