# Monarque

App d'optimisation pour Windows 10 et 11, réservée à ceux qui l'ont gagnée en live chez Veyl!. *[English below](#english)*

![Monarque 2.0](images/2-0.webp)

## Débloquer Monarque

1. Rejoins le [serveur Discord](https://discord.gg/3WshjDpuhB).
2. Pendant un [live de Veyl!](https://www.tiktok.com/@veylfn1), gagne 5-0 ou envoie 50 roses.
3. Ouvre un ticket sur le serveur Discord, dans le salon `#acces-monarque`, pour demander ton rôle.
4. Une fois le rôle reçu, ouvre Monarque et connecte-toi avec Discord.

![Écran verrouillé de Monarque](images/verrou.webp)

## Télécharger

**[Télécharger Monarque](https://github.com/axl01mng/Monarque/releases/latest/download/Monarque-Setup.exe)**, puis ouvre `Monarque-Setup.exe`. Rien d'autre à installer, et les mises à jour se font en un clic.

Le tuto d'installation est sur la page de la [dernière version](https://github.com/axl01mng/Monarque/releases/latest).

L'app n'est pas signée : Windows peut afficher un avertissement au premier lancement.

Les réglages qui demandent les droits administrateur ont été testés en mode isolé, pas encore en conditions réelles. Essaie-en un seul, puis annule-le, avant de lancer « Tout optimiser ».

## Ce qu'il y a dedans

- **98 optimisations réversibles**, avec leur impact et leurs inconvénients. « Annuler tout » remet les valeurs d'origine, même si l'app est verrouillée.
- **Un benchmark** qui note ton PC sur 10 en 30 secondes, et te dit quelle pièce changer en premier. Il te guide aussi vers le réglage officiel qui pousse ta carte graphique, et mesure si ça marche.
- **Les réglages de Fortnite** pour la compétition, d'après le [guide d'Epic Games](https://store.epicgames.com/news/fortnite-on-pc-best-settings-for-competitive-play-in-2026), avec un bouton pour reprendre les tiens et une alerte si une mise à jour les défait.
- **Un avant / après** : Monarque compare tes parties et dit si un changement t'a vraiment fait gagner des FPS.
- **Un overlay en jeu** et des rapports de parties : FPS, ping, températures, et les programmes qui font saccader tes jeux. Quatre styles, à placer où tu veux. Marche avec les jeux DirectX, Vulkan et OpenGL.
- **Une page Souris** : sa fréquence réelle, et ta sensibilité convertie d'un jeu à l'autre.
- **Ta manette en direct** (Xbox, PlayStation ou Switch) : elle bouge avec la tienne, et un test d'une minute dit si un stick dérive ou si un bouton lâche.
- **Une extinction programmée** : à l'heure choisie, ou quand ton téléchargement est fini.
- **Tes clips** : une touche garde tes dernières secondes de jeu, prêtes pour TikTok.
- **Un détective de crashs** qui cherche pourquoi un jeu ou le PC a planté.
- **Ton téléphone à côté du clavier**, avec tes FPS et tes températures.
- **Un bilan du PC** en 3D, le nettoyage, les programmes au démarrage, les apps préinstallées, le DNS et les LED.
- **Un compte Discord** avec tes jeux et huit succès à débloquer.

![Accueil](images/accueil.webp)

![Optimisations](images/optimisations.webp)

![Benchmark](images/benchmark.webp)

![Manettes Xbox, PlayStation et Switch](images/manettes.webp)

*Réglages, profil et jeux inventés pour l'exemple :*

![Fortnite](images/fortnite.webp)

![Compte](images/compte.webp)

## Vie privée

Tout reste sur ton PC. À la connexion avec Discord, Monarque lit ton pseudo, ton avatar, ta bannière, ton identifiant et tes rôles sur le serveur de Veyl!, rien d'autre. Il ne voit ni ton mot de passe, ni ton adresse mail, ni tes messages, et ne garde aucun accès à ton compte.

L'app se connecte à GitHub une fois par jour pour chercher une nouvelle version. Tu peux le couper dans les Paramètres. Si tu affiches le ping dans l'overlay, elle interroge aussi les serveurs de Fortnite. Le test de connexion, quand tu le lances, échange jusqu'à 650 Mo avec le test de débit public de Cloudflare.

La page du téléphone est éteinte au départ. Allumée, elle répond seulement aux appareils de ton réseau qui ont scanné le code. Ce qui passe entre le PC et le téléphone n'est pas chiffré : ne l'allume que sur un Wi-Fi de confiance. Tes clips restent dans ton dossier Vidéos.

## English

Monarque is an optimization app for Windows 10 and 11, reserved for people who earned it on Veyl!'s streams. To unlock it, join the [Discord server](https://discord.gg/3WshjDpuhB), win 5-0 or send 50 roses on stream, open a ticket in the server's `#acces-monarque` channel to ask for your role, then sign in with Discord in the app. [Download Monarque](https://github.com/axl01mng/Monarque/releases/latest/download/Monarque-Setup.exe) and open `Monarque-Setup.exe`. The app is not signed, so Windows may show a warning. Every setting it changes can be undone, even while the app is locked.

## Composants utilisés

Police Geist, icônes Lucide et Three.js : leurs licences sont dans [`licences`](licences). Les LED passent par [OpenRGB](https://openrgb.org), téléchargé à part depuis GitHub si tu l'actives.
