**Formattering af telefonnumre**  
I telefonnumre (kendes på at de begynder med "+") skal alt andet end plus og cifre fjernes.  
Alle telefonnumre skal begynde med "+" og landekode (d.v.s. E.164 format, men med obligatorisk plus, hvilket betyder maks. 15 cifre med plusset foran, 16 tegn i alt.)  
SIP-konti (Voip-numre der ringes fra) kan have to former:  
 1) Lytter: "L123456789", et anonymiseret nummer som mappes til lytterens telefonnummer af create_computer_listener og get_call_info. Længde 10 tegn inkl. "L". De første cifre efter "L" er telefonlandekode for den sal hvorfra nummeret blev oprettet.  
 2) Sal: "H45-1234", "H46-12345", "H298-123" (Sammensat af H for hall, telefonlandekode og postnummer)  
	Ved flere sale med samme postnummer sættes salens nummer eller bogstav efter, fx "H45-1234-2" eller "H46-12345-B". Maks. længde 16 tegn inkl. "H". (Med nordiske postnumre dog højst 11 tegn.)

**Tekstfelter**  
Alle tekstfelter (e-mail, navn, by, kommentar) er maks. 256 tegn i UTF8-format.

**Al tilgang til databasen skal ske gennem nedenstående SQL-procedure og -funktioner.**

**--- (DEBUG-FUNKTIONER)**  
call DEBUG_show_call_log("0",@key); #Se call-loggen for de sidste x døgn, 0 er i dag 
call DEBUG_show_all_callers(@key); #Se oprettede lyttere og telefoner der har ringet ind  
call DEBUG_show_new_accounts(); #Kø til oprettelse i Asterisk. OS-schedule tømmer tabellen efterhånden som de oprettes - inden for ét minut.  
call DEBUG_show_all_halls(@key); #Vis alle sale med teknisk ansvarlig  
call DEBUG_show_caller_event_log(1,@key); #Vis svar-events 1 dag tilbage  
call create_hall("45","8000","Ålborg","2","+4588703412","Test Testesen","test@test.æøå","+4511223355","test-tekst 1 æøå","test-tekst 2 æøå","Admin",@key); #Opretter sal, til evt. admin-interface  
call update_admin_comment("H45-1234","Admin's kommentar",@key); #Kommentar som ikke ses i salene, til evt. admin-interface.  

**--- VERIFY_HALL_LOGIN**  
 #For ikke at salene skal have to forskellige set brugernavne/kodeord, bruges det samme til web som til sip  
 #input: user-id, SHA-1 hash af en streng sammensat af pw efterfulgt af et mellemrum og user-id.  
select verify_hall_login("H45-8654","775ef83b86a41b6f8e5b986a76f0af9bdb68e4d5",@key);  
 #output: true/false  

**---GET_HALL_INFO**  
 #Kald denne for at få info om salen og kontaktpersonen til display på statussiden  
 #input: indlogget sal  
call get_hall_info("H45-8000-2",@key,@country_code,@zip,@city,@hall,@dialin,@name,@email,@phone,@comment);  
select @country_code,@zip,@city,@hall,@dialin,@name,@email,@phone,@comment;  
 #output  
   -- om salen: telefon-landekode, postnummer, by, sal-nummer (ofte tom streng), telefonnummer  
   -- om kontaktpersonen: navn, e-mail, telefon, kommentar (ofte tom streng)  

**---UPDATE_CONTACT**  
 #Kald denne fra den webside hvor info om kontaktpersonen kan opdateres, når ændringer skal gemmes.  
 #input: indlogget sal, kontaktpersonens navn, e-mail, mobilnummer, evt. kommentar  
update_contact("H45-8000-1","Test Testesen","test@test.æøå","+4511223355","User comment æøå",@key);  
 #output: intet  

**--- WRITE_CALL_LOG**  
 #Kald denne ved alle indgående opkald og hangups, også kald til numre der ikke eksisterer. Denne log er kun til statistik, evt. også på admin-side.  
 #input: caller, callee, aktivitet (call/hangup/etc.). Data skal være rå som de modtages fra AMI, så det ses hvis Asterisk ikke laver korrekt normalisering.  
call write_call_log("+4512345678","+4588801234","call",@key); -- Opkald fra telefonlytter   
call write_call_log("L4587654321","+4588801234","call",@key); -- Opkald fra SIP-lytter  
call write_call_log("H45-1234","+4588801234","call",@key);    -- Opkald fra sal  
 #output: intet  

**--- GET_CALL_INFO**  
 #Kald ved indgående opkald til en sal: få oplyst navn, nummer og opkaldstype  
 #input: telefonnummer eller SIP-konto der ringes fra; indlogget sal; tre eksempler herunder.  
 #(Indlogget sal kun af hensyn til debug/logning.)  
