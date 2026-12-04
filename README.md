# Vast.ai avis : le GPU le moins cher du marché tient-il ses promesses ? Prix réels, frais cachés et comment trier les hôtes (tableau des tarifs)

Vast.ai affiche **3,8/5 sur Trustpilot** (263 avis, relevé du 7 novembre 2026) et des tarifs GPU parmi les plus bas du marché : le 3 décembre 2026 à 16h20 UTC, une RTX 4090 s'y louait à partir de **0,28 $/h**, pour une médiane de 0,47 $/h. La note moyenne masque deux réalités qui décident de votre facture : la qualité dépend de l'hôte que vous sélectionnez, et certains coûts (stockage d'une instance arrêtée, bande passante) n'apparaissent pas dans le prix horaire affiché.

Un troisième point à connaître avant de créer un compte : **il n'existe ni abonnement ni formule mensuelle**. Vous rechargez un solde, 5 $ minimum, et la facturation se fait à la seconde, sans heure minimum ni arrondi.

> **En bref**
> - **Pour qui** : fine-tuning avec checkpoints réguliers, inférence par lots, benchmarks, génération d'images ou de vidéo, essais avant d'acheter une carte.
> - **Prix d'entrée** : 5 $ de crédit, aucun engagement.
> - **Les trois réflexes qui évitent la plupart des mauvaises surprises** : filtrer sur les hôtes vérifiés, exiger une fiabilité ≥ 99 % pour tout job de plus d'une heure, et vérifier le prix du To de bande passante avant de télécharger un modèle.
>
> 👉 [Voir les offres GPU disponibles en ce moment](https://cloud.vast.ai/?ref_id=893641)

## Vast.ai propose-t-il des forfaits ou un abonnement ?

Non. Vast.ai ne vend ni mensuel, ni annuel, ni « pack » de GPU. Vous créditez un compte (carte bancaire via Stripe, crypto via BitPay ou Crypto.com) et chaque seconde d'utilisation est déduite du solde. La documentation officielle le formule ainsi : « No minimum hours, no rounding up ».

À la place d'une grille de forfaits, voici donc ce que coûtent réellement les cartes les plus demandées. Prix en dollars US par GPU et par heure, carte seule, hors stockage et hors bande passante.

| GPU | Prix plancher | Prix médian | Relevé | Voir les offres |
| --- | --- | --- | --- | --- |
| RTX 4090 (24 Go) | 0,28 $/h | 0,47 $/h | 3 déc. 2026, 16h20 UTC | [Comparer les RTX 4090](https://cloud.vast.ai/?ref_id=893641) |
| RTX 5090 (32 Go) | 0,39 $/h | 0,67 $/h | 3 déc. 2026, 16h20 UTC | [Comparer les RTX 5090](https://cloud.vast.ai/?ref_id=893641) |
| H100 SXM (80 Go) | 1,73 $/h | 3,03 $/h | 3 déc. 2026, 16h20 UTC | [Comparer les H100 SXM](https://cloud.vast.ai/?ref_id=893641) |
| RTX 3090 (24 Go) | 0,11 $/h | 0,19 $/h | 2 oct. 2026, relevé tiers plus ancien | [Comparer les RTX 3090](https://cloud.vast.ai/?ref_id=893641) |
| A100 SXM4 80 Go | 0,31 $/h | 0,99 $/h | 2 oct. 2026, relevé tiers plus ancien | [Comparer les A100](https://cloud.vast.ai/?ref_id=893641) |

« Plancher » désigne l'offre la moins chère affichée à cet instant, annonces vides ou cassées exclues ; « médian » correspond à la médiane des offres actives. Les deux dernières lignes proviennent d'un relevé plus ancien : revérifiez-les dans la liste en direct avant de budgéter.

Ces chiffres bougent vite, et c'est une caractéristique du produit autant qu'un avertissement. Le 7 novembre 2026, un suivi tiers plaçait la RTX 4090 la moins chère à 0,36 $/h et la H100 SXM à 2,27 $/h. Le 18 novembre, sur 190 offres de RTX 4090, le plancher était retombé à 0,28 $ pour une médiane identique à 0,47 $. Un même modèle peut donc varier du simple au double selon l'heure et selon l'hôte. Sur l'ensemble du catalogue, 52 des 70 modèles suivis par ComputePrices étaient sous la médiane du marché le 7 novembre ; les cartes les plus récentes (H200, B200) se situent à ce niveau ou au-dessus.

## On-demand, interruptible, réservé : trois façons de louer la même carte

La même RTX 4090 ne coûte pas le même prix selon le mode de location choisi, et c'est là que se joue l'essentiel des économies.

**On-demand** : prix fixe, ressources garanties, priorité haute. C'est le mode à prendre quand le job ne peut pas s'interrompre.

**Interruptible** : vous placez une enchère, souvent 50 % ou plus sous le tarif on-demand. En contrepartie, une enchère supérieure ou un locataire on-demand peut arrêter votre instance, ce qui tue les processus en cours. Vast.ai le dit sans détour dans sa documentation : ces instances « can be stopped by higher bids ». À réserver aux jobs qui sauvegardent leur état.

**Réservé** : vous prépayez une instance pour plusieurs semaines ou plusieurs mois, avec jusqu'à 50 % de remise. Le prépaiement est lié à cette instance précise.

La facturation à la seconde change le calcul pour les petits travaux : un test de 12 minutes est facturé 12 minutes, pas une heure. C'est ce qui rend Vast.ai intéressant pour les essais répétés, et c'est aussi ce qui rend la dérive de facture plus difficile à voir venir.

## Ce qui fait grimper la facture (et que le prix horaire ne montre pas)

C'est le point sur lequel les avis négatifs se rejoignent le plus souvent, et celui que les comparatifs de prix passent sous silence. Quatre mécanismes suffisent à transformer une heure à 0,47 $ en mauvaise surprise.

**Le stockage continue quand l'instance est arrêtée.** La documentation officielle est explicite : « You are still charged storage costs for stopped instances. » Arrêter une machine libère le GPU mais pas le disque. Il faut détruire l'instance pour que la facture de stockage s'arrête. Un utilisateur qui « range » sa machine en fin de semaine et la reprend le lundi paie le disque tout le week-end.

**La bande passante est fixée par chaque hôte, facturée à l'octet.** Sur un échantillon de 347 offres RTX 3090, 4090 et 5090 relevé le 18 novembre 2026, le prix médian était de 3,91 $/To en téléchargement et 4,04 $/To en envoi. Mais une offre sur dix facturait **39,06 $/To ou plus** en téléchargement, la plus chère à 52,08 $, et 2,6 % seulement offraient l'envoi gratuit. Un relevé plus large, 512 offres le 3 novembre, donnait la même image : une majorité d'hôtes raisonnables, quelques-uns à 32,67 $ ou 40,96 $/To. Concrètement, télécharger 100 Go de modèles vidéo chez un hôte à 40 $/To coûte 4 $ avant même le premier rendu.

**La taille du disque est figée à la création.** Vous ne pouvez pas l'augmenter en cours de route : sous-dimensionner oblige à recréer l'instance et à tout retélécharger, donc à repayer de la bande passante.

**Le crédit consommé n'est pas remboursable.** Le crédit non utilisé est généralement récupérable via le support, mais ce qui a été dépensé ne revient pas. Et quand le solde tombe à zéro, les instances s'arrêtent : avec une carte enregistrée, elle est débitée et vos données restent ; sans carte enregistrée, instances et données finissent par être supprimées.

👉 [Créer un compte et vérifier le prix du To avant de louer](https://cloud.vast.ai/?ref_id=893641)

## Comment filtrer les hôtes médiocres avant de louer

Vast.ai est un marché : n'importe quel particulier ou datacenter peut y louer ses machines. La qualité des offres n'est donc pas homogène, et l'interface donne heureusement de quoi trier.

**Deux niveaux de confiance.** Le *Secure Cloud* regroupe des datacenters « vetted » selon Vast.ai, présentés comme conformes aux standards ISO 27001 et Tier 3/4. Les *verified hosts* sont des machines qui « have passed our internal tests » ; les machines non vérifiées sont masquées par défaut et correspondent souvent à des serveurs neufs jamais testés.

**Le score de fiabilité est votre meilleur filtre.** Vast.ai le décrit comme « a measure of the machine's historical uptime and health ». Toute nouvelle machine démarre à **60 %**, ce qui signifie qu'une offre à 60 % n'a presque pas d'historique. Pour un job de plus d'une heure, filtrez à 99 % ou mieux.

**Le filtre Secure Cloud réduit fortement le choix.** Sur les 347 offres RTX 3090/4090/5090 relevées le 18 novembre 2026, **11,8 % seulement** venaient d'hôtes de datacenter. Filtrer dessus écarte donc neuf offres sur dix et fait généralement monter le prix. Certains modèles n'y sont d'ailleurs pas disponibles du tout, ce qui a été reproché dans un avis Trustpilot de 2026 : l'utilisateur voulait une RTX PRO 6000 et ne la trouvait pas dans le Secure Cloud.

**Côté sécurité**, les locataires sont isolés dans des conteneurs Docker non privilégiés et n'accèdent qu'à leurs propres données, selon la FAQ sécurité de Vast.ai. La même page précise que les datacenters Tier 4 ont des mesures physiques et opérationnelles étendues, tandis que « individual hosts may have less formal security measures ». La certification SOC 2 Type 2 annoncée par la société porte sur les contrôles de Vast.ai, pas sur chaque hôte pris isolément. Sur ISO 27001, les deux pages officielles ne disent pas exactement la même chose : la page conformité présente la certification comme encouragée mais non obligatoire pour les partenaires Secure Cloud, la FAQ la liste comme acquise. Vérifiez vous-même avant de confier des données réglementées, et considérez un hôte hors Secure Cloud comme non fiable par défaut.

**Un dernier piège : l'interruptible.** Une instance interruptible peut être arrêtée par une enchère supérieure, y compris pendant un entraînement. Sur un job de plusieurs heures sans checkpoint, l'économie de 50 % peut coûter bien plus cher que le tarif on-demand.

## Ce que disent vraiment les avis : support réactif, instances qui tombent

La distribution des notes est polarisée : 77 % de cinq étoiles et 16 % d'une étoile sur les 263 avis relevés le 7 novembre 2026. La page française de Trustpilot affiche 3,8 et 266 avis, dont 92 sur les douze derniers mois (relevé du 9 novembre 2026). Autrement dit, les mêmes causes produisent des expériences opposées selon l'hôte tombé sur le tirage.

**Ce qui revient en positif.** Le support, d'abord. Un utilisateur, Oscar Laird, l'a formulé ainsi sur Trustpilot : « Un support extrêmement réactif et utile. Ça m'a surpris pour une plateforme de location GPU aussi bon marché. » Un autre remercie nommément une personne du support pour avoir suivi jusqu'au bout la résolution d'un incident de cluster. Le prix bas revient aussi régulièrement, avec une nuance : plusieurs avis quatre étoiles acceptent les coupures à condition de sauvegarder souvent. Henning N. écrivait en décembre 2025 : « Parfois mes instances s'arrêtent, mais on peut compenser avec des checkpoints agressifs. »

**Ce qui revient en négatif.** Les instances qui s'arrêtent sans prévenir, d'abord. Çetin, en octobre 2026 : « Les instances tombaient en panne au hasard au milieu de mon travail, sans avertissement ni explication, et j'ai perdu des heures de résultats non sauvegardés. » La bande passante annoncée ensuite : un utilisateur dit avoir loué une machine « verified » de 4 × RTX PRO 6000 annoncée à 2010 Mbps en téléchargement, mesurée à environ 1 Mo/s, soit 8 Go récupérés en une heure sur un modèle de 203 Go ; il précise que l'hôte a perdu son statut vérifié peu après son signalement. Un avis français du 11 août 2026 donne le même écart : 67,9 kB/s constatés pour 1437,0 Mbps annoncés. Le support répond dans ces cas que la bande passante est partagée et non garantie, ce qui n'apparaît qu'au survol du prix.

Deux cas plus graves sont documentés. Le 12 octobre 2026, un utilisateur rapporte la disparition pure et simple de son volume, avec cette réponse du support : « l'hébergeur n'a pas le droit de voir votre volume ». Et un avis décrit des débits frauduleux sur sa carte : deux prélèvements réussis de 10,10 $ et 101,00 $ (111,10 $ au total), des tentatives à 500 $ refusées, puis un refus de remboursement deux heures après que le support eut écrit avoir « caught and blacklisted the fraudster ».

Du côté des hôtes, des témoignages font état de retraits difficiles en 2026 et de revenus très inférieurs à ce que calcule le simulateur de Vast.ai. Ce sont des retours isolés, pas une tendance établie, mais ils expliquent pourquoi certaines machines disparaissent du catalogue.

## Vast.ai face à RunPod et Lambda : ce que change la différence de prix

Les tarifs de Vast.ai sont des prix de marché, révisés en continu selon l'offre et la demande. RunPod et Lambda publient des grilles fixes. La comparaison n'est donc pas symétrique, et c'est précisément ce qu'il faut retenir.

|  | Vast.ai (marché) | RunPod (tarif publié) | Lambda (tarif publié) |
| --- | --- | --- | --- |
| H100 SXM | 1,73 $ plancher / 3,03 $ médian (3 déc. 2026) | 2,99 $/h | 3,99 $/h, instances 8 GPU |
| RTX 4090 | 0,28 $ plancher / 0,47 $ médian (3 déc. 2026) | 0,89 $/h en Secure Cloud, 0,34 $/h en Community Cloud (18 nov. 2026) | non relevé |

Sur le papier, Vast.ai est souvent devant sur les cartes grand public et les générations précédentes. Encore faut-il comparer ce qui est comparable : le plancher à 0,28 $ correspond à l'offre la moins chère du moment, pas à une machine à 99 % de fiabilité. Une heure à 0,28 $ sur un hôte qui tombe coûte plus cher qu'une heure à 0,47 $ sur un hôte stable, parce que l'heure perdue est payée deux fois.

RunPod convient mieux à qui ne veut pas arbitrer entre hôtes : un tarif, une responsabilité unique, et un Secure Cloud à 0,89 $/h pour la 4090. Lambda vise les équipes qui veulent un fournisseur unique et accountable, avec des instances 8 GPU et un H100 à 3,99 $/h. Vast.ai garde l'avantage si vous acceptez de passer dix minutes à filtrer, et un avantage net sur les jobs courts grâce à la facturation à la seconde.

## Quel choix selon votre situation ?

**Vous voulez juste tester un modèle, faire du LoRA, du batch ou des benchmarks** : prenez l'offre vérifiée la moins chère en on-demand, avec une fiabilité correcte mais sans exigence extrême, et détruisez l'instance dès la fin. Une RTX 4090 à 0,28–0,47 $/h couvre la plupart des modèles d'image et des LLM 30B en quantification 4 bits.

**Vous lancez un run long ou un service qui doit tourner** : filtrez à 99 % de fiabilité minimum, ou passez en Secure Cloud, quitte à payer 30 à 50 % de plus. Ajoutez l'alerte de solde bas ou l'auto-recharge, sinon une coupure de crédit arrête tout.

**Vous manipulez des données clients ou réglementées** : Secure Cloud uniquement, après avoir vérifié vous-même les certifications de l'hôte, ou un cloud géré hors marché.

**Vous ne pouvez pas perdre l'état d'un job** : on-demand sur un hôte à 99 %+, jamais d'interruptible, avec des checkpoints malgré tout.

Deux vérifications avant de cliquer sur « louer » : le prix au To de la bande passante de cet hôte précis (il s'affiche au survol du prix, pas dans la liste), et la taille de disque dont vous aurez besoin, puisqu'elle ne se modifie plus ensuite. Et le jour où vous avez terminé, détruisez l'instance : l'arrêter ne coupe pas la facture de stockage.

👉 [Ouvrir la recherche Vast.ai et filtrer les offres vérifiées](https://cloud.vast.ai/?ref_id=893641)
