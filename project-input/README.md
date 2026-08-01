# project-input

Ovdje ideš TI. Baci sve što si dobio izvana: brief od business analista,
bilješke s radionice, ChatGPT output, ponude, mailove, prepisku.
Bilo koji format, bez strukture — struktura je posao agenata.

Agenti NE mijenjaju tvoje fajlove. Nikad. Jedini fajl koji agent ovdje
piše je REGISTRY.md (popis pročitanog + sažetak).

Prazan folder je u redu — tada se ništa ne pita i ništa ne blokira.

Ako tvoji ulazni dokumenti već žive drugdje u projektu (npr. `ulazni dokumenti/`),
NE moraš ih seliti. Upiši ovdje jednu liniju s putanjom i time je odluka
zabilježena — inače `scripts/validate.sh` javlja FAIL, jer bi zapis
"project-input: empty" tada bio neistinit. Linija mora počinjati na samom
početku retka (bez uvlake), ovako — s pravom putanjom umjesto primjera:

    Input-location: ulazni dokumenti

Ako vanjskih ulaznih dokumenata stvarno nema, to je isto tako odluka i zapiši je:

    Input-location: none

Ta linija nije samo utišavanje validatora — agenti je poštuju. Product manager
ondje radi ingest, orchestrator to upisuje u Foundation blok, a /define-project
crta strateške docs iz tvojih dokumenata na toj putanji. REGISTRY.md svejedno
ostaje ovdje, u project-input/ — to je fiksno sidro sloja 0.
