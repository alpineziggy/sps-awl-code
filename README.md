# sps-awl-code
sps code fir in liabn abfalterer siegfried und stricker max weil mir st no net gmocht hom

## Programme

### Blinklicht (`Blinklicht.awl`)
Lässt die LED an **A 0.0** blinken (0,5 s an / 0,5 s aus).

- **E 0.0** schaltet das Blinklicht ein (setzt Merker **M 10.0**)
- **E 0.1** schaltet es wieder aus (setzt M 10.0 zurück)
- **T 1** zählt die Leucht-Zeit, **T 2** die Pausen-Zeit. Wenn T 2 abgelaufen ist, starten beide Timer neu, so entsteht das Blinken.

Alternative: Wenn in der CPU der Taktmerker auf **MB 0** aktiviert ist, reicht `U M 10.0`, `U M 0.5`, `= A 0.0` (M 0.5 blinkt mit 1 Hz).
