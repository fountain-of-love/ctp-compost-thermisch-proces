Compost Thermisch Proces (CTP) – Technisch Conceptdocument

Prepared by: Yves Langeraert with Enigma

⸻

1. Inleiding

Het Compost Thermisch Proces (CTP) is een modulair, laagtemperatuur warmtesysteem dat biologische warmte uit gecontroleerde compostering omzet naar bruikbare thermische energie. Het systeem is ontworpen voor landbouwbedrijven, glastuinbouw, lokale warmtenetten, buurten, cohousingprojecten en circulaire hubs die zowel warmte als hoogwaardige compost willen produceren.

CTP vult het schaalgat tussen kleinschalige tuincompost en grootschalige biogasinstallaties, met een focus op:
	•	lage-temperatuur warmte (50–65°C)
	•	bodemverbetering en koolstofopslag
	•	lokale verwerking van organische reststromen
	•	minimale infrastructuur en arbeid
	•	continue warmtelevering via sequentiële reactoren

⸻

2. Technische Werking

2.1 Biologische warmteproductie

Tijdens aërobe compostering genereren micro-organismen warmte door oxidatie van organisch materiaal. De temperatuur stijgt tot 55–65°C in een goed samengestelde massa met optimale verhouding:
	•	C/N ratio: 20–35
	•	Vochtgehalte: 50–60%
	•	Structuur: houtchips/vezels voor beluchting
	•	Zuurstofvoorziening: 5–15% O₂ via gecontroleerde beluchting

2.2 Warmtewinning

Warmte wordt onttrokken via geïntegreerde warmtewisselaars:
	•	spiraalbuizen in de kern van de massa
	•	wand-warmtewisselaars in vaste reactorsilo’s
	•	vloerslangen onder de reactor

Het water circuleert via een pomp naar een buffervat (5–50 m³) dat de warmte stabiliseert.

2.3 Beluchting en sturing

Het proces wordt actief gestuurd via:
	•	O₂- en CO₂-sensoren
	•	temperatuursondes op 3–5 dieptes
	•	regelbare blowers (50–150 W)
	•	automatische sturing (PLC/IoT)

Deze sturing zorgt voor constante temperatuur, optimale microbiële activiteit en veilige warmteproductie.

⸻

3. Systeemarchitectuur: van batch naar continu

3.1 Één reactor = batch (8–12 weken)

Elke reactor produceert warmte over 4–12 weken, afhankelijk van:
	•	samenstelling
	•	vochtbeheer
	•	beluchting
	•	warmte-afname

3.2 Continue levering via sequentiële reactoren

Om continue warmteproductie te garanderen, wordt gewerkt met 2–4 parallelle reactoren.

Voorbeeld (4 reactoren):
	•	R1: piekfase (week 1–4)
	•	R2: piekfase (week 5–8)
	•	R3: piekfase (week 9–12)
	•	R4: piekfase (week 13–16)

→ Altijd 1 of 2 reactoren in piektemperatuurzone.

3.3 Buffering en distributie

Een thermische buffer vangt fluctuaties op en garandeert constante uitgaande temperatuur.

Componenten:
	•	buffervat 5–50 m³
	•	circulatiepomp
	•	kleppen voor reactorselectie

→ De installatie functioneert als een micro-warmtecentrale.

⸻

4. Warmte-output en prestaties

4.1 Energieproductie per m³
	•	300–700 kWh per m³ compost
	•	30–70°C wateruitgang afhankelijk van ontwerp

4.2 Voorbeelden

50 m³ reactor: 15.000–35.000 kWh per cyclus
4× 50 m³ modules (continue): 60.000–140.000 kWh/jaar

4.3 Temperatuurprofiel
	•	Piek: 55–65°C
	•	Stabiel plateau: 50–60°C (4–12 weken)

→ Perfect voor lage-T toepassingen (vloerverwarming, sanitair, kassen, droogprocessen).

⸻

5. Arbeid & OPEX

5.1 Arbeid per cyclus
	•	Invoer & mengen: 1–3 uur
	•	Monitoring: 3–10 min/dag of automatische sturing
	•	Keren: 0–1 uur (systeemafhankelijk)
	•	Uitname: 1–2 uur

5.2 Jaarlijkse arbeidskost
	•	3–10 uur per jaar
	•	Loonkost: €100–€800 per jaar

5.3 Vergelijking

CTP: zeer laag → vergelijkbaar met warmtepomp en lager dan pelletketel.

⸻

6. Modulair Ontwerp & Schalen

Modules
	•	10 m³ — kleine boerderij/atelier
	•	30–50 m³ — glastuinbouw, cohousing, wijk
	•	50–150 m³ — bedrijventerrein, circulair knooppunt
	•	4× modules → continue warmte

Sleutelvoordelen
	•	schaalbaar
	•	plug-and-play
	•	lage CAPEX (5.000–150.000 €)
	•	geen hogedrukkamers of verbranding
	•	minimale vergunningseisen

⸻

7. Outputproducten (meervoudige waarde)

7.1 Warmte

Laagtemperatuur warmtenet, kasverwarming, vloerverwarming, warm water.

7.2 Compost
	•	bodemverbetering
	•	koolstofopslag
	•	waterretentie
	•	mogelijk carbon credits

7.3 Lokale verwerking
	•	minder GFT-transport
	•	lokale reststromen circulair maken

⸻

8. Integratie met andere systemen

Mogelijke koppelingen
	•	zonneboilers → piekverhoging
	•	warmtepomp → hogere temperaturen
	•	windenergie → pompen/ventilatie
	•	warmtenetten → wijkverwarming
	•	seizoensbuffers → winterautonomie

⸻

9. Veiligheid en risicobeheer
	•	geen explosierisico
	•	geen verbranding, geen rookgassen
	•	lage druk, lage spanning
	•	gecontroleerde microbiële activiteit
	•	automatische shut-offs bij overtemperatuur

⸻

10. Technische Samenvatting
	•	Warmteproductie: 50–65°C
	•	Energie-output: 300–700 kWh/m³ per cyclus
	•	Capaciteit: 10–150 m³ per module
	•	Continuïteit: 2–4 reactoren sequentieel
	•	Arbeid: 3–10 u/jaar
	•	CAPEX: €5.000–€150.000
	•	Primary use: lage-T warmte + circulaire valorisatie

⸻

11. Conclusie

Het Compost Thermisch Proces is een innovatieve, robuuste en economisch haalbare technologie voor duurzame warmtelevering op kleine en middelgrote schaal. De combinatie van warmteproductie, compostkwaliteit en lokale kringloopwerking maakt het uniek in de markt. Dankzij het modulaire ontwerp, lage OPEX en continue leveringsmogelijkheid is het een ideale technologie voor toekomstige circulaire energie- en landbouwsystemen.

⸻

Volgende stap: pitch voor investeerders en een high level business model.