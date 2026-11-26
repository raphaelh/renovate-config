# renovate-config

Configuration Renovate partagée par les dépôts publics de raphaelh.

Chaque dépôt n'a qu'un `renovate.json` :

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>raphaelh/renovate-config"]
}
```

- Délai de 7 jours avant de proposer une nouvelle version (sauf mises à jour de sécurité).
- Minor et patch groupés et fusionnés automatiquement, sauf versions 0.x.
- Majors jamais fusionnées automatiquement.

L'automerge n'est sûr que si un ruleset exige les checks de CI sur la branche principale.
Un dépôt sans CI ajoute une règle qui désactive l'automerge :

```json
"packageRules": [{ "matchPackageNames": ["*"], "automerge": false }]
```

Les dépôts privés utilisent Dependabot.
