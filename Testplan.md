Testcase ID: TC-001  
Test Navn: Registrering  
Test Beskrivelse: Test at en bruger kan registrere sig med gyldige oplysninger.  
Testdata: Email, Password  
Forventet resultat: Brugeren oprettes korrekt i systemet.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  
  
Testcase ID: TC-002  
Test Navn: Login  
Test Beskrivelse: Test at en eksisterende bruger skal skrive OTP.  
Testdata: Email, Password  
Forventet resultat: Brugeren logger ind og sendes til OTP siden.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-003  
Test Navn: Login med OTP  
Test Beskrivelse: Test at en eksisterende bruger kan logge ind med OTP.  
Testdata: Email, Password, OTP  
Forventet resultat: Brugeren logger ind med OTP og sendes til forsiden.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  
  
Testcase ID: TC-003  
Test Navn: Login med OTP  
Test Beskrivelse: Test at en eksisterende bruger kan logge ind med OTP.  
Testdata: Email, Password, OTP  
Forventet resultat: Brugeren logger ind med OTP og sendes til forsiden.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-004  
Test Navn: Privacy endpoint  
Test Beskrivelse: Test at en eksisterende admin kan tilgå /home/privacy.  
Testdata: Admin konto  
Forventet resultat: Adminen kan tilgå siden.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-005  
Test Navn: Cooldown ved loginforsøg    
Test Beskrivelse: Test at en eksisterende bruger bliver udelukket i 5 minutter ved tre fejlet login forsøg.  
Testdata: Email, Password  
Forventet resultat: Brugeren kan ikke logge ind indenfor de næste 5 minutter.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-006  
Test Navn: HTTPS  
Test Beskrivelse: Test at hjemmesiden står som sikker med https.  
Testdata: Browser  
Forventet resultat: Siden gør brug af HTTPS.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-007  
Test Navn: Linux setup  
Test Beskrivelse: Test at webapplication kan køre på linux.  
Testdata: Server  
Forventet resultat: Hjemmesiden fungere som på samme måde som lokal test.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-008  
Test Navn: Adgangskodekrav   
Test Beskrivelse: Test at en ny bruger skal opfylde krav for adgangskode.  
Testdata: Email, Password  
Forventet resultat: En bruger kan ikke oprettes uden at overholde alle adgangskodekrav.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  

Testcase ID: TC-009  
Test Navn: Ugyldig bruger   
Test Beskrivelse: Test om en bruger kan logge ind, hvis mailen ikke findes.  
Testdata: Email, Password  
Forventet resultat: Brugeren kan ikke logged ind på.  
Faktisk resultat: ______________  
Godkendt: [Ja/Nej]  
