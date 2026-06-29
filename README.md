# Humanizer - Skill til at omgå AI-detektorer

Omskriver AI-genereret tekst, så den kan omgå detektorer som Copyleaks.
Anvender 34 humaniserings-mønstre, herunder detektor-specifikke teknikker
udledt af reel sammenlignende testning.

## Installation

**Manuel installation (kun selve skill-filen)**

```bash
mkdir -p ~/.claude/skills/humanizerDansk
cp SKILL.md ~/.claude/skills/humanizerDansk/
```

## Brug

I Claude Code aktiveres skill'en sådan:
```
/humanizerDansk

[indsæt din tekst her]
```

Eller du kan bruge den direkte inde i Claude:
```
Klik på "<> Code" og hent det ned som Zip.
Gå til Claude og klik på "Customize Icon"
Klik på "Skills", og klik derefter på "Plus"-ikonet
Klik til sidst på "Upload a skill"
```

## Hvad den gør

- Fjerner 24 almindelige AI-skrivemønstre (oppustet sprog, tankestreger, vage kildeangivelser, indsmigrende indledninger m.m.)
- Anvender 10 teknikker til at omgå AI-detektorer, udledt af reel sammenlignende testning mod Copyleaks
- Udfolder sammentrækninger, bryder flydende du-konstruktioner og indfører naturlig grammatisk variation
- Tilføjer personlighed og stemme, så teksten lyder, som om et rigtigt menneske har skrevet den
