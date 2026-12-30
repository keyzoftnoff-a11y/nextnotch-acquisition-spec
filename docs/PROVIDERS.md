# Connexions, sources et licences

Le code de chaque connexion est obligatoire. Les clés seront ajoutées par Monsef. Sans clé, l'outil affiche « Non connecté » et tout le reste marche.

## Pour chaque connexion
- Lis d'abord la documentation officielle et le code public. N'invente ni adresse d'API, ni champ, ni quota. Note la source et la date de lecture.
- Réglages : champs pour les clés, bouton « Tester », état, dernière vérification, limite de dépense, déconnexion. Le test est gratuit, ou demande un accord avant de coûter.
- Jamais de passage automatique à un appel payant. Le coût prévu s'affiche avant, le coût réel après.
- Une connexion testée en simulé ne s'affiche jamais comme « connectée ».

## Liste
| Connexion | Usage | Source |
|---|---|---|
| Registre français | entreprises, NAF 2008 et 2025 | [API Recherche d'entreprises](https://recherche-entreprises.api.gouv.fr/docs/) |
| Treg | recherche et enrichissement, recherche Google selon ses capacités | [dépôt](https://github.com/superdesigndev/treg) · [prix](https://treg.to/pricing) |
| Jev / TypeSafe | classer des faits déjà vérifiés, avec abstention | [TypeSafe](https://typesafe.ai/pricing) · [exemple](https://github.com/tavily-ai/tavily-jev-public) |
| Jev SEO | audit SEO, import du résultat | [dépôt](https://github.com/AgriciDaniel/jev-seo) |
| Recherche Google | adresse du site, position locale, réponses IA | fournisseur documenté, par Treg si possible |
| Monid | tendances Reddit, TikTok, YouTube | [dépôt](https://github.com/monid-ai/monid) |
| FreeAPI | même usage, en relais de Monid | [site](https://freeapi.so/) |
| Meta | mesures du compte Instagram de Monsef, en lecture | [Insights](https://developers.facebook.com/docs/insights/overview) |
| Publicités des concurrents | bibliothèque publicitaire Meta, en lecture | documentation officielle Meta |
| TikTok | mesures du compte, publication après un clic | [documentation](https://developers.tiktok.com/) |
| Gmail | création de brouillons seulement, jamais d'envoi | API Gmail, droit `gmail.compose` |
| Shorts Factory | montage vidéo, suivi du travail et du résultat | [dépôt](https://github.com/gquthier/shorts-factory) |

Si une API ne propose pas une capacité, ou la réserve à certains comptes ou pays, affiche-le et propose le chemin manuel. La bibliothèque publicitaire peut ne pas couvrir toutes les publicités : « aucun résultat » ne veut pas dire « aucune publicité ».

## NAF 2025
Un garage peut être en 45.20A (NAF 2008) ou 95.31G (NAF 2025). Garde le code, sa version, sa source et sa date. Vérifie ce que le filtre de l'API accepte vraiment. Un filtre ignoré ou refusé donne « résultat incomplet », jamais « aucune entreprise ». [Annonce Insee](https://www.insee.fr/fr/information/9053325).

## Tests simulés, avec une seule suite commune à toutes les connexions
Réponse normale ; réseau coupé ; limite atteinte ; réponse mal formée ; réponse partielle ; même demande rejouée ; annulation puis réponse tardive ; clé absente ; clé refusée ; droit insuffisant ; budget à zéro ; deux demandes en même temps sans dépasser le budget ; aucune clé dans les journaux. Ignore un cas seulement s'il n'a pas de sens pour cette connexion, et note pourquoi.

## Licences
- Lis la licence de chaque dépôt, et du dossier utilisé, avant de copier du code. Sans licence claire, ne copie rien.
- Treg : appelle l'outil installé à part, sans copier son code dans l'application.
- Les idées de prospection, d'accueil client et de veille de [gquthier](https://github.com/gquthier) et [hippovlt](https://github.com/hippovlt) peuvent servir de référence. Ne cherche pas d'autres OS à copier.
