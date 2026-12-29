# Tests individuels par fournisseur (256 — exécutés via 1 matrice paramétrée)
Cette liste complète P19. **Ne pas copier-coller 256 tests à la main** : implémenter **un seul harness de test paramétré** qui rejoue les scénarios standards sur la vraie couche adaptateur de chaque fournisseur actif (`portable`). Les fournisseurs hors besoin immédiat (`PC-GADS`, `PC-ADS`, `PC-GRAPH`, `PC-SMTP`, `PC-GA`, `PC-GSC`, `PC-GBP`) sont en `optional-contract` (hors gate `PORTABLE-READY`, ne pas les recoder). Les autres familles, dont `PC-ADLIB`, sont `portable`. Dans toutes les familles, les IDs finissant par `-09` sont `live-conditional` en priorité. La fixture teste le contrat, pas l'accès live. Les tests live restent `NON VÉRIFIÉ` si compte privé/non configuré, pas `PASS`.

## Registry FR
- [ ] PC-REG-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-REG-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-REG-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-REG-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-REG-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-REG-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-REG-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-REG-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-REG-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-REG-13 Aucune dépense par test connexion; changement vers paid interdit.

## Treg
- [ ] PC-TRG-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-TRG-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-TRG-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-TRG-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-TRG-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-TRG-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-TRG-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-TRG-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-TRG-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-TRG-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-TRG-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-TRG-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-TRG-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-TRG-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## Jev TypeSafe
- [ ] PC-JEV-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-JEV-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-JEV-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-JEV-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-JEV-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-JEV-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-JEV-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-JEV-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-JEV-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-JEV-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-JEV-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-JEV-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-JEV-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-JEV-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## Jev SEO
- [ ] PC-JSEO-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-JSEO-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-JSEO-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-JSEO-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-JSEO-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-JSEO-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-JSEO-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-JSEO-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-JSEO-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-JSEO-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-JSEO-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-JSEO-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-JSEO-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-JSEO-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## Search/SERP/AEO provider sélectionné
- [ ] PC-SEARCH-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-SEARCH-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-SEARCH-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-SEARCH-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-SEARCH-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-SEARCH-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-SEARCH-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-SEARCH-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-SEARCH-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-SEARCH-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-SEARCH-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-SEARCH-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-SEARCH-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-SEARCH-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## FreeAPI (interchangeable avec Monid)
- [ ] PC-FREEAPI-01 Inbound fixture canonical (Reddit/TikTok/YouTube) : réponse exacte et source/date, pas de données inventées.
- [ ] PC-FREEAPI-02 Timeout/429/quota : bascule gratuite propre vers/depuis Monid, aucun fallback payant silencieux.
- [ ] PC-FREEAPI-03 Réponse malformed ou partielle : erreur de schema ou champ inconnu, aucun faux verified.
- [ ] PC-FREEAPI-04 Cancel pendant requête et même request ID : résultat tardif ignoré, aucun doublon.
- [ ] PC-FREEAPI-05 Contrat OK avec fixture : UI distingue contrat PASS vs live NON VÉRIFIÉ, aucune dépense par test connexion.

## Monid Reddit
- [ ] PC-MONR-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-MONR-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-MONR-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-MONR-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-MONR-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-MONR-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-MONR-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-MONR-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-MONR-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-MONR-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-MONR-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-MONR-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-MONR-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-MONR-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## Monid TikTok public
- [ ] PC-MONT-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-MONT-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-MONT-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-MONT-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-MONT-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-MONT-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-MONT-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-MONT-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-MONT-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-MONT-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-MONT-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-MONT-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-MONT-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-MONT-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## Monid YouTube public
- [ ] PC-MONY-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-MONY-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-MONY-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-MONY-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-MONY-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-MONY-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-MONY-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-MONY-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-MONY-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-MONY-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-MONY-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-MONY-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-MONY-13 Budget zéro/paywall : aucune requête facturable, devis ou refus.
- [ ] PC-MONY-14 Deux lots concurrents : réservation atomique, coût maximal jamais dépassé.

## Meta owned Instagram
- [ ] PC-IG-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-IG-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-IG-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-IG-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-IG-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-IG-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-IG-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-IG-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-IG-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-IG-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-IG-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-IG-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-IG-13 Aucune dépense par test connexion; changement vers paid interdit.

