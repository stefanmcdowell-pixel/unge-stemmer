# Unge stemmer – avatarer (Netlify)

Mappen inneholder:

- `public/index.html` – selve nettsiden
- `netlify/functions/api.mjs` – serverdelen: passord, lagring, AI-intervjuer og ChatGPT-stemmer
- `netlify.toml` og `package.json` – oppsett som Netlify leser automatisk

Siden **må** legges ut via GitHub. Dra-og-slipp («Netlify Drop») tar bare med nettsiden og ikke serverdelen.

## 1. Legg filene på GitHub

1. Gå til github.com/new og lag et nytt repository, for eksempel `unge-stemmer`. Velg **Private**.
2. Klikk **uploading an existing file**.
3. Pakk ut zip-filen på maskinen din. Dra *innholdet* i mappen `unge-stemmer` (mappene `public` og `netlify` og filene `netlify.toml`, `package.json` og `LES-MEG.md`) inn i GitHub-vinduet. Klikk **Commit changes**.

## 2. Koble til Netlify

1. Gå til app.netlify.com og velg **Add new site → Import an existing project → GitHub**. Velg repoet.
2. La «Build command» stå tom. Netlify finner resten selv. Klikk **Deploy**.

## 3. Legg inn passord og nøkler

Gå til **Site configuration → Environment variables → Add a variable** og legg inn:

| Navn | Hva | Hvor du får den |
|---|---|---|
| `ADMIN_PASSWORD` | Passordet de ansatte skal bruke. Velg et langt passord. | Du bestemmer selv |
| `ANTHROPIC_API_KEY` | AI-intervjuer, utkast og spørsmål til avataren | console.anthropic.com → API Keys |
| `OPENAI_API_KEY` | ChatGPT-stemmene (valgfri) | platform.openai.com → API keys |

Gå deretter til **Deploys → Trigger deploy → Deploy site**, så nøklene tas i bruk.

## 4. Test

- Åpne nettadressen. E4A-fortelleren legges inn automatisk første gang siden åpnes.
- Klikk **Logg inn for ansatte** og bruk passordet.
- Under **Rediger avatar → Stemme** kan du teste ChatGPT-stemmene. Onyx, Ash, Echo, Verse og Ballad er mannsstemmer. Juster gjerne instruksen, for eksempel «østlandsk», «litt roligere» eller «smilende». Trykk **Lagre**.
- Du kan også laste opp et ekte lydopptak (mp3 eller m4a, maks 5 MB).

## Godt å vite

- Publikum ser bare avatarer som er merket «Synlig for publikum». Intervjuer, utkast og redigering krever passord. Dette sjekkes på serveren, ikke bare i nettleseren.
- Innloggingen varer i 12 timer. Bytter du `ADMIN_PASSWORD`, blir alle logget ut.
- Opplest tekst lagres etter første avspilling, så hvert avsnitt bare koster én gang. Endrer du teksten eller stemmen, lages ny lyd.
- Tale-til-tekst i intervjuet virker i Chrome, Edge og Safari.
- Vil du bytte AI-modell, kan du legge inn `CLAUDE_MODEL` (utkast og intervju) og `CLAUDE_CHAT_MODEL` (spørsmål fra publikum). Standard er `claude-sonnet-5-5` og `claude-haiku-5-5`.