call get_call_info("H45-8654","H45-8654",@key,@e164,@name,@type);    # opkald fra sal  
call get_call_info("+4587654321","H45-2000",@key,@e164,@name,@type); # opkald fra telefon  
call get_call_info("L454425431","H45-8000",@key,@e164,@name,@type);   # opkald fra computer  
 #output: telefonnummer, navn, type (H=hall, P=phone, C=computer, E=error)  
select @e164,@name,@type;  

**--- RENAME_CALLER**  
 #Navngiv eller omdøb lytter  
 #input: telefonnummer, navn, indlogget sal (indlogget sal kun af hensyn til debug/logning)  
select rename_caller("+4512345678","Nyt navn her","H45-1000",@key);  
 #output: nyt navn  

**--- CREATE_COMPUTER_CALLER** (Er erstattet af create_computer_listener)

**--- CREATE_COMPUTER_LISTENER**  
 # opret computer-lytter, udsted SIP-konto og map til telefonnummer  
set @number = "+46123456789";       #lytterens telefonnummer fra webformular  
set @name = "Test Testson æøå";     #lytterens navn fra webformular  
set @email = "test@testson-se.abc"; #lytterens email fra webformular  
set @hall = "H46-67890-A";          #indlogget sal (benyttes for at afgøre land)  
set @mailtext = "Klik på\ndette link:"; #UTF8-tekst der vises i emailen før linket, "\n" er newline.  
call create_computer_listener(@number,@name,@email,@hall,@mailtext,@key);  
 # output; intet - schedule i OS opretter inden for ét minut SIP-konto i Asterisk, og sender mail.  

**--- GET_SIP_CREDENTIALS**  
 # En nyoprettet computer-lytter får af en OS-schedule tilsendt en mail indeholdene en URL med parameter.  
 # Ved klik på URL'en bliver han på en webside bedt om at indtaste sit telefonnummer. (Opdelt i to felter: landekode og telefonnummer. Udfyld landekode med værdi fra fra get_hall_info, dog så den kan ændres)  
 # Hvis der er match mellem URL-parameter og telefonnummer, viser en webside hans navn, telefonnummer, SIP-bruger og -kodeord.  
 # input: telefonnummer, URL-parameter  
 # OBS! telefonnummeret må ikke normaliseres i webinterfacet, da der også matches på delvist nummer (fx uden landekode) eller med skilletegn. To eksempler herunder.
call get_sip_credentials("+46123456789","1XO1Z08",@key,@phone,@name,@sip_id,@pass);  
call get_sip_credentials(" 12 34 56","2MDMXX",@key,@phone,@name,@sip_id,@pass);  
select @phone,@name,@sip_id,@pass;  
 # output ved match: telefonnummer, navn, sip-id, sip-pw  
 #   - ingen match: 4 x null (Webinterfacet spørger fx: "har du et andet nummer?")  

**--- RECOVER_PASSWORD**  
 # Sender mails til ansøger og til den emailadresse der er registeret for den teknisk ansvarlige  
 # Input: ansøgers navn, mobilnummer, e-mail; salens by, salens tlf-nummer, email-subject, email-tekst til teknisk ansvarlig, email-tekst til ansøger.  
select recover_password("Jens Jensen","50403020","jensen@mail.xyz","Lilleby","+4511223344","Xxxsal i {%1}","{%1} har aktiveret 'glemt kode' for salen med nummer {%4} som du er teknisk ansvarlig for. Han har telefon {%2} og e-mail {%3}.\n\nKoden er: {%5}\n","Du har aktiveret 'glemt kode' for salen med nummer {%1}. Koden er nu sendt i en e-mail til {%5}, som er den adresse der er registreret for den teknisk ansvarlige for denne sal. Han hedder {%3} og har telefon {%4}.\n\nBrugernavnet der skal bruges sammen med koden er {%2}.",@key);  
 # output ved match på salens tlf-nummer: true  
 #   - ingen match: false 

**--- SEARCH_HALL**  
 # Admin-funktion til at vise liste over sale og kontaktpersoner.
 # Input: søgestreng til afgrænsning af resultat, fx "H45", "88 32" eller "Peter". En tom streng returnerer alle sale.  
select search_hall("nummer eller tekst",@key);  
 # Output: et dato/tid-felt og otte tekstfelter for hver sal der matcher søgekriterier  

**--- UPDATE_ADMIN_COMMENT**  
 # Admin-funktion til at ændre admin-kommentar for en sal.  
 # Input: sip_id, kommentar  
select update_admin_contact("H45-1234","Ikke i brug pr. 1/1-2015",@key);  
 # Output: antal rækker opdateret, er 1 ved success, 0 ved fejl eller uændret tekst.  

**--- WRITE_CALLER_EVENT_LOG**  
 # Log svar-events.  
 # Input: salens sip-id, lytterens sip-id, event  
call write_caller_events_log("H45-1234","+4512345678","Keypress 1",@key);  
call write_caller_events_log("H45-1234","L123456789","Mute",@key);  
 # Output: intet  