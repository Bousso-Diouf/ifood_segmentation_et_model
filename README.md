# Cas iFood CRM : segmentation clients et modèle prédictif

## Objectif
iFood a testé une campagne marketing pilote auprès de 2 240 clients, et elle a perdu de l'argent (profit de −3 046). Ce projet cherche à comprendre qui accepte l'offre, à segmenter la clientèle et à construire un modèle qui cible les bons clients pour la prochaine campagne.

## Aperçu
![Dashboard](dashboard_exploration.png)

## Outils utilisés
- **Power Query** : nettoyage et préparation des données
- **DAX** : colonnes calculées (tranches, segments) et mesures de profit
- **Python (pandas, scikit-learn)** : régression logistique, exécutée dans Power Query
- **Power BI** : visuels et rapport final

## Données
Fichier `ml_project1_data.csv` : 2 240 clients, 29 colonnes (profil, dépenses par produit, canaux d'achat, historique des campagnes, réponse à la dernière campagne).

## Démarche
1. **Nettoyage** : valeurs vides et aberrantes remplacées par la médiane (aucun client supprimé), situations familiales regroupées.
2. **Exploration** : taux d'acceptation global de 14,9 %. Les acceptants dépensent presque 2 fois plus (926 contre 498). Le signal le plus fort est le nombre de campagnes déjà acceptées.
3. **Segmentation** : 4 segments par règles (Premium, Moyens, Petits sans enfant, Petits avec enfants). Les clients Premium représentent 24 % de la base et répondent environ 3 fois plus que les autres (30,8 %).
4. **Modèle** : régression logistique avec validation croisée en 5 parts (AUC de 0,895). Seuil de contact de 27,3 %, calculé à partir du coût (3) et du gain (11).

## Résultats
| Stratégie | Profit |
| --- | --- |
| Contacter tout le monde (pilote) | −3 046 |
| Contacter seulement les clients à plus de 27,3 % de probabilité | **+1 189** |

Avec le modèle, on contacte 381 clients sur 2 240 (environ 17 %), dont 55,6 % acceptent, et on capte environ 63 % de tous les acceptants.

## Recommandations
- Ne pas contacter toute la base.
- Cibler en priorité les clients dont la probabilité d'accepter dépasse 27 %, ou à défaut le segment Premium.
- Prioriser les clients ayant déjà accepté une campagne, aux revenus élevés et aux achats récents.
- Mesurer le profit réel de la prochaine campagne pour ajuster le seuil.

## Limites
Résultats basés sur un seul pilote de 2 240 clients ; seuils des segments choisis à la main ; les liens observés ne prouvent pas de causalité.

## Fichiers
- ifood_projet_xarala : rapport Power BI
- `dashboard.png` : capture du dashboard
- `Rapport_iFood_CRM.docx` : rapport détaillé
