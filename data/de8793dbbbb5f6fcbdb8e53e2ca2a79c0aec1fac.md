# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: home.spec.ts >> Page d'acceuil : Contenu >> Le bloc Ligue 1 McDonald's est affiché
- Location: tests/home.spec.ts:43:5

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('heading', { name: 'Ligue 1 McDonald\'s' })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 10000ms
  - waiting for getByRole('heading', { name: 'Ligue 1 McDonald\'s' })

```

```yaml
- list:
  - listitem:
    - link "ASMONACO.COM":
      - /url: https://www.asmonaco.com/fr/
  - listitem:
    - link "BILLETTERIE":
      - /url: https://billetterie.asmonaco.com/fr/
  - listitem:
    - link "BOUTIQUE":
      - /url: https://shop.asmonaco.com/fr
  - listitem:
    - link "HOSPITALITÉS":
      - /url: https://business.asmonaco.com/
- banner:
  - button "Menu"
  - link:
    - /url: /fr/
  - list:
    - listitem:
      - link "ACTUALITÉS":
        - /url: https://www.asmonaco.com/fr/news
    - listitem:
      - link "Effectif":
        - /url: https://www.asmonaco.com/fr/pros/joueurs
    - listitem:
      - link "Calendrier & résultats":
        - /url: https://www.asmonaco.com/fr/pros/calendrier
    - listitem:
      - link "Classement":
        - /url: https://www.asmonaco.com/fr/pros/classement
    - listitem:
      - link "Vidéos":
        - /url: https://www.asmonaco.com/fr/videos-et-photos
  - button "Recherche"
  - button "français FR Choisir la langue":
    - img "français"
    - text: FR Choisir la langue
