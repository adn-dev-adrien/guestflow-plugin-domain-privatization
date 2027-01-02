# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## reservations

- `domain-privatization` — one fiche privatizes the whole domain: every property priced and blocked (occupied or blocked only), extra beds, tourist tax per official property, resources closed except to the event guest app (plugin `domain-privatization`). Code: `server/src/plugins/domain-privatization/`.
- `multi-property-stays` — privatization entered from the « Logement » field, several properties on one fiche (« Plusieurs logements »), options, cleaning and caution per property, the mandatory « Forfait privatisation » option, the departure proposed from the minimum stay (plugin `domain-privatization`). Code: `server/src/plugins/domain-privatization/`.
- `composed-stay-shared-options` — on a composed fiche: stay-wide articles (« Commune à tout le séjour ») shown once in « Options du séjour », one card per property, doubles/singles typed per property in its « Linge de lit » line; titles enlarged app-wide (`sectionHeader`, `subsectionHeader`). Code: `server/src/domains/reservations/models/pricingInputModel.js`, `client/src/components/reservation/ExtrasSection.jsx`.
- `composed-stay-solo-parity` — a composed fiche prices each property for the people placed there (surcharge included, shown per property on the fiche and the PDF, offerable), bills early arrival / late departure property by property, never judges the lead property's beds, and a refused save always has a way out (« Forcer l'enregistrement », « Quitter sans enregistrer »). Code: `server/src/plugins/domain-privatization/pricing.js`, `client/src/pages/ReservationPage.jsx`.
- `composed-stay-guest-lifecycle` — a converted privatization or multi stay lives as a reservation of its lead property: breakfast ordered for the whole party on one line, lines the guest app sells scoped like the fiche's, free units under the composed keys, the stay named « Le domaine » in the app and its notifications, the stay's caution in e-mails and when received, each option once and no privatization fee in e-mail lists, « à La Granja et Estiva ».
- `composed-stay-party-per-property` — on a composed fiche: the party split by hand per property from « Plan de couchage » (Adultes / Enfants / Bébés counters bounded by the property's beds), « Reste à placer » at the top of the plan, « Répartir automatiquement » gives the placement back to the server; the bed line reads « Couchages possibles ». Status: Implemented.