## Meta owned Ads
- [ ] PC-ADS-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-ADS-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-ADS-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-ADS-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-ADS-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-ADS-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-ADS-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-ADS-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-ADS-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-ADS-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-ADS-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-ADS-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-ADS-13 Aucune dépense par test connexion; changement vers paid interdit.

## Meta Ad Library
- [ ] PC-ADLIB-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-ADLIB-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-ADLIB-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-ADLIB-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-ADLIB-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-ADLIB-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-ADLIB-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-ADLIB-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-ADLIB-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-ADLIB-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-ADLIB-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-ADLIB-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-ADLIB-13 Aucune dépense par test connexion; changement vers paid interdit.

## TikTok own
- [ ] PC-TT-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-TT-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-TT-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-TT-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-TT-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-TT-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-TT-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-TT-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-TT-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-TT-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-TT-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-TT-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-TT-13 Aucune dépense par test connexion; changement vers paid interdit.

## GA4
- [ ] PC-GA-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-GA-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-GA-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-GA-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-GA-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-GA-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-GA-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-GA-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-GA-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-GA-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-GA-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-GA-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-GA-13 Aucune dépense par test connexion; changement vers paid interdit.

## Search Console
- [ ] PC-GSC-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-GSC-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-GSC-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-GSC-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-GSC-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-GSC-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-GSC-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-GSC-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-GSC-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-GSC-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-GSC-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-GSC-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-GSC-13 Aucune dépense par test connexion; changement vers paid interdit.

## Business Profile
- [ ] PC-GBP-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-GBP-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-GBP-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-GBP-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-GBP-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-GBP-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-GBP-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-GBP-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-GBP-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-GBP-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-GBP-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-GBP-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-GBP-13 Aucune dépense par test connexion; changement vers paid interdit.

## Gmail drafts
- [ ] PC-GMAIL-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-GMAIL-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-GMAIL-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-GMAIL-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-GMAIL-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-GMAIL-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-GMAIL-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-GMAIL-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-GMAIL-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-GMAIL-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-GMAIL-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-GMAIL-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-GMAIL-13 Aucune dépense par test connexion; changement vers paid interdit.

## Graph drafts
- [ ] PC-GRAPH-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-GRAPH-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-GRAPH-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-GRAPH-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-GRAPH-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-GRAPH-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-GRAPH-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-GRAPH-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-GRAPH-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-GRAPH-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-GRAPH-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-GRAPH-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-GRAPH-13 Aucune dépense par test connexion; changement vers paid interdit.

## SMTP/IMAP option
- [ ] PC-SMTP-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-SMTP-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-SMTP-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-SMTP-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-SMTP-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-SMTP-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-SMTP-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-SMTP-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-SMTP-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-SMTP-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-SMTP-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-SMTP-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-SMTP-13 Aucune dépense par test connexion; changement vers paid interdit.

## Google Ads option
- [ ] PC-GADS-01 Inbound fixture canonical : réponse exacte et source/date, pas de données inventées.
- [ ] PC-GADS-02 Timeout/réseau indisponible : retry borné puis erreur visible.
- [ ] PC-GADS-03 429/quota : backoff et arrêt, aucun fallback silencieux.
- [ ] PC-GADS-04 Réponse malformed : erreur de schema, aucun résultat validé.
- [ ] PC-GADS-05 Réponse partielle/null : champ reste inconnu, pas zéro ni faux verified.
- [ ] PC-GADS-06 Même request ID/restart : aucun doublon de données/effet.
- [ ] PC-GADS-07 Cancel pendant requête : résultat tardif ignoré.
- [ ] PC-GADS-08 Contrat OK avec fixture : UI ne prétend pas READY live.
- [ ] PC-GADS-09 Test live si autorisé : preuve date/capability ou statut NON VÉRIFIÉ et instruction précise.
- [ ] PC-GADS-10 Clé/token absent : OFF, aucune requête authentifiée.
- [ ] PC-GADS-11 401 authentification invalide : error, aucune fuite de clé.
- [ ] PC-GADS-12 403/scope insuffisant : blocked, aucune élévation automatique.
- [ ] PC-GADS-13 Aucune dépense par test connexion; changement vers paid interdit.