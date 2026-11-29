# FF4N — Gestion de feature flags

FF4N est un projet d’équipe qui permet aux applications Spring Boot d’activer des fonctionnalités à l’exécution, sans redéploiement. Une console React permet aux équipes de gérer les fonctionnalités et leurs règles d’activation par domaine.

## Fonctionnement

Une application Java intègre la bibliothèque Spring Boot via Maven et fournit le contexte nécessaire à l’évaluation d’une fonctionnalité. Les règles peuvent s’appuyer sur l’environnement, le rôle, le segment utilisateur, une date ou un pourcentage de déploiement. Le module conserve sa configuration dans PostgreSQL et expose une API REST utilisée par la console d’administration.

## Mes contributions

- **Activation par environnement.** J’ai relié le formulaire React au contexte fourni par le backend afin de permettre la configuration de règles par environnement.
- **Intégration de l’API.** J’ai rendu le préfixe des routes REST configurable côté Spring Boot et adapté le client React pour utiliser ce préfixe.
- **Interface bilingue.** J’ai ajouté le passage du français à l’anglais dans la console et traduit les écrans de gestion et le tableau de bord avec i18next.
- **Maintenance de la console.** J’ai corrigé la mise à jour des domaines et amélioré les formulaires de stratégie ainsi que l’écran de détail des fonctionnalités.
- **Documentation technique.** J’ai documenté les stratégies d’activation dans le guide AsciiDoc et ajouté des commentaires Javadoc au backend.
