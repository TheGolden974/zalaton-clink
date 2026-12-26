# Zalaton pour Clink

Le dictionnaire du **Zalaton**, une langue inventée, pour le clavier iOS [Clink](https://apps.apple.com/app/id6776381848).

## Installer

1. Dans Clink : **General → Repositories**, puis ajouter l'adresse de ce dépôt.
2. Ouvrir **Languages** : le Zalaton est dans **Community**.
3. Il faut une disposition de clavier avec les lettres `ı ă ĕ ĭ ŏ ŭ` : elle se règle dans **Customize → Layout**.

## Contenu

| Fichier | Rôle |
|---|---|
| `source/zalaton.txt` | les mots et leurs formes, avec leur fréquence |
| `source/zalaton.sentences.txt` | les phrases qui servent à deviner le mot suivant |
| `Lexicons/zalaton.clex` | le dictionnaire lu par Clink |
| `Lexicons/zalaton.cngm` | la prédiction du mot suivant |
| `Lexicons/zalaton.emoji.json` | les emojis proposés |

Ces fichiers sont produits automatiquement à partir du dictionnaire du site : une correction faite ici à la main serait écrasée.

## Licence

Les outils (`build-pack.py`, `tools/`, `platforms.json`, `.github/workflows/release.yml`) viennent de [clink-language-packs](https://github.com/anti-ltd/clink-language-packs), sous [Clink Community Assets License](LICENSE-CLINK.md). Seule modification : l'étape des tests internes est retirée de `release.yml`.
