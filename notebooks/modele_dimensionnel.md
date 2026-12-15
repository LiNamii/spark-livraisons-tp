# Modele dimensionnel - exercice livraisons

## Modèle en étoile étendu (constellation)

Les tables de faits partagent les dimensions conformes `dim_date` et `dim_client`. Le grain de chaque fait est fixé à une seule ligne par événement ou objet mesuré ; les identifiants de commande restent des dimensions dégénérées dans les faits.

| Table de faits | Grain et mesures principales | Analyses couvertes |
|---|---|---|
| `fact_ligne_commande` | Une ligne produit d'une commande ; quantité, montant, poids | Ventes par mois, panier calculé par commande, produits, clients et catégories (7, 9.7-9.8) |
| `fact_commande` | Une commande ; montant, poids, nombre de lignes, tentatives, échecs, délai en jours, issue | Paniers, délais, issues et taux d'échec (7-8) |
| `fact_periode_livraison` | Une période à pied par livreur, jour et numéro ; durée, distance jusqu'au point suivant, position, type | Livraisons, pauses, retours entrepôt, distances et productivité (5-6) |
| `fact_tentative` | Un événement `livree` ou `echec` ; indicateurs signé/échec et durée depuis la tentative précédente | Rattachement des signatures, motifs et taux d'échec par client ou livreur (5, 8) |

`dim_client` porte le client et sa position moyenne ; dans le flocon, `dim_client` référence `dim_commune`. `dim_produit` porte catégorie et sous-catégorie ; `dim_livreur`, `dim_vehicule` et `dim_entrepot` décrivent les acteurs et lieux. `dim_date` contient jour, mois, année, jour de semaine et heure. Dans `fact_commande`, les deux clés de date (`date_commande_key`, `date_livraison_key`) pointent vers `dim_date` pour mesurer les délais.

```mermaid
classDiagram
 direction LR
 class dim_date { +date_key PK +date +mois +annee +jour_semaine +heure }
 class dim_client { +client_key PK +client_id +lon +lat +commune_key FK +segment }
 class dim_commune { +commune_key PK +commune +code_postal }
 class dim_produit { +produit_key PK +produit_id +nom +categorie +sous_categorie }
 class dim_livreur { +livreur_key PK +livreur_id }
 class dim_vehicule { +vehicule_key PK +vehicule_id }
 class dim_entrepot { +entrepot_key PK +entrepot_id +lon +lat }
 class fact_ligne_commande { +date_key FK +client_key FK +produit_key FK +commande_id DD +quantite +montant +poids_kg }
 class fact_commande { +date_commande_key FK +date_livraison_key FK +client_key FK +commande_id DD +montant +nb_tentatives +nb_echecs +issue }
 class fact_periode_livraison { +date_key FK +livreur_key FK +vehicule_key FK +entrepot_key FK +livraison_id DD +duree_min +distance_km +type }
 class fact_tentative { +date_tentative_key FK +date_commande_key FK +client_key FK +livreur_key FK +livraison_id DD +commande_id DD +signature +echec +duree_ev_min }
 dim_date "1" --> "0..*" fact_ligne_commande : date_key
 dim_client "1" --> "0..*" fact_ligne_commande : client_key
 dim_produit "1" --> "0..*" fact_ligne_commande : produit_key
 dim_date "1" --> "0..*" fact_commande : dates commande/livraison
 dim_client "1" --> "0..*" fact_commande : client_key
 dim_date "1" --> "0..*" fact_periode_livraison : date_key

 dim_livreur "1" --> "0..*" fact_periode_livraison : livreur_key
 dim_vehicule "1" --> "0..*" fact_periode_livraison : vehicule_key
 dim_entrepot "1" --> "0..*" fact_periode_livraison : entrepot_key
 dim_date "1" --> "0..*" fact_tentative : dates commande/tentative
 dim_client "1" --> "0..*" fact_tentative : client_key
 dim_livreur "1" --> "0..*" fact_tentative : livreur_key
 dim_commune "1" --> "0..*" dim_client : commune_key
```

`PK` indique la clé primaire, `FK` une clé étrangère et `DD` une dimension dégénérée (identifiant gardé directement dans le fait). Le séparateur commun `dim_date` permet les regroupements temporels ; les faits restent séparés pour ne pas additionner des mesures de grains différents.
