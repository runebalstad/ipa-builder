# ipa-builder

Privat byggerepo for **Skiftplan**. Det finnes bare for å lage iPhone-appen til sidelasting.

iPhone-apper kan bare bygges med Xcode på en Mac. Skiftplan utvikles på Linux, så koden ble lagt
her for å bruke GitHubs Mac-maskiner.

## Hva den gjør
1. Jobben **iPhone-app (usignert IPA)** (`.github/workflows/ios.yml`) kjører på `macos-latest`.
2. Telefonversjonen (`mobile/`, Capacitor) synkes til Xcode-prosjektet og bygges uten signering.
3. Resultatet pakkes som `Skiftplan-<versjon>-ios-usignert.ipa` og lastes opp som artefakt.

## Installere på iPhone
Med [SideStore](https://sidestore.io) eller [AltStore](https://altstore.io): åpne `.ipa`-filen i appen.
Den signeres da med din egen gratis Apple-ID. Med gratis Apple-ID må appen fornyes hver 7. dag
(SideStore/AltStore gjør det automatisk når telefonen er koblet til).

Selve appen, kildekoden og nedlastingene får sitt eget repo: `runebalstad/skiftplan`.
