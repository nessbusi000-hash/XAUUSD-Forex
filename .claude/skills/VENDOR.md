# Skills versionnés — provenance et audit

Les skills de ce répertoire sont du **code tiers copié dans le dépôt**, pas des
dépendances résolues au démarrage. Ils sont chargés automatiquement par Claude Code à
chaque session, dans n'importe quel clone.

Leur périmètre d'autorité est défini au §1 de [`../../CLAUDE.md`](../../CLAUDE.md).
Résumé : ce sont des aides méthodologiques. Elles ne décident rien.

---

## Inventaire

| Skill | Source amont | Commit épinglé | Licence |
|---|---|---|---|
| `task-observer` | [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) | `407f624` (2026-12-04) | CC BY 4.0 — Eoghan Henn / rebelytics.com |
| `backtesting-frameworks` | [wshobson/agents](https://github.com/wshobson/agents) | installé via `npx skills add`, 2026-12-14 | voir dépôt amont |

### Pourquoi épingler

Une réinstallation au démarrage tirerait le `HEAD` amont, qui bouge. Entre la session
du 2026-08 et celle du 2026-12, `task-observer` a changé de structure — `SKILL.md`
est passé de la racine à `skills/task-observer/`, et le skill a gagné 7 581 lignes de
scripts qui n'existaient pas. Une resynchronisation automatique aurait importé ce
changement sans audit.

La copie versionnée est celle qui a été relue. Elle ne change que sur décision
explicite.

---

## Audit effectué (2026-12-14)

Sur `task-observer/scripts/` (11 scripts, 7 581 lignes) :

- [x] Aucun appel réseau (`curl`, `wget`, `/dev/tcp`, URL en dur)
- [x] Aucune élévation de privilèges (`sudo`)
- [x] Aucun `eval` ni décodage `base64`
- [x] Les seuls `rm -rf` portent sur des répertoires scratch créés par le script
      lui-même, sous `trap ... EXIT`

Audit par motif, pas lecture ligne à ligne des 7 581 lignes. Une relecture complète
reste à faire avant d'exécuter l'un de ces scripts sur des données réelles.

---

## Resynchronisation

La mise à jour est **manuelle et délibérée** :

```sh
git clone --depth=1 https://github.com/rebelytics/one-skill-to-rule-them-all /tmp/to
diff -r /tmp/to/skills/task-observer .claude/skills/task-observer
```

Relire le diff, refaire l'audit ci-dessus, puis copier et mettre à jour le commit
épinglé dans ce fichier.

---

## Hook SessionStart : délibérément absent

`task-observer` fournit `scripts/session-start-scan.sh` et son `SKILL.md` demande à
être invoqué au début de chaque session.

**Aucun hook `SessionStart` n'est câblé dans ce dépôt.** C'est une décision, pas un
oubli : le §1.3 de `CLAUDE.md` établit que l'auto-instruction d'un skill tiers ne fait
pas autorité, et que `task-observer` fonctionne en human-in-the-loop. Un hook
l'activerait automatiquement à chaque démarrage, ce qui est exactement le contraire.

L'installer demanderait une décision humaine explicite, tracée dans le journal de
recherche.
