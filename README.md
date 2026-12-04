# PortefeuilleMobile

**Bases :** Cassandra + Redis. **Accent :** LWT, idempotence, limitation de débit.

**Contexte.** Un porte-monnaie électronique fictif pour commerçants enregistre dépôts, retraits et transferts. Aucun montant ne doit être perdu ni compté deux fois.

**Fonctionnalités.**

- **F1** Journal des transactions par compte et par mois dans Cassandra.
- **F2** Solde mis à jour par comparaison et échange (LWT sur un numéro de version).
- **F3** Clé d'idempotence : une requête rejouée ne crée pas de seconde transaction.
- **F4** Limitation du nombre d'opérations par minute dans Redis (fenêtre glissante).
- **F5** Relevé de compte mensuel.

**Requêtes minimales.** Q1 solde d'un compte ; Q2 relevé d'un mois ; Q3 transactions d'une journée pour un commerçant ; Q4 détail d'une transaction ; Q5 comptes ayant dépassé la limite.

**Distribution et cohérence.** Cluster à 3 nœuds ; écritures en `QUORUM` ; panne d'un nœud pendant une rafale de transferts ; vérifier que la somme des soldes reste constante.

**Concurrence.** Deux transferts simultanés depuis le même compte : montrer le découvert sans LWT, puis la correction.

**Analytique.** Volume par heure et par jour, montant moyen, transactions anormales (écart à la moyenne du compte).

**Volume.** 100 000 comptes, 5 millions de transactions.

**Pour aller plus loin.** Discuter dans le rapport pourquoi une base relationnelle ou NewSQL conviendrait aussi à un registre financier (chapitre 11).
