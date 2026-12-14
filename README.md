# P9-billed-bugs

## État du dépôt

Ce dépôt ne contient pas de code applicatif consultable. Il versionne uniquement :

| Chemin | Type | Contenu |
| --- | --- | --- |
| `.vscode/settings.json` | fichier | port de l'extension Live Server de VS Code (5501) |
| `Billed-app-FR-Back` | gitlink (mode `160000`) | référence au commit `da878bc42dc19e45d8ada0fa7633d6bcc3a3be05` |
| `Billed-app-FR-Front` | gitlink (mode `160000`) | référence au commit `50415f7474d202e5736f94e031059eaaceec7c49` |

Les deux dossiers sont enregistrés comme des sous-modules git, mais le dépôt n'a **pas de fichier `.gitmodules`**. Git ne connaît donc pas l'URL des dépôts d'où viennent ces deux commits :

- après un `git clone`, les deux dossiers sont vides ;
- `git submodule update --init` échoue, faute d'URL.

Le code du back et du front n'est donc pas récupérable à partir de ce seul dépôt.

## Stack, installation, lancement, tests

Rien ne peut être documenté ici : le dépôt ne contient ni code source, ni `package.json`, ni tests. Ces informations se trouvent dans les deux dépôts référencés, qui ne sont pas accessibles depuis celui-ci.

## Variables d'environnement

Aucune dans ce dépôt.

## Comment réparer

Il faut disposer des dépôts qui contiennent les deux commits cités plus haut (par exemple les copies locales de l'auteur), puis choisir l'une des deux options.

**Option 1 — déclarer les sous-modules.** Publier chaque dépôt, puis ajouter à la racine un fichier `.gitmodules` :

```ini
[submodule "Billed-app-FR-Back"]
	path = Billed-app-FR-Back
	url = <URL du dépôt back>
[submodule "Billed-app-FR-Front"]
	path = Billed-app-FR-Front
	url = <URL du dépôt front>
```

Les commits `da878bc` et `50415f7` doivent exister dans les dépôts publiés. Le clonage complet devient alors :

```bash
git clone --recurse-submodules https://github.com/Oualid-coder/P9-billed-bugs.git
```

**Option 2 — intégrer le code directement.** Retirer les deux gitlinks de l'index, puis ajouter le contenu des deux dossiers comme des fichiers ordinaires (sans leur dossier `.git`).

## Points à confirmer

- L'URL des dépôts d'origine des deux sous-modules, et le fait que les commits référencés y soient bien publiés.
- Le contenu réel de l'application : il n'est pas lisible depuis ce dépôt, ce README ne le décrit donc pas.
