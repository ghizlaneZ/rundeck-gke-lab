# Plan du lab : Rundeck Community sur GKE, 100 % Infrastructure as Code

## Objectifs
1. Maîtriser Kubernetes de bout en bout, déploiement et administration (Helm, RBAC, sécurité, opérations).
2. Avoir un projet public sur GitHub, présentable en entretien.
3. Réviser la certification Google Cloud Professional Cloud Architect.

> Projet personnel : tout est écrit de zéro, avec des noms génériques. Aucun code ni nom d'un client.

## Répartition des outils
| Couche | Outil | Rôle |
|---|---|---|
| Infrastructure GCP | Terraform | VPC, GKE, base de données, GCS, IAM. État dans un bucket GCS. |
| Application | Manifests YAML, puis chart Helm | Deployment (replicas 1, Recreate), Service, Secret, ConfigMap |
| Déploiement | Ansible | Se connecte au cluster avec le kubeconfig, crée le namespace et les secrets, lance `helm upgrade`, vérifie le rollout |
| Automatisation | GitHub Actions | fmt/validate/plan, apply avec validation, déploiement. Authentification par Workload Identity Federation (sans clé) |

Chaîne complète : Terraform crée le cluster, Ansible s'y connecte, Helm installe, Kubernetes crée les pods.

## Architecture cible
- Un projet GCP dédié, avec une alerte de budget.
- VPC et sous-réseau avec plages secondaires (pods et services).
- Cluster GKE zonal, petit node pool.
- PostgreSQL dans le cluster d'abord (coût réduit), puis Cloud SQL en IP privée.
- Bucket GCS pour les logs d'exécution Rundeck.
- Comptes de service et Workload Identity (aucune clé JSON).
- Rundeck Community en 1 seule instance (le mode cluster n'existe qu'en Enterprise).

## Étapes

### Étape 0 : Préparation
- Configuration gcloud dédiée au lab (`rundeck-lab`), compte personnel.
- Projet GCP dédié et facturation rattachée.
- Alerte de budget.
- Bucket GCS pour l'état Terraform (versioning activé).
- Dépôt GitHub et `.gitignore` (pas de `*.tfstate`, `*.tfvars`, clés ni kubeconfig).

### Étape 1 : Terraform
1. Réseau (VPC, sous-réseau, plages secondaires).
2. Cluster GKE zonal et node pool.
3. Base de données et bucket de logs.
4. IAM : comptes de service et Workload Identity.

### Étape 2 : Déployer Rundeck
1. Manifests YAML écrits à la main, `kubectl apply`, test avec `kubectl port-forward`.
2. Transformation en chart Helm (templates, values).
3. Playbook Ansible qui déploie le chart.

### Étape 3 : Administration, sécurité et exploitation
- RBAC (droits minimaux), NetworkPolicy, quotas et LimitRange.
- Probes readiness et liveness, PodDisruptionBudget, Pod Security Standards.
- Mise à jour du cluster et des nœuds, drain et cordon.
- Ingress avec TLS, secrets dans Secret Manager, logs dans GCS via Workload Identity.
- Supervision : Prometheus et Grafana.
- Test de panne : suppression d'un pod, puis d'un nœud.
- Passage de PostgreSQL en cluster vers Cloud SQL en IP privée.

### Étape 4 : Pipeline et documentation
- GitHub Actions : `terraform fmt`, `validate` et `plan` sur les pull requests.
- `apply` avec validation manuelle, puis playbook Ansible.
- Authentification par Workload Identity Federation.
- README final : schéma d'architecture, choix, limites (1 instance), comparaison avec Rundeck Enterprise en actif-actif.

## Règles de travail
- Une étape à la fois, avec explication de chaque fichier et de chaque commande.
- Aucune commande qui crée, modifie ou supprime des ressources sans validation explicite.
- Coûts maîtrisés : petites machines, cluster zonal, `terraform destroy` à la fin de chaque session.
- Aucun secret, aucune clé et aucun `.tfstate` dans Git.
- À la fin de chaque étape : 2 ou 3 questions d'entretien, une section « Ce que j'ai appris » dans le README, et le lien avec la Professional Cloud Architect.
