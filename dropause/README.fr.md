# Dropause

[English](README.md)

**Dropause retire les silences des vidéos où quelqu'un parle.** Déposez une vidéo, vérifiez les coupes, exportez. Tout se passe sur votre ordinateur.

### [Télécharger pour Windows](https://github.com/zayqode/apps/releases/download/dropause-v1.0.0-beta.1/Dropause_1.0.0_x64-setup.exe)

Bêta, 53 Mo, Windows 10 ou 11 (64 bits).

![Le son de la même vidéo avant et après : 53 secondes deviennent 31 secondes](images/before-after.png)

*Une vidéo de démonstration avant et après Dropause. En jaune, les silences retirés.*

## Ce que vous pouvez faire

- **Déposer une ou plusieurs vidéos.** Dropause repère la voix et marque les silences.
- **Choisir un rythme :** Doux, Normal ou Serré, ou régler vous-même les durées.
- **Vérifier avant d'exporter.** Écoutez le résultat et cliquez sur une zone jaune pour garder ce silence.
- **Garder les rires, la musique et les bruits** avec un interrupteur, si vous le souhaitez.
- **Exporter un MP4** par vidéo, ou les réunir en un seul.

Vos vidéos originales ne sont jamais modifiées. Sans compte, sans filigrane, sans limite de durée.

![Les coupes d'une vidéo dans Dropause](images/cuts-fr.png)

![Plusieurs vidéos dans Dropause](images/list-fr.png)

## Installer

1. Téléchargez l'installateur et ouvrez-le.
2. Windows peut afficher **« Windows a protégé votre ordinateur »**. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

Windows affiche ce message parce que Dropause n'est pas signé : un certificat de signature est un service payant. Ne téléchargez Dropause que depuis cette page. Si le Contrôle intelligent des applications est activé dans Windows 11, il peut bloquer les applications non signées sans proposer de continuer.

Pour retirer Dropause, passez par **Paramètres > Applications** dans Windows.

## Bon à savoir

- C'est une **bêta**. Dropause peut aussi créer une timeline pour DaVinci Resolve et Premiere Pro, mais cela n'a pas encore été vérifié dans ces logiciels.
- Dropause retire les silences. Il ne retire pas les « euh » ni les phrases répétées.
- Si une vidéo a plusieurs pistes audio, seule la première est utilisée.

## Vie privée

Vos vidéos restent sur votre ordinateur. Dropause ne les envoie nulle part.

## Licence

Dropause est gratuit pour un usage personnel ou professionnel, tous droits réservés : voir la [licence](LICENSE.txt), en anglais. Les vidéos que vous créez avec lui vous appartiennent.

Dropause utilise [FFmpeg](https://ffmpeg.org), un programme séparé sous licence LGPL version 3. Son code source est joint à chaque [release](https://github.com/zayqode/apps/releases). La parole est détectée par [Silero VAD](https://github.com/snakers4/silero-vad), sous licence MIT. Toutes les licences sont installées avec l'application, dans **À propos**.
