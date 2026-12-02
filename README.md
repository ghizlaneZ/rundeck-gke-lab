# Rundeck Community sur GKE, 100 % Infrastructure as Code

Lab personnel : déployer Rundeck Community sur Google Kubernetes Engine avec Terraform, Helm, Ansible et GitHub Actions.

> Projet personnel, écrit de zéro. Aucun code ni nom d'un client.

## Objectifs

1. Maîtriser Kubernetes de bout en bout (déploiement et administration).
2. Avoir un projet public présentable en entretien.
3. Réviser la certification Google Cloud Professional Cloud Architect.

## Outils

| Couche | Outil |
|---|---|
| Infrastructure GCP | Terraform |
| Application | Manifests YAML, puis chart Helm |
| Déploiement | Ansible |
| Automatisation | GitHub Actions (Workload Identity Federation, sans clé) |

## Avancement

- [ ] Étape 0 : préparation (compte, projet, budget, état Terraform, dépôt)
- [ ] Étape 1 : Terraform (réseau, GKE, base, stockage, IAM)
- [ ] Étape 2 : Rundeck (manifests, Helm, Ansible)
- [ ] Étape 3 : administration, Ingress/TLS, Secret Manager, supervision, test de panne
- [ ] Étape 4 : pipeline GitHub Actions et README final

Le plan détaillé est dans [docs/PLAN.md](docs/PLAN.md).

## Sécurité

Aucun secret, aucune clé et aucun fichier `.tfstate` dans ce dépôt. L'état Terraform est stocké dans un bucket GCS privé.

## Ce que j'ai appris

### Étape 0 : préparation (partie déjà réalisée)

**Séparer les identités et les projets.** Un compte et un projet GCP dédiés au lab, avec un profil `gcloud` à part (`gcloud config configurations create`). On limite ainsi les risques sur le budget et sur l'IAM, et le projet se supprime d'un coup à la fin.

**Une alerte de budget ne plafonne pas la dépense.** Elle prévient par e-mail, rien de plus. Pour un vrai plafond, on automatise une réaction : l'alerte publie un message Pub/Sub, une Cloud Function le reçoit et détache la facturation du projet, ce qui arrête les services payants. La vraie protection reste la discipline : `terraform destroy` à la fin de chaque session.

**Le `.gitignore` protège avant le commit, pas après.** Il empêche d'ajouter un fichier qui n'est pas encore suivi. Un secret déjà commité reste dans tout l'historique, et un dépôt public est scanné en permanence. En cas de fuite d'un `.tfstate` :
1. considérer son contenu comme compromis et changer les secrets ;
2. réécrire l'historique avec `git filter-repo` (ou BFG), puis `git push --force` ;
3. déplacer l'état dans un bucket GCS privé.

**Prévenir plutôt que réparer.** Le `.gitignore` est en place dès le premier commit. Les secrets iront dans Secret Manager (service GCP natif), pas dans le code. À ne pas confondre avec HashiCorp Vault (un coffre à secrets) et Ansible Vault (chiffrement de fichiers).

**Authentification Git.** GitHub n'accepte plus le mot de passe du compte en HTTPS : on utilise un jeton fine-grained, limité à un seul dépôt, avec la permission *Contents* en lecture et écriture, et une expiration courte. Un jeton est un secret : on ne le colle jamais dans un chat, un fichier ou une capture d'écran.

**Lien avec la Professional Cloud Architect.** Gestion des coûts (budgets, alertes, automatisation), hiérarchie des ressources (projets, comptes de facturation), moindre privilège et gestion des secrets.

_Les sections suivantes seront ajoutées à la fin de chaque étape._
