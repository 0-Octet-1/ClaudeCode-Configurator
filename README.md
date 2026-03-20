# ClaudeCode Configurator

**Generateur visuel de configuration pour [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (VS Code)**

Un outil web single-file (HTML/CSS/JS) qui permet aux developpeurs de configurer visuellement l'ensemble de l'environnement Claude Code, de previsualiser les fichiers generes en temps reel, et d'exporter une archive `.zip` prete a etre decompressee a la racine de leur projet.

![Version](https://img.shields.io/badge/version-2.0-blue)
![Claude Code](https://img.shields.io/badge/Claude_Code-2026-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Pourquoi cet outil ?

Claude Code repose sur un ecosysteme de fichiers de configuration (`.claude/`, `CLAUDE.md`, `.mcp.json`...) dont la documentation est riche mais dispersee. Les erreurs courantes incluent :

- **Mauvais chemins de fichiers** (`.mcp.json` a la racine, pas dans `.claude/`)
- **Permissions trop larges** (`Bash` autorise sans restriction = acces shell total)
- **Secrets commites** dans `settings.json` au lieu de `settings.local.json`
- **Rules sans ciblage** `paths:` qui surchargent le contexte inutilement
- **Hooks avec de fausses variables** (`$CLAUDE_FILE_PATH` n'existe pas - les hooks recoivent du JSON sur stdin)

**ClaudeCode Configurator** resout ces problemes en generant des fichiers conformes a la specification officielle, avec un systeme d'audit integre qui detecte et corrige ces erreurs.

---

## Fonctionnalites

### 7 onglets de configuration

| Onglet | Fichier(s) genere(s) | Description |
|--------|----------------------|-------------|
| **Accueil** | - | Schema d'architecture interactif + guide d'utilisation |
| **General & CLAUDE.md** | `CLAUDE.md` | Instructions projet (build, style, architecture). 3 templates inclus |
| **Settings & Permissions** | `.claude/settings.json` | Mode de permission, rules allow/deny, env vars, toggles |
| **Rules Designer** | `.claude/rules/*.md` | 10 presets (OWASP, TypeScript, tests...) + regles custom avec ciblage glob |
| **Commands & Skills** | `.claude/commands/*.md` + `.claude/skills/*/SKILL.md` | 5 presets de slash commands + systeme Skills moderne |
| **MCP Servers** | `.mcp.json` | 6 presets (GitHub, PostgreSQL, Brave, Context7...) avec vrais noms de packages |
| **Hooks** | `.claude/settings.json` + `.claude/hooks/*.sh` | Scripts auto (Prettier, ESLint, tests) avec parsing JSON stdin correct |

### Systeme d'audit integre

Un analyseur de configuration qui detecte **25+ problemes** regroupe en 4 niveaux :

- **Critique** : secrets en clair, bypassPermissions, Bash sans restriction
- **Amelioration** : CLAUDE.md trop long, pas de deny rules, rules sans ciblage
- **Suggestion** : sections manquantes, commands sans $ARGUMENTS, pas de MCP
- **Bonne pratique** : imports @fichier detectes, OWASP active

Score visuel /100 avec anneau SVG anime + suggestions de correction actionables.

### Autres fonctionnalites

- **Preview en temps reel** : arborescence + contenu de chaque fichier dans le panneau droit
- **Persistence localStorage** : votre configuration survit au rafraichissement de page
- **Import de ZIP existant** : chargez une config `.claude/` existante pour l'auditer et l'ameliorer
- **Protection XSS** : toutes les interpolations utilisateur sont echappees via `esc()`
- **Export ZIP** : archive prete a decompresser a la racine du projet

---

## Utilisation

### Option 1 : Directe (recommandee)

1. Telechargez `ClaudeCode-Configurator.html`
2. Ouvrez-le dans votre navigateur
3. Configurez via les onglets
4. Cliquez **"Generer .zip"**
5. Decompressez a la racine de votre projet

### Option 2 : Cloner le repo

```bash
git clone https://github.com/0-Octet-1/ClaudeCode-Configurator.git
# Ouvrir ClaudeCode-Configurator.html dans le navigateur
```

### Option 3 : Auditer une config existante

1. Zippez votre dossier `.claude/` + `CLAUDE.md` + `.mcp.json`
2. Cliquez **"Importer .zip"**
3. L'audit s'ouvre automatiquement avec les suggestions

---

## Arborescence generee

```
mon-projet/
├── CLAUDE.md                          # Instructions principales (ou .claude/CLAUDE.md)
├── .mcp.json                          # Serveurs MCP (GitHub, DB, Search...)
└── .claude/
    ├── settings.json                  # Permissions, env, hooks
    ├── settings.local.json            # (optionnel) Surcharge personnelle
    ├── .gitignore                     # (optionnel) Exclut settings.local.json
    ├── rules/
    │   ├── security-owasp.md          # Regles OWASP Top 10
    │   ├── style-typescript-strict.md # Typage strict
    │   ├── quality-tests-required.md  # Tests obligatoires
    │   └── ...                        # Presets + regles custom
    ├── commands/
    │   ├── commit.md                  # /commit - Message conventionnel
    │   ├── review.md                  # /review - Revue de code
    │   └── ...
    ├── skills/
    │   └── deploy/
    │       └── SKILL.md               # Skill moderne avec frontmatter complet
    └── hooks/
        ├── format-prettier.sh         # Auto-format PostToolUse
        ├── lint-eslint.sh             # Auto-lint PostToolUse
        └── auto-test.sh              # Auto-test PostToolUse
```

---

## Bonnes pratiques Claude Code

### CLAUDE.md

- **Gardez-le sous 200 lignes** : au-dela, l'adherence diminue
- **Incluez toujours** : commandes build/test, style de code, arborescence
- **Utilisez les imports** `@chemin/fichier` pour deleguer les details
- **Placez-le a la racine** du projet (recommande) ou dans `.claude/`

### Settings & Permissions

- **Ne jamais** utiliser `bypassPermissions` en production
- **Toujours** definir des regles `deny` (au minimum `rm -rf`, `sudo`, `curl | bash`)
- **Restreindre Bash** : `Bash(npm run *)` au lieu de `Bash` tout court
- **Secrets** dans `settings.local.json` (non commite), jamais dans `settings.json`
- **Mode CI/CD** : utilisez `dontAsk` avec des rules allow explicites

### Rules

- **Toujours cibler avec `paths:`** pour charger les regles contextuellement
- **Preferer les presets** pour les regles courantes (securite, style, tests)
- **Organiser par theme** : `security-*.md`, `style-*.md`, `quality-*.md`

### Commands vs Skills

| Aspect | Commands (legacy) | Skills (moderne) |
|--------|-------------------|-------------------|
| Format | `.claude/commands/nom.md` | `.claude/skills/nom/SKILL.md` |
| Frontmatter | `description` uniquement | `name`, `description`, `model`, `argument-hint`, `user-invocable`, `allowed-tools` |
| Fichiers support | Non | Oui (reference.md, scripts/, etc.) |
| Recommandation | Pour les commandes simples | Pour les workflows complexes |

### MCP Servers

Les vrais noms de packages npm :

| Serveur | Package |
|---------|---------|
| GitHub | `@modelcontextprotocol/server-github` |
| Filesystem | `@modelcontextprotocol/server-filesystem` |
| PostgreSQL | `@modelcontextprotocol/server-postgres` |
| Brave Search | `@modelcontextprotocol/server-brave-search` |
| Puppeteer | `@modelcontextprotocol/server-puppeteer` |
| Context7 | `@upstash/context7-mcp@latest` |

### Hooks

- Les hooks recoivent du **JSON sur stdin** (pas des variables d'environnement)
- Le JSON contient : `tool_name`, `tool_input` (avec `file_path`), `session_id`
- Utilisez des **scripts shell** qui parsent le JSON avec `grep` ou `jq`
- Exit code `0` = succes, `2` = erreur bloquante (message dans stderr)

---

## Stack technique

- **HTML/CSS/JS** : Single file, zero dependance serveur
- **Tailwind CSS** (CDN) : Design system
- **JSZip** (CDN) : Generation d'archives
- **FileSaver.js** (CDN) : Telechargement de fichiers
- **Inter + JetBrains Mono** (Google Fonts) : Typographie

---

## Contribuer

Les contributions sont bienvenues. Points d'amelioration identifies :

- [ ] Syntaxe highlighting dans le preview (JSON, YAML, Markdown)
- [ ] Generation d'agents custom (`.claude/agents/`)
- [ ] Drag & drop pour l'import (en plus du bouton)
- [ ] Mode clair / theme toggle
- [ ] Export vers clipboard (copier les fichiers individuellement)
- [ ] Templates CLAUDE.md supplementaires (Rust, Go, Java, Mobile)

---

## Licence

MIT - [Gregory Le Terte](https://gregory.leterte.fr)

---

> Construit avec Claude Code. Documente par Claude Code. Configure par ClaudeCode Configurator.