- main:
  - link "Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton Voir les stats' 📊":
    - /url: https://www.asmonaco.com/fr/news/angleterre-dernier-quart-d-heure-balogun-les-stats-a-connaitre-avant-brighton-monaco
    - strong: Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton
    - text: Voir les stats' 📊
  - button "Mettre en pause le défilement"
  - list:
    - listitem:
      - button "Découvre les compos du choc de la 5e journée de Ligue Conférence Brighton - AS Monaco !"
    - listitem:
      - button "Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton"
    - listitem:
      - button "Histoire, précoce, Olivier Boscagli… Ce qu’il faut savoir à propos de Brighton"
    - listitem:
      - 'button "Marshall, supporter anglais : \"Je trouve toujours un moyen de regarder l''AS Monaco\""'
    - listitem:
      - button "La conférence de presse de Filipe Luís et Folarin Balogun avant Brighton"
  - text: Diffuseur Canal+
  - img
  - img "Brighton & Hove Albion FC"
  - text: 0 - 0
  - img "AS MONACO"
  - text: UEFA Conference League - Journée 5
  - time: jeu. 10 décembre 2026 - 20:00
  - link "Live match":
    - /url: /fr/pros/calendrier/brighton-hove-albion-fc-as-monaco
  - list:
    - listitem:
      - button "Lire la story pour Brighton - AS Monaco 🇪🇺":
        - img "Couverture de la story - Brighton - AS Monaco 🇪🇺"
      - text: Brighton - AS Monaco 🇪🇺
    - listitem:
      - button "Lire la story pour Billetterie Derby 🎟️":
        - img "Couverture de la story - Billetterie Derby 🎟️"
      - text: Billetterie Derby 🎟️
    - listitem:
      - button "Lire la story pour Ettori 1 Club Man 🏆":
        - img "Couverture de la story - Ettori 1 Club Man 🏆"
      - text: Ettori 1 Club Man 🏆
    - listitem:
      - button "Lire la story pour AS Monaco 2-1 Angers 👏":
        - img "Couverture de la story - AS Monaco 2-1 Angers 👏"
      - text: AS Monaco 2-1 Angers 👏
    - listitem:
      - button "Lire la story pour Bijou du mois by APM 💎":
        - img "Couverture de la story - Bijou du mois by APM 💎"
      - text: Bijou du mois by APM 💎
    - listitem:
      - button "Lire la story pour Photo officielle 📸":
        - img "Couverture de la story - Photo officielle 📸"
      - text: Photo officielle 📸
    - listitem:
      - button "Lire la story pour AS Monaco x ULIS 🤝":
        - img "Couverture de la story - AS Monaco x ULIS 🤝"
      - text: AS Monaco x ULIS 🤝
    - listitem:
      - button "Lire la story pour Coupe de France 🏆":
        - img "Couverture de la story - Coupe de France 🏆"
      - text: Coupe de France 🏆
    - listitem:
      - button "Lire la story pour Lyon 1-3 AS Monaco 😍":
        - img "Couverture de la story - Lyon 1-3 AS Monaco 😍"
      - text: Lyon 1-3 AS Monaco 😍
    - listitem:
      - button "Lire la story pour Happy birthday 🎂":
        - img "Couverture de la story - Happy birthday 🎂"
      - text: Happy birthday 🎂
    - listitem:
      - button "Lire la story pour Balo' x 100 💯":
        - img "Couverture de la story - Balo' x 100 💯"
      - text: Balo' x 100 💯
    - listitem:
      - button "Lire la story pour Hearts 2-3 AS Monaco 🇪🇺":
        - img "Couverture de la story - Hearts 2-3 AS Monaco 🇪🇺"
      - text: Hearts 2-3 AS Monaco 🇪🇺
    - listitem:
      - button "Lire la story pour AS Monaco 1-1 Auxerre 🏟️":
        - img "Couverture de la story - AS Monaco 1-1 Auxerre 🏟️"
      - text: AS Monaco 1-1 Auxerre 🏟️
    - listitem:
      - button "Lire la story pour No Finish Line 🚶":
        - img "Couverture de la story - No Finish Line 🚶"
      - text: No Finish Line 🚶
    - listitem:
      - button "Lire la story pour 24h avec Matthis ⏱️":
        - img "Couverture de la story - 24h avec Matthis ⏱️"
      - text: 24h avec Matthis ⏱️
    - listitem:
      - button "Lire la story pour Made in Academy 💎":
        - img "Couverture de la story - Made in Academy 💎"
      - text: Made in Academy 💎
    - listitem:
      - button "Lire la story pour Matchs de légende 🎞️":
        - img "Couverture de la story - Matchs de légende 🎞️"
      - text: Matchs de légende 🎞️
    - listitem:
      - button "Lire la story pour AS Monaco App 📲":
        - img "Couverture de la story - AS Monaco App 📲"
      - text: AS Monaco App 📲
    - listitem:
      - button "Lire la story pour Maillots 2026-2027 🛍️":
        - img "Couverture de la story - Maillots 2026-2027 🛍️"
      - text: Maillots 2026-2027 🛍️
    - listitem:
      - button "Lire la story pour Abo' Ligue 1+ 📺":
        - img "Couverture de la story - Abo' Ligue 1+ 📺"
      - text: Abo' Ligue 1+ 📺
    - listitem:
      - button "Lire la story pour Trêve novembre 🌍":
        - img "Couverture de la story - Trêve novembre 🌍"
      - text: Trêve novembre 🌍
    - listitem:
      - button "Lire la story pour Matthis x Gulli 👦":
        - img "Couverture de la story - Matthis x Gulli 👦"
      - text: Matthis x Gulli 👦
    - listitem:
      - button "Lire la story pour Monaco 2-0 Nordsjælland 🇪🇺":
        - img "Couverture de la story - Monaco 2-0 Nordsjælland 🇪🇺"
      - text: Monaco 2-0 Nordsjællan...
    - listitem:
      - button "Lire la story pour En mode FC27 🎮":
        - img "Couverture de la story - En mode FC27 🎮"
      - text: En mode FC27 🎮
    - listitem:
      - button "Lire la story pour Monaco 3-0 Fribourg 🇪🇺":
        - img "Couverture de la story - Monaco 3-0 Fribourg 🇪🇺"
      - text: Monaco 3-0 Fribourg 🇪🇺
    - listitem:
      - button "Lire la story pour Sofia 1-2 Monaco 🇪🇺":
        - img "Couverture de la story - Sofia 1-2 Monaco 🇪🇺"
      - text: Sofia 1-2 Monaco 🇪🇺
    - listitem:
      - button "Lire la story pour Contrats pros' 👶":
        - img "Couverture de la story - Contrats pros' 👶"
      - text: Contrats pros' 👶
    - listitem:
      - button "Lire la story pour Vu au Stade Louis-II 📱":
        - img "Couverture de la story - Vu au Stade Louis-II 📱"
      - text: Vu au Stade Louis-II 📱
    - listitem:
      - button "Lire la story pour Partenaires 🤝":
        - img "Couverture de la story - Partenaires 🤝"
      - text: Partenaires 🤝
    - listitem:
      - button "Lire la story pour Ligue Conférence 🇪🇺":
        - img "Couverture de la story - Ligue Conférence 🇪🇺"
      - text: Ligue Conférence ...
    - listitem:
      - button "Lire la story pour Calendrier 26-27 📆":
        - img "Couverture de la story - Calendrier 26-27 📆"
      - text: Calendrier 26-27 📆
  - heading "ACTUALITÉS" [level=2]
  - list:
    - listitem:
      - text: Ligue 1 McDonald's
      - link "Reprise, trêve, 34e journée… Le calendrier de la saison 2027-2028 dévoilé par la LFP":
        - /url: /fr/news/reprise-treve-34e-journee-le-calendrier-de-la-saison-2027-2028-devoile-par-la-lfp
        - strong: Reprise, trêve, 34e journée… Le calendrier de la saison 2027-2028 dévoilé par la LFP
      - time: 10 décembre 2026
    - listitem:
      - text: Statistiques
      - link "Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton":
        - /url: /fr/news/angleterre-dernier-quart-d-heure-balogun-les-stats-a-connaitre-avant-brighton-monaco
        - strong: Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton
      - time: 10 décembre 2026
    - listitem:
      - text: Portrait
      - link "Histoire, précoce, Olivier Boscagli… Ce qu’il faut savoir à propos de Brighton":
        - /url: /fr/news/histoire-precoce-olivier-boscagli-ce-qu-il-faut-savoir-a-propos-de-brighton-avant-le-duel-face-a-monaco
        - strong: Histoire, précoce, Olivier Boscagli… Ce qu’il faut savoir à propos de Brighton
      - time: 10 décembre 2026
    - listitem:
      - text: Partout Toujours
      - 'link "Marshall, supporter anglais : \"Je trouve toujours un moyen de regarder l''AS Monaco\""':
        - /url: /fr/news/partout-toujours-special-brighton-marshall-supporter-anglais-je-trouve-toujours-un-moyen-de-regarder-las-monaco
        - strong: "Marshall, supporter anglais : \"Je trouve toujours un moyen de regarder l'AS Monaco\""
      - time: 10 décembre 2026
    - listitem:
      - text: Les matchs de légende
      - link "Quand l’AS Monaco faisait parler son attaque de feu à Bordeaux en 2016":
        - /url: /fr/news/quand-l-as-monaco-faisait-parler-son-attaque-de-feu-a-bordeaux-en-2016
        - strong: Quand l’AS Monaco faisait parler son attaque de feu à Bordeaux en 2016
      - time: 10 décembre 2026
    - listitem:
      - text: Les joueurs emblématiques
      - link "Abdallah Liégeon, le solide latéral droit algérien de la génération 82":
        - /url: /fr/news/abdallah-liegeon-le-solide-lateral-droit-algerien-de-la-generation-82
        - strong: Abdallah Liégeon, le solide latéral droit algérien de la génération 82
      - time: 10 décembre 2026
    - listitem:
      - text: Photos
      - link "Les ultimes réglages des Rouge et Blanc avant le choc face aux Seagulls":
        - /url: /fr/news/les-ultimes-reglages-des-rouge-et-blanc-avant-le-choc-face-aux-seagulls
        - strong: Les ultimes réglages des Rouge et Blanc avant le choc face aux Seagulls
      - text: Galerie 24 photos
      - time: 10 décembre 2026
    - listitem:
      - text: Conférence de presse
      - link "La conférence de presse de Filipe Luís et Folarin Balogun avant Brighton":
        - /url: /fr/news/la-conference-presse-de-filipe-luis-et-folarin-balogun-avant-brighton-monaco
        - strong: La conférence de presse de Filipe Luís et Folarin Balogun avant Brighton
      - time: 9 décembre 2026
  - link "Voir toutes les actualités":
    - /url: https://www.asmonaco.com/fr/news
  - heading "Ligue Conférence" [level=2]
  - list:
    - listitem:
      - text: Statistiques
      - link "Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton":
        - /url: /fr/news/angleterre-dernier-quart-d-heure-balogun-les-stats-a-connaitre-avant-brighton-monaco
        - strong: Angleterre, dernier quart d’heure, Balogun… Les stats à connaître avant Brighton
      - time: 10 décembre 2026
    - listitem:
      - text: Portrait
      - link "Histoire, précoce, Olivier Boscagli… Ce qu’il faut savoir à propos de Brighton":
        - /url: /fr/news/histoire-precoce-olivier-boscagli-ce-qu-il-faut-savoir-a-propos-de-brighton-avant-le-duel-face-a-monaco
        - strong: Histoire, précoce, Olivier Boscagli… Ce qu’il faut savoir à propos de Brighton
      - time: 10 décembre 2026
    - listitem:
      - text: Partout Toujours
      - 'link "Marshall, supporter anglais : \"Je trouve toujours un moyen de regarder l''AS Monaco\""':
        - /url: /fr/news/partout-toujours-special-brighton-marshall-supporter-anglais-je-trouve-toujours-un-moyen-de-regarder-las-monaco
        - strong: "Marshall, supporter anglais : \"Je trouve toujours un moyen de regarder l'AS Monaco\""
      - time: 10 décembre 2026
    - listitem:
      - text: Photos
      - link "Les ultimes réglages des Rouge et Blanc avant le choc face aux Seagulls":
        - /url: /fr/news/les-ultimes-reglages-des-rouge-et-blanc-avant-le-choc-face-aux-seagulls
        - strong: Les ultimes réglages des Rouge et Blanc avant le choc face aux Seagulls
      - text: Galerie 24 photos
      - time: 10 décembre 2026
  - link "Voir tous les articles":
    - /url: https://www.asmonaco.com/fr/news?filters%5Btype%5D=&filters%5Bcategory%5D=&filters%5Bplayer%5D=&filters%5Bshow%5D=274
  - list:
    - listitem:
      - heading "Dernier match" [level=3]
      - time: jeu. 10 décembre 2026
      - paragraph: UEFA Conference League - Journée 5 American Express Stadium
      - text: Brighton & Hove Albion FC 0 AS MONACO 0
      - list:
        - listitem "Canal+":
          - img
      - link "Live match":
        - /url: /fr/pros/calendrier/brighton-hove-albion-fc-as-monaco
    - listitem:
      - heading "Match à venir" [level=3]
      - time: dim. 13 décembre 2026
      - paragraph: Ligue 1 McDonald's - Journée 14 Roazhon Park
      - timer: "02 J : 20 H : 55 Min"
      - text: 17:15 STADE RENNAIS FC AS MONACO
      - list:
        - listitem "Ligue 1+":
          - img
      - link "Avant-match":
        - /url: /fr/pros/calendrier/stade-rennais-fc-as-monaco
    - listitem:
      - heading "Classement" [level=3]
      - table:
        - caption
        - rowgroup:
          - row "# Équipe Pts":
            - cell
            - columnheader "#"
            - columnheader "Équipe"
            - columnheader "Pts"
        - rowgroup:
          - row "Régression 3 Paris FC 24":
            - cell "Régression"
            - cell "3"
            - cell "Paris FC"
            - cell "24"
          - row "Progression 4 Olympique Lyonnais 23":
            - cell "Progression"
            - cell "4"
            - cell "Olympique Lyonnais"
            - cell "23"
          - row "Progression 5 Monaco 23":
            - cell "Progression"
            - cell "5"
            - cell "Monaco"
            - cell "23"
          - row "Régression 6 Lille 22":
            - cell "Régression"
            - cell "6"
            - cell "Lille"
            - cell "22"
          - row "Régression 7 Brest 21":
            - cell "Régression"
            - cell "7"
            - cell "Brest"
            - cell "21"
      - link "Classement complet":
        - /url: https://www.asmonaco.com/fr/pros/classement
  - heading "Nos joueurs" [level=2]
  - list:
    - listitem:
      - link "FOLARIN BALOGUN Attaquant FOLARIN BALOGUN Numéro 9 25 ans":
        - /url: /fr/joueurs/folarin-balogun
        - img "FOLARIN BALOGUN"
        - text: Attaquant
        - strong: FOLARIN BALOGUN
        - text: Numéro 9 25 ans
    - listitem:
      - link "MATTHIS ABLINE Attaquant MATTHIS ABLINE Numéro 11":
        - /url: /fr/joueurs/matthis-abline
        - img "MATTHIS ABLINE"
        - text: Attaquant
        - strong: MATTHIS ABLINE
        - text: Numéro 11
    - listitem:
      - link "SADIBOU SANÉ Défenseur SADIBOU SANÉ Numéro 72":
        - /url: /fr/joueurs/fiche-technique-sadibou-sane-defenseur-as-monaco
        - img "SADIBOU SANÉ"
        - text: Défenseur
        - strong: SADIBOU SANÉ
        - text: Numéro 72
    - listitem:
      - link ". VANDERSON Défenseur . VANDERSON Numéro 2":
        - /url: /fr/joueurs/vanderson
        - img ". VANDERSON"
        - text: Défenseur
        - strong: . VANDERSON
        - text: Numéro 2
  - button "Faire défiler vers le début" [disabled]
  - button "Faire défiler vers la fin"
  - link "Voir tous les joueurs":
    - /url: https://www.asmonaco.com/fr/pros/joueurs
  - heading "100 ans de passion" [level=2]
  - link "Découvrir l'histoire":
    - /url: https://www.asmonaco.com/fr/club/histoire
  - heading "Le Palmarès" [level=2]
  - list:
    - listitem:
      - paragraph:
        - img
        - text: 8 Championnats de France
    - listitem:
      - paragraph:
        - img
        - text: 5 Coupes de France
    - listitem:
      - paragraph:
        - img
        - text: 4 Trophées des Champions
    - listitem:
      - paragraph:
        - img
        - text: 1 Coupe de la Ligue
    - listitem:
      - paragraph:
        - img
        - text: 1 Finale de Ligue des Champions
  - button "Faire défiler vers le début" [disabled]
  - button "Faire défiler vers la fin"
  - link "Voir le palmarès":
    - /url: https://www.asmonaco.com/fr/club/palmares
  - heading "Tenues officielles" [level=2]
  - link "Maillot domicile":
    - /url: https://shop.asmonaco.com/fr/products/as-monaco-2026-27-home-jersey
  - link "Maillot extérieur":
    - /url: https://shop.asmonaco.com/fr/products/as-monaco-2026-27-away-jersey
  - link "Maillot Third":
    - /url: https://shop.asmonaco.com/fr/collections/third-kit-26-27
  - link:
    - /url: https://asmonaco.bfsp.app/p?type=home
