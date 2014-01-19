**Formattering af telefonnumre**  
I telefonnumre (kendes på at de begynder med "+") skal alt andet end plus og cifre fjernes.  
Alle telefonnumre skal begynde med + og landekode (d.v.s. E.164 format, men med obligatorisk plus)  
SIP-konti (Voip-numre der ringes fra) kan have to former:  
 1) Lytter: "#12345678", et anonymiseret nummer som mappes til deres telefonnummer af create_computer_caller og get_call_info.  
 2) Sal: "#45-1234", "#46-12345", "#298-123" (Cifre til venstre for "-" er telefonlandekode, de til højre er postnummer)  
	Ved flere sale i samme postnummer kan salene have numre eller bogstaver fx "#45-1234-10" eller "#46-12345-B".

**Registrering af indlogget sal**  
Der hvor indlogget sal er inputparameter, er det kun af hensyn til debug og statistik. Det har ingen betydning for funktionen.  

**Tekstfelter**  
Alle tekstfelter (e-mail, navn, by, kommentar) er maks. 256 tegn, UTF8.  

SQL:  

**--- (DEBUG-FUNKTIONER)**  
call DEBUG_show_call_log(@key); #Se call-loggen  
call DEBUG_show_all_callers(@key); #Se oprettede lyttere og telefoner der har ringet ind  
call DEBUG_show_new_accounts(); #Kø til oprettelse i Asterisk. OS-schedule tømmer tabellen efterhånden som de oprettes (schedule ikke i drift endnu).  
call DEBUG_show_all_halls(@key); #Vis alle sale med teksnisk ansvarlig  
call DEBUG_create_hall("#45-8654","Bryrup","+4588801234","Admin",@key);  
call DEBUG_create_contact("#45-8654","Peter A. F. æøå","paf@test.æøå","+4511223344","test-tekst 1 æøå","test-tekst 2 æøå",@key);  

**--- VERIFY_HALL_LOGIN**  
 #For ikke at salene skal have to forskellige set brurgernavne/kodeord, bruges det samme til web som til sip  
 #input: user-id, pw  
select verify_hall_login("#45-8654","49z2esrW/gxc",@key);  
 #output: true/false  

**--- WRITE_CALL_LOG**  
 #Kald denne ved alle indgående opkald og hangups, også kald til numre der ikke eksisterer. Loggen er kun til debug/statistik.  
 #input: caller, callee, aktivitet (call/hangup/etc.)  
call write_call_log("+4512345678","+4588801234","call",@key);  
 #output: intet  

**--- GET_CALL_INFO**  
 #Kald ved indgående opkald til en sal: få oplyst navn, nummer og opkaldstype  
 #input: telefonnummer eller SIP-konto der ringes fra; indlogget sal; tre eksempler herunder.  
call get_call_info("#45-8654","#45-8654",@key,@e164,@name,@type);    # opkald fra sal  
call get_call_info("+4587654321","#45-2000",@key,@e164,@name,@type); # opkald fra telefon  
call get_call_info("#55442543","#45-8000",@key,@e164,@name,@type);   # opkald fra computer  
 #output: telefonnummer, navn, type (H=hall, P=phone, C=computer, E=error)  
select @e164,@name,@type;  

**--- RENAME_CALLER**  
 #Navngiv eller omdøb caller  
 #input: telefonnummer, navn, indlogget sal  
select rename_caller("+4512345678","Nyt navn her","#45-1000",@key);  
 #output: nyt navn  

**--- CREATE_COMPUTER_CALLER**  
 # opret computer-lytter, udsted SIP-konto og map til telefonnummer  
set @number = "+46123456789";       #lytterens telefonnummer fra webformular  
set @name = "Test Testson æøå";     #lytterens navn fra webformular  
set @email = "test@testson-se.abc"; #lytterens email fra webformular  
set @hall = "#46-67890-A";          #indlogget sal  
call create_computer_caller(@number,@name,@email,@hall,@key);  
 # output; intet - schedule i OS opretter SIP-konto i Asterisk, og sender mail.  

**--- GET_SIP_CREDENTIALS**  
 # En nyoprettet computer-lytter får af en OS-schedule tilsendt en mail indeholdene en URL med parameter.  
 # Ved klik på URL'en bliver han på en webside bedt om at indtaste sit telefonnummer.  
 # Hvis der er match mellem URL-parameter og telefonnummer, viser en webside hans navn, telefonnummer, SIP-bruger og -kodeord.  
 # input: telefonnummer, URL-parameter  
 # OBS! telefonnummeret må ikke inputvalideres i webinterfacet, da der også matches på delvist nummer (fx uden landekode) eller med skilletegn.  
call get_sip_credentials("+46123456789","1XO1Z08",@key,@phone,@name,@sip_id,@pass);  
call get_sip_credentials(" 12 34 56","2MDMXX",@key,@phone,@name,@sip_id,@pass);  
select @phone,@name,@sip_id,@pass;  
 # output ved match: telefonnummer, navn, sip-id, sip-pw  
 #   - ingen match: 4 x null (Webinterfacet spørger "har du et andet nummer?")  
