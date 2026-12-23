# AGENTS.md — mac-autoupdate-remover

Bendros instrukcijos visiems AI agentams (**Claude Code**, **Codex**, **Antigravity**), dirbantiems su šiuo projektu.

## Projekto tikslas
macOS `zsh` įrankis, kuris sustabdo **Microsoft AutoUpdate (MAU)** ir **perkelia** jo failus į atsarginės kopijos katalogą (`~/MAU-backup-YYYYMMDD-HHMMSS`), kad pakeitimą būtų galima atkurti. Office licencijavimo komponentas paliekamas nepaliestas.

## Pagrindiniai failai
- `remove-mau.sh` — pagrindinis scenarijus (`zsh`, vykdomas su `sudo zsh remove-mau.sh`).
- `README.md` — naudojimo, atšaukimo (Undo) ir pastabų dokumentacija.

## Patikros ir taisyklės
- **Sintaksės patikra prieš užbaigiant:** `zsh -n remove-mau.sh`
- **Nieko nevykdyti su `sudo` ir netrinti sistemos failų** be aiškaus naudotojo patvirtinimo.
- **Išlaikyti grįžtamumą (reversible):** scenarijus turi *perkelti* (`mv`) į backup katalogą, o ne ištrinti (`rm`).
- **Necommit'inti ir nepush'inti** be naudotojo leidimo.
- Pakeitus `remove-mau.sh` perkeliamų failų sąrašą, atnaujinti ir `README.md`.

## Bendro darbo tvarka (T3 Code)
1. **Plan:** prieš keičiant kodą, pirmiausia pateikti trumpą planą (`Plan mode`).
2. **Execute:** keisti tik tai, kas suderinta, patikrinti su `zsh -n remove-mau.sh`.
3. **Review:** kitas agentas peržiūri `git diff` *read-only* režimu.