- contentinfo:
  - list:
    - listitem:
      - link "APM":
        - /url: https://fr.apm.mc/
        - img
    - listitem:
      - link "Mizuno":
        - /url: https://emea.mizuno.com/eu/fr-fr/home/
        - img
    - listitem:
      - link "Suisscourtage Assurances":
        - /url: https://www.suisscourtage.com/asmonaco-football-partenariat
        - img
  - list:
    - listitem:
      - link "RD Congo":
        - /url: https://sports.gouv.cd/
        - img
    - listitem:
      - link "vbet":
        - /url: https://www.asmonaco.com/fr/club/vbet-x-as-monaco-un-partenariat-pour-le-succes
        - img
    - listitem:
      - link "Twiga":
        - /url: https://twigaworld.com/
        - img
    - listitem:
      - link "Triangle Interim":
        - /url: http://www.triangle.fr/
        - img
    - listitem:
      - link "Teddy Smith":
        - /url: https://www.teddy-smith.com/fr
        - img
    - listitem:
      - link "Bang & Olufsen":
        - /url: https://www.bang-olufsen.com/fr/fr
        - img
    - listitem:
      - link "Mammouth":
        - /url: https://mammouth.ai
        - img
    - listitem:
      - link "Simplicicar":
        - /url: https://www.simplicicar.com/
        - img
    - listitem:
      - link "etoro":
        - /url: https://www.etoro.com/fr/
        - img
  - link "AS Monaco":
    - /url: /fr/
    - img "AS Monaco"
  - list:
    - listitem:
      - link "Facebook":
        - /url: https://www.facebook.com/asmonaco/
    - listitem:
      - link "X":
        - /url: https://www.twitter.com/as_monaco
    - listitem:
      - link "Instagram":
        - /url: https://www.instagram.com/asmonaco/
    - listitem:
      - link "Youtube":
        - /url: https://www.youtube.com/channel/UCHy548EHHX9f-ETJlm18Jiw
    - listitem:
      - link "TikTok":
        - /url: https://www.tiktok.com/@asmonaco
    - listitem:
      - link "Twitch":
        - /url: https://www.twitch.tv/asmonaco
  - list:
    - listitem:
      - link "ACTUALITÉS":
        - /url: https://www.asmonaco.com/fr/news
    - listitem:
      - link "VIDÉOS":
        - /url: https://www.asmonaco.com/fr/videos-et-photos
    - listitem:
      - link "ÉQUIPE PRO":
        - /url: https://www.asmonaco.com/fr/pros/joueurs
    - listitem:
      - link "ACADEMY":
        - /url: https://www.asmonaco.com/fr/academy/la-diagonale-centre-de-formation-de-las-monaco
    - listitem:
      - link "CLUB":
        - /url: https://www.asmonaco.com/fr/club/histoire
    - listitem:
      - link "LIGUE 1 MCDONALD'S":
        - /url: https://ligue1.com/fr
  - list:
    - listitem:
      - link "CONTACT":
        - /url: https://billetterie.asmonaco.com/fr/nous-contacter
    - listitem:
      - link "FAQ":
        - /url: https://www.asmonaco.com/fr/foire-aux-questions
    - listitem:
      - link "FAQ BILLETTERIE":
        - /url: https://billetterie.asmonaco.com/fr/foire-aux-questions-infos-pratiques-as-monaco
    - listitem:
      - link "BOUTIQUE":
        - /url: https://shop.asmonaco.com/fr
    - listitem:
      - link "HOSPITALITÉS & VIP":
        - /url: https://www.business.asmonaco.com/
  - list:
    - listitem:
      - link "MENTIONS LÉGALES":
        - /url: https://www.asmonaco.com/fr/mentions-legales
    - listitem:
      - link "DONNÉES PERSONNELLES":
        - /url: https://www.asmonaco.com/fr/donnees-personnelles
    - listitem:
      - link "PRÉFÉRENCES COOKIES":
        - /url: https://www.asmonaco.com/fr/preferences-cookies
    - listitem
    - listitem:
      - link "STATUTS":
        - /url: https://www.asmonaco.com/fr/club/statuts
  - text: Télécharger l'AS Monaco App
  - link "Télécharger sur l'App Store":
    - /url: https://asmonaco.bfsp.app/p?type=home
    - img "Télécharger sur l'App Store"
  - link "Télécharger sur Google Play":
    - /url: https://asmonaco.bfsp.app/p?type=home
    - img "Télécharger sur Google Play"
- img
- text: English
- img
- heading "BUT WHAT ARE YOUR COOKIES USED FOR?" [level=1]
- paragraph: You accept them several times a day on the different sites you visit. But what do you know about them? These cookies are obviously not eaten, and they are not dangerous either. They just help us to personalize your internet experience. When you visit asmonaco.com, these allow us to first analyze the audience as well as the performance of the site. And they are mainly used to deliver ads and content to you that match what you like. Note that you can change your preferences at any time, thanks to the regulations on protection of personal data, and feel free to contact our team for any clarification. Thank you for your trust!
- text: Analytics A/B testing and personalization Conversion tracking Remarketing
- button "Agree to all"
- button "Reject all"
- button "Show detailed settings"
- link "Visit our Privacy Policy page for more":
  - /url: https://www.asmonaco.com/politique-de-protection-des-donnees/
- link "Piwik PRO":
  - /url: https://piwik.pro/gdpr-consent-manager/?utm_source=App&utm_medium=Consent_Pop_Up&utm_campaign=Consent_Manager_Pop_Up
  - img "Piwik PRO"
- text: Powered by
```

# Test source

```ts
  1   | import { test,expect } from '@playwright/test';
  2   | import { Homepage } from '../pages/HomePage';
  3   | 
  4   | let home : Homepage;
  5   | 
  6   | test.beforeEach(async ({ page }) => {
  7   |   home = new Homepage (page);
  8   |   await home.goto();
  9   | });
  10  | 
  11  | test.describe('Page d\'acceuil : Contenu', () => {
  12  | 
  13  |   // Titre de l'onglet
  14  | 
  15  | test('Titre de l\'onglet', {tag :'@smoke'} ,async({ page }) => {
  16  | await expect(page).toHaveTitle(/AS Monaco/);  
  17  | });
  18  | 
  19  | test('Le carousel est affiché', async() => {
  20  | await expect (home.carousel).toBeVisible();
  21  | });
  22  | 
  23  | test('Le bandeau du prochain match est affiché', async() => {
  24  | await expect (home.nextMatch).toBeVisible();
  25  | });
  26  | 
  27  | test('Le composant des stories est affiché', async() => {
  28  | await expect (home.componentStories).toBeVisible();
  29  | });
  30  | 
  31  | test('Le bloc Actualités est affiché', async() => {
  32  | await expect (home.blocNews()).toBeVisible();
  33  | });
  34  | 
  35  | test('Le bouton Voir toutes les actualités est affiché ', async() => {
  36  | await expect (home.buttonSeeNews()).toBeVisible();
  37  | });
  38  | 
  39  | test('Le bouton Voir toutes les actualités pointe sur les actualités ', async() => {
  40  | await expect(home.newsLink()).toHaveAttribute('href', /news/);
  41  | });
  42  | 
  43  | test('Le bloc Ligue 1 McDonald\'s est affiché', async() => {
> 44  | await expect (home.blocLigue1()).toBeVisible();
      |                                  ^ Error: expect(locator).toBeVisible() failed
  45  | });
  46  | 
  47  | test('Le bouton du bloc Ligue 1 McDonald\'s pointe sur les articles', async() => {
  48  | await expect (home.ligue1Link()).toHaveAttribute('href', /news/);
  49  | });
  50  | 
  51  | test('Le bloc Dernier match est bien affiché', async() => {
  52  | await expect (home.blocLastMatch()).toBeVisible();
  53  | });
  54  | 
  55  | test('Le bouton Après match pointe sur le résumé du dernier match', async() => {
  56  | await expect (home.afterMatch()).toHaveAttribute('href', /calendrier/);
  57  | });
  58  | 
  59  | test('Le bloc Prochain match est bien affiché', async() => {
  60  | await expect (home.blocNextMatch()).toBeVisible();
  61  | });
  62  | 
  63  | test('Le bloc Classement est bien affiché', async() => {
  64  | await expect (home.ranking).toBeVisible();
  65  | });
  66  | 
  67  | test('Le bloc des joueurs est bien affiché', async() => {
  68  | await expect (home.blocPlayers()).toBeVisible();
  69  | });
  70  | 
  71  | test('Le bouton Voir tous les joueurs pointe sur les joueurs', async() => {
  72  | await expect (home.playersLink()).toHaveAttribute('href', /joueurs/);
  73  | });
  74  | 
  75  | test('Le bloc Centenaire est affiché', async() => {
  76  | await expect (home.blocCentenarian()).toBeVisible();
  77  | });
  78  | 
  79  | test('Le bouton Découvrir l\'histoire pointe sur l\'histoire du club', async() => {
  80  | await expect (home.centenarianLink()).toHaveAttribute('href', /histoire/);
  81  | });
  82  | 
  83  | test('Le bloc Palmarès est affiché', async() => {
  84  | await expect (home.blocHonours()).toBeVisible();
  85  | });
  86  | 
  87  | test('Le bouton Voir la palmarès pointe sur le palmarès du club', async() => {
  88  | await expect (home.honoursLink()).toHaveAttribute('href', /palmares/);
  89  | });
  90  | 
  91  | test('L\'image du stade est affiché', async() => {
  92  | await expect (home.imgStadium).toBeVisible();
  93  | });
  94  | 
  95  | test('Le bloc Tenues officielles est affiché', async() => {
  96  | await expect (home.officialKits()).toBeVisible();
  97  | });
  98  | 
  99  | test('Le bouton Maillot domicile pointe sur la boutique avec le maillot domicile', async() => {
  100 | await expect (home.homeKit()).toHaveAttribute('href', /home-jersey/);
  101 | });
  102 | 
  103 | test('Le bouton Maillot extérieur pointe sur la boutique avec le maillot extérieur', async() => {
  104 | await expect (home.awayKit()).toHaveAttribute('href', /away-jersey/);
  105 | });
  106 | 
  107 | test('Le bouton Maillot third pointe sur la boutique avec le maillot third', async() => {
  108 | await expect (home.thirdKit()).toHaveAttribute('href', /third-kit/);
  109 | });
  110 | 
  111 | 
  112 | test('Footer bien affiché', async() => {
  113 | await expect (home.footer).toBeVisible();
  114 | });
  115 | 
  116 | });
  117 | 
  118 | test.describe('Page d\'acceuil : Navigations et liens', () => {
  119 | 
  120 | const GALAXYBAR_ITEMS = ['BILLETTERIE', 'BOUTIQUE', 'HOSPITALITÉS'];
  121 | for (const item of GALAXYBAR_ITEMS) {
  122 | const options = item === 'BILLETTERIE' ? { tag: '@smoke' } : {};
  123 |   test(`Visibilité de l'item ${item}`,options, async () => {
  124 |     await expect(home.galaxyBarLink(item)).toBeVisible();
  125 |   });
  126 | }
  127 | 
  128 | const NAVBAR_ITEMS = ['ACTUALITÉS', 'EFFECTIF', 'CALENDRIER & RÉSULTATS','CLASSEMENT', 'VIDÉOS'];
  129 | for (const item of NAVBAR_ITEMS) {
  130 | test(`Visibilité de l'item ${item}`, async () => {
  131 |     await expect(home.menuLink(item)).toBeVisible();
  132 |   });
  133 | }
  134 | 
  135 | 
  136 | // Clic sur chaque items ET bonne redirection sur la page cible
  137 | 
  138 | test('Le lien Billeterie pointe vers la billeterie en ligne', async() => {
  139 | await expect(home.billetterieLink()).toHaveAttribute('href', /billetterie/);
  140 | });
  141 | 
  142 | test('Le lien Boutique pointe vers la boutique en ligne', async() => {
  143 | await expect(home.boutiqueLink()).toHaveAttribute('href', /shop/);
  144 | });
```