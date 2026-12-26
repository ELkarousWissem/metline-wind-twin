# Métline Twin — prototype de supervision

![Aperçu du dashboard](dashboard-preview.png)

Ouvrir `index.html` dans un navigateur, ou lancer `python -m http.server 8765` dans ce dossier puis ouvrir `http://localhost:8765/`.

## Fonctionnalités

- Simulation en temps réel du vent, du rotor, de la puissance, de l'énergie et de la température.
- Vues du site et de la chaîne fonctionnelle dans la nacelle.
- Réglage du vent, du diamètre du rotor, de la densité de l'air et du pas des pales.
- Scénarios de rafales, déséquilibre de pale et échauffement de la génératrice.
- Courbe temporelle et courbe de puissance, événements, relevés de mesures et export CSV.

## Hypothèses du modèle actuel

Les paramètres sont illustratifs : rotor de 80 m de diamètre, puissance nominale de 2 MW, démarrage à 3 m/s et arrêt à 25 m/s. La puissance du vent suit `P = ½ ρ A v³`. Un coefficient de puissance simplifié et des rendements mécaniques et électriques donnent la puissance délivrée, plafonnée à 2 MW. Les défauts sont injectés artificiellement. Une seconde simulée correspond à une seconde réelle dans l'interface.

Ce prototype ne constitue pas encore un jumeau numérique validé d'une éolienne précise du parc de Métline. L'étape suivante est d'identifier la machine réelle, de remplacer les paramètres supposés par sa fiche constructeur, puis de comparer la courbe de puissance et les séries temporelles aux données historiques disponibles.

L'interface d'expérimentation est inspirée des principes pédagogiques présentés par [Simulate2Learn](https://simulate2learn.com/sims/eolien/?lang=en) ; le code et l'interface sont propres à ce prototype.
