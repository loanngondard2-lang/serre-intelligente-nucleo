# Serre intelligente — Nucleo-G031K8

**Projet STM32CubeIDE de démonstration de la serre :** [télécharger l’archive du projet](Depot_Serre_Intelligente.zip). Décompresser l’archive, puis importer le dossier `Depot_Serre_Intelligente` dans STM32CubeIDE.

# Serre intelligente — Nucleo-G031K8

Projet de Ludovic Romier, Abdessamad Ben Abbou et Loann Gondard. Ce projet correspond au programme présenté lors de la démonstration.

## Fonctionnement

La carte lit un capteur de température TMP235 et une sonde capacitive de sol, affiche les mesures sur un LCD et commande un ventilateur et une pompe via un module L298N. Chaque actionneur dispose des modes AUTO, ON et OFF. Quatre boutons permettent de changer de page, de mode et de seuil.

- Ventilateur : en AUTO, marche au-dessus de 26 °C par défaut et arrêt à 25,5 °C ou moins. L'écart de 0,5 °C évite les commutations autour du seuil.
- Pompe : en AUTO, marche à partir de la mesure brute 2 250 et arrêt en dessous.
- L'écran affiche un indice du sol calculé entre les repères bruts 1 620 (100 %) et 3 380 (0 %). Cet indice n'est pas une mesure de l'humidité relative de l'air ni une calibration physique validée du substrat.

## Organisation

- `Core/Src/main.c` : configuration, acquisitions, calcul, commande des actionneurs, affichage LCD et diagnostic série.
- `Core/Src/interface_menu.c` et `Core/Inc/interface_menu.h` : gestion des pages, modes et boutons, avec anti-rebond.
- `Core/`, `Drivers/`, fichier `.ioc` et fichiers de compilation : projet STM32CubeIDE et bibliothèque HAL.

## Construire

Importer ce dossier comme projet existant dans STM32CubeIDE, sélectionner la cible STM32G031K8 et compiler la configuration Debug. Vérifier le fichier `.ioc` avant toute régénération, car certaines configurations sont faites dans le code utilisateur.

## Brochage principal

| Fonction | Nucleo | Broche STM32 |
|---|---|---|
| Capteur de sol | A0 | PA0 |
| Température | A3 | PA5 |
| Navigation / mode | A1 / A2 | PA1 / PA4 |
| Réglage + / − | A5 / A6 | PA11 / PA6 |
| LCD RS / E / données | D4 / D5 / D6–D9 | PA10 / PA9 / PB0, PB2, PB8, PA8 |
| Ventilateur IN1 / IN2 | D10 / D11 | PB9 / PB5 |
| Pompe IN3 / IN4 | D2 / D3 | PA15 / PB1 |

Relier les masses de la Nucleo et de la carte moteur. Les deux actionneurs sont alimentés par la même carte moteur ; la Nucleo est alimentée par USB. Vérifier le câblage et les tensions avant toute reproduction.

## Limites

Les seuils reviennent aux valeurs initiales après redémarrage. La pompe ne possède ni temporisation maximale ni hystérésis : surveiller l'essai. Les tensions et courants moteurs ainsi que l'étalonnage du substrat doivent être mesurés pour caractériser le montage.

## Détail des fichiers du projet

Les chemins suivants se trouvent dans le dossier `Depot_Serre_Intelligente` de l'archive publiée. Les fichiers de code applicatif sont `main.c`, `interface_menu.c` et `interface_menu.h` ; les autres fichiers ci-dessous participent à l'initialisation, aux interruptions et à la compilation de la cible STM32.

| Fichier ou dossier | Fonction |
|---|---|
| `Core/Src/main.c` | Initialise les périphériques, lit les capteurs, calcule les mesures, commande la pompe et le ventilateur, met à jour le LCD et transmet le diagnostic par USART2. |
| `Core/Src/interface_menu.c` | Gère les pages, les modes, l'anti-rebond des boutons et un autotest de séquences du menu. |
| `Core/Inc/interface_menu.h` | Déclare les pages, modes, données et fonctions du menu. |
| `Core/Inc/main.h` | Définit les déclarations générales et les éléments communs au programme. |
| `Core/Src/stm32g0xx_hal_msp.c` | Initialise les ressources de bas niveau nécessaires aux périphériques HAL. |
| `Core/Src/stm32g0xx_it.c` et `Core/Inc/stm32g0xx_it.h` | Implémentent et déclarent les gestionnaires d'interruptions et d'exceptions. |
| `Core/Src/system_stm32g0xx.c` | Fournit l'initialisation système du STM32 et la gestion de l'horloge système. |
| `Core/Src/syscalls.c` | Fournit les appels système minimaux utilisés par la bibliothèque C embarquée. |
| `Core/Src/sysmem.c` | Fournit la gestion mémoire minimale utilisée par la bibliothèque C embarquée. |
| `Core/Inc/stm32g0xx_hal_conf.h` | Configure les modules de la bibliothèque STM32 HAL activés pour le projet. |
| `Core/Startup/startup_stm32g031k8tx.s` | Définit le démarrage du microcontrôleur et la table des vecteurs d'interruption. |
| `Drivers/STM32G0xx_HAL_Driver/` | Contient les pilotes HAL fournis par STMicroelectronics. |
| `Drivers/CMSIS/` | Contient les en-têtes CMSIS et les définitions de la famille STM32G0. |
| `STM32G031K8TX_FLASH.ld` | Décrit la disposition des mémoires Flash et RAM utilisée par l'éditeur de liens. |
| `test_led_nucleo.ioc` | Contient la configuration STM32CubeMX associée au projet ; malgré son nom historique, l'application est celle de la serre. |
| `.project`, `.cproject`, `.mxproject`, `.settings/` | Contiennent les paramètres de projet et de compilation pour STM32CubeIDE/Eclipse. |
| `.gitignore` | Indique les fichiers locaux ou produits de compilation à exclure du suivi Git. |
| `README.md` | Présente le fonctionnement, le brochage, les fichiers et les instructions de compilation. |

Le diagnostic USART2 est configuré à **115 200 bauds**. Il transmet notamment les valeurs des capteurs et les états des commandes.
