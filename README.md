# UNMAPPED: Skills Bridge

Turns a young person's informal skills into a portable, explainable profile, with an honest view of how automation may affect their work. Built for the World Bank Youth Summit × Hack-Nation challenge.

- **Profile:** describe your experience in plain words and get skills matched to ISCO-08 occupations.
- **Risk view:** automation scores from Frey and Osborne (2013), adjusted for each country's labour market.
- **Policymaker view:** the same data at country level.
- **Country switch:** each country is one JSON file in `src/configs`, including its interface language.

## Run it

```sh
cd skills-bridge-global-main
npm install
npm run dev
```

Set `ANTHROPIC_API_KEY` to generate profiles and `YARNGPT_API_KEY` for speech. The About page explains the data sources and their limits.
