# Templates n8n pour PME

Trois modèles de workflow n8n, en JSON, avec Claude : tri des e-mails entrants, relance des devis, relance des factures impayées. La bibliothèque complète, avec dix modèles, est sur <https://waimia.com/ressources/templates-n8n>.

## Contenu

| Fichier | Ce que fait le workflow |
| --- | --- |
| `templates/tri-emails-claude.json` | Classe les e-mails entrants avec Claude, prépare un brouillon Gmail, n'envoie rien. |
| `templates/relance-devis.json` | Relance les devis à J+3 puis J+7 et s'arrête dès que le client répond. |
| `templates/relance-factures-impayees.json` | Repère les factures échues, fait rédiger un brouillon de relance par Claude selon le palier. |

## Avertissement

**Ces modèles n'ont pas été exécutés sur vos comptes.** Ils sont à importer puis à adapter : identifiants, comptes, noms de colonnes, adresses et consignes. Lancez une exécution manuelle sur une donnée de test et lisez la sortie de chaque nœud avant d'activer un workflow. Aucun identifiant ni clé d'API n'est fourni dans les fichiers.

## Importer un modèle dans n8n

1. Dans n8n, créez un workflow, ouvrez son menu et choisissez « Import from File ».
2. Sélectionnez le fichier JSON, puis rattachez vos propres identifiants aux nœuds concernés (Gmail, Google Sheets, clé d'API Anthropic dans un identifiant de type Header Auth, en-tête `x-api-key`).
3. Remplacez les valeurs d'exemple (identifiant de la feuille, noms de colonnes), lancez une exécution manuelle, puis activez.

## Gestion des erreurs

Les appels à Claude peuvent échouer (limite de débit, plafond de dépense, clé révoquée). Branchez un workflow d'erreur : voir <https://waimia.com/blog/workflow-erreur-n8n-ia>.

## Besoin d'aide

Waimia installe ces workflows sur vos comptes : <https://waimia.com/services/automatisation-n8n>.

## Licence

MIT. Voir ci-dessous.

```
MIT License

Copyright (c) 2026 Waimia

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
