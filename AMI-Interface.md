Følgende er de AMI actions og events jeg forventer er nødvendige.
Jeg har kun testet med direkte i AMI interfacet, og ikke i Java API'et, men blot fundet navnene i Java API'et til de same Actions og Events.

**Actions:**
* ConfbridgeListAction
* Måske ConfbridgeListRoomsAction? (Lister alle aktive konferencer)
* ConfbridgeMuteAction
* ConfbridgeUnmuteAction

**Events:**
* ConfbridgeJoinEvent
* ConfbridgeLeaveEvent
* DtmfEvent


Jeg har ikke set i den gamle kode hvad du gør i dag, om du gør noget smartere, men jeg forestiller mig noget i den her stil:

Når websiden loades køres ConfbridgeListAction med "Conference" som parameter. Den returnerer alle deltagere i konferencen. Værdierne "CallerIDnum" og "Channel" gemmes, hvor CallerIDnum vises på websiden. (Der skal ikke laves normalisering af CallerIDnum i din koden da dette nummer allerede er normaliseret i Asterisk)
Jeg forestiller mig denne som en ekstra sikkerhed for at info på websiden er valide kunne køres f.eks. hver 5. eller 10. minut i tilfælde af at vi har misset en "ConfbridgeJoinEvent" eller "ConfbridgeLeaveEvent", så vil denne rydde op i listen.

ConfbridgeJoinEvent og ConfbridgeLeaveEvent abonneres på som realtime vil returnere når nogen joiner eller forlader en konference. I disse events skal vi (måske) bruge parameteren "Conference" for at matche join eller leave eventen til den specifikke conference, parameteren "Channel" for at matche det specifikke kald med det der bliver vist på websiden (denne skal også gemmes så den kan matches til når der skal mutes/unmutes/checkes dtmf), og parameteren "CallerIDnum" som er nummeret der skal vises på websiden.

ConfbridgeMuteAction og ConfbridgeUnmuteAction benyttes til at Mute og Unmute en lytter (når der trykkes på unmute knappen på websiden). Disse actions skal bruge "Conference" og "Channel" parametrene til at specificere hvilken konference og lytter der skal mutes.

DtmfEvent abonneres på som realtime vil returnere når nogen trykker på en tast på sin telefon.
Der vil komme to DtmfEvents hver gang en person trykker på en knap. Én der indeholder parameteren "Begin" når personen trykker på knappen, og én der indeholder parameteren "End" når personen slipper knappen. Vi skal kun checke på events med parameteren "End".
DtmfEvent returnerer også parameteren "Channel" som vi skal bruge til at matche til en bestemt lytter, og parameteren "Digit" hvor vi skal checke på om "Digit" er 1, så skal hånden rækkes op, og hvis "Digit" er 2 skal hånden rækkes ned.
Derudover skal hånden selv tages ned efter et fast interval ligesom det ser ud til det allerede er på test-siden i dag.
