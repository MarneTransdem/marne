# Paris 19 — audit du 8 décembre 2026

## Performances et diagnostic Google
Search Console Web, 9 novembre–6 décembre : 153 impressions, 0 clic, position moyenne 42,9. Requêtes locales publiées : déménageur paris 19, 17 impressions/0 clic/69,2 ; déménagement paris 19, 13/0/42,9. Sur 7 septembre–6 décembre : 181/0/43,8 ; mêmes requêtes à 23/0/67,7 et 21/0/41,7. Les autres impressions comprennent des recherches sur d’autres arrondissements et l’international ; elles ne justifient pas d’ajouter des prestations non proposées. Faibles effectifs, aucune progression attribuable à ces changements à ce stade.
Page indexée, dernier crawl 20 novembre 2026 à 01:10:07 (smartphone), récupération réussie, exploration et indexation autorisées. Sitemap reconnu, origine secteurs-desservis. Google choisit l’URL inspectée mais ne relève aucune canonique déclarée dans cette ancienne copie.
HTML exploré consulté : environ 1 504 caractères, titre vide, aucun H1, root vide malgré data-ssr=true. Ce constat concerne la copie du 20 novembre ; il ne suffit pas à établir la cause ni la persistance du défaut.
Test en direct avant modification, 8 décembre vers 10:42 : page indexable, HTML complet d’environ 72 655 caractères, H1 unique, titre local et canonique absolue www correcte. Le calculateur est présent, le lien ancré du comparatif absent. Le rendu actuel est donc fonctionnel avant cet audit ; aucun changement du mécanisme de rendu ou des canoniques n’a été ajouté sur la seule base de l’ancienne copie.

## Sources municipales
- https://mairie19.paris.fr/pages/comment-stationner-pendant-un-demenagement-dans-le-19e-25711 (mise à jour 6 décembre 2023).
- https://www.paris.fr/pages/faq-demenagements-4404 (mise à jour 3 décembre 2026).
Sources officielles lues le 8 décembre : AOT notamment pour monte-meuble, plus de six heures au même emplacement et hors bande payante ; demande au moins 15 jours avant ; deux demandes pour deux adresses parisiennes ; aucune place réservée par l’AOT. Pas de formulaire soumis ni de tarif ajouté.

## Corrections et impact attendu
Métadonnées déjà locales et conformes (titre 55 caractères, description 152), conservées. Héros recentré sur logement et bureaux. Remplacement de l’intervention quotidienne et de la réactivité non vérifiées par la préparation concrète des accès, sans déduire une contrainte du seul quartier. Inventaire lié au calculateur et au comparatif ancré, responsabilités Économique/Standard/Luxe clarifiées ; déconnexion et reconnexion des appareils et fluides côté client. Monte-meuble soumis à étude et autorisation. Paragraphe municipal sourcé, démarches administratives prises en charge au départ et à l’arrivée, frais et signalisation au devis. FAQ alignées et visite éventuelle à convenir plutôt que modalités promises.
Maillage contextuel vers Bureaux, Monte-meuble, Calculateur, Formules et formulaire de devis ancré. Lien Les Lilas conservé ; retours Pantin et Paris 20 ajoutés selon le trajet. Lien entrant contextuel depuis Pantin déjà présent, navigation Secteurs et liens voisins existants conservés, sans modifier les pages sources récemment retravaillées. Aucun service international ajouté pour capter des impressions hors offre.
Impact attendu : contenu plus utile pour les requêtes locales transactionnelles et préparation du devis, sans promesse de classement. Une nouvelle exploration devra permettre à Google de remplacer son ancienne copie ; le test en direct n’est pas une preuve de mise à jour de l’index.

## Validation
TypeScript, audit:site, build, audit des 161 HTML et des 126 fragments réussis. HTML généré complet, H1 unique, canonique absolue correcte, nouvelles responsabilités et procédure municipale présentes. Les huit liens contextuels, pages cibles et ancres sont valides. Lien entrant depuis Pantin conservé et vérifié. public/sitemap.xml et src/constants/sectorMetadata.json étaient modifiés avant cette intervention et restent exclus du commit.
