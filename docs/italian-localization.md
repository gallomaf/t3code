# Italian localization

This branch adds **Italiano** to T3 Code for web, desktop and mobile. The desktop app uses
the web catalog for its main interface and a separate catalog for native menus and dialogs.
Both mobile clients share the mobile catalog.

The work builds on [MrWeb’s contribution](https://github.com/pingdotgg/t3code/pull/59679)
and earlier translations by [Ste-CipoDev](https://github.com/pingdotgg/t3code/pull/46730)
and [Lucenx9](https://github.com/pingdotgg/t3code/pull/38145). Codex assisted with translation
and catalog checks. This community draft still needs a visual review.

## Review a translation

Look up the English message in the relevant catalog and find its key in the Italian file.
Include the platform, screen, original text and suggested wording when reporting a problem.
For example, “Mobile, provider settings, Paste API key → Incolla API Key”.

| Interface          | English                                             | Italian                                             |
| ------------------ | --------------------------------------------------- | --------------------------------------------------- |
| Web and desktop UI | [en](../apps/web/src/i18n/translations/en.json)     | [it](../apps/web/src/i18n/translations/it.json)     |
| Native desktop     | [en](../apps/desktop/src/i18n/translations/en.json) | [it](../apps/desktop/src/i18n/translations/it.json) |
| Mobile             | [en](../apps/mobile/src/i18n/translations/en.json)  | [it](../apps/mobile/src/i18n/translations/it.json)  |

## Working glossary

| English                 | Italian                    | Example                                   |
| ----------------------- | -------------------------- | ----------------------------------------- |
| Settings                | Impostazioni               | Vai in Impostazioni                       |
| Environment             | Ambiente                   | Connetti un ambiente                      |
| Workspace               | Workspace                  | Il workspace del progetto                 |
| Thread                  | Thread                     | Apri il thread originale                  |
| Agent                   | Agente                     | Scegli un agente                          |
| Subagent                | Sottoagente                | Attività dei sottoagenti                  |
| Provider                | Provider                   | Aggiungi provider                         |
| Reasoning               | Ragionamento               | Livello di ragionamento                   |
| Permissions             | Permessi                   | Verifica i permessi                       |
| Background tasks        | Attività in background     | Un’attività in background                 |
| Background service      | Servizio in background     | Il servizio rimane attivo                 |
| Usage                   | Utilizzo                   | Utilizzo → Limiti                         |
| Sharing & access        | Condivisione e accesso     | Impostazioni → Condivisione e accesso     |
| Pairing link            | Link di abbinamento        | Revoca link                               |
| Sign in                 | Accedi                     | Accedi a T3 Connect                       |
| Sign out                | Esci                       | Disconnetti gli altri client              |
| API key                 | API Key                    | Inserisci l’API Key                       |
| Secret                  | Secret                     | Aggiungi un secret                        |
| Fallback model          | Modello di fallback        | Scegli un modello di fallback             |
| Snooze                  | Posticipa                  | Posticipa thread                          |
| Resume                  | Riprendi                   | Riprendi thread                           |
| Branch                  | Branch                     | Il branch locale                          |
| Commit                  | Commit                     | Crea un commit                            |
| Pull request            | Pull request               | Apri una pull request                     |
| Merge                   | Merge                      | Esegui il merge                           |
| Worktree                | Worktree                   | Elimina worktree                          |
| Repository              | Repository                 | Il repository                             |
| Diff                    | Diff                       | Apri diff                                 |
| Source control & issues | Controllo sorgente e issue | Impostazioni → Controllo sorgente e issue |
| Issue                   | Issue                      | Caricamento delle issue                   |
| Prompt                  | Prompt                     | Due prompt                                |
| Token                   | Token                      | Un token di accesso                       |

## Review checklist

- Address the reader as _tu_. Use short verbs on buttons and match menu names in instructions.
- Keep loanwords invariant in Italian plurals, as in _i thread_, _le API Key_ and _i secret_.
- Preserve commands, variable names, placeholders and markup. Check plural forms with 0, 1 and 2.
- Check narrow screens and confirm that warnings explain what changes and what stays available.
- Test manual language selection and system detection with both it-IT and it-CH.
- Run `vp run i18n:check` from the repository root. See the [translation guide](internals/14_i18n.md)
  for catalog generation and the message format.
