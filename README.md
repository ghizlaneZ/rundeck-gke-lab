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

_Sections ajoutées à la fin de chaque étape._
