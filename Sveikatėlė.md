# Kūrėjai
Projekto autoriai: Kauno Technologijos Universiteto Informacinių sistemų IFA-2/2 ir IFA-2/1 grupės studentai: Kornelija Daukintytė, Gabija Alianskaitė, Timonas Krasauskas, Titas Jermakovas ir Emilis Vaicieka.

# Projekto aprašymas
Sveikatėlė - internetinė aplikacija, skirta asmeninei sveikatos priežiūrai ir sveikatingumo propagavimui. Sistema suteikia naudotojui galimybę registruotis ir prisijungti prie sistemos, registruoti savo miego kokybę, atliekamas treniruotes, mitybos pokyčius, taip pat skaityti bendruomenės straipsnius, susijusius su sveikatingumo tematika.

# Techninis aprašymas
Šiai sistemai realizuoti pasirinkome .NET MVC (Model-View-Controller) karkasą. MVC užtikrina aiškų problemų atskyrimą, padalydamas programos logiką į tris tarpusavyje susijusius komponentus: modelį, kuriame pateikiami programos duomenys; vaizdą, kuriame naudotojui pateikiama naudotojo sąsaja, ir valdiklį, kuris tvarko naudotojo įvestį ir atitinkamai atnaujina modelį ir vaizdą. Toks atskyrimas pagerina taikomosios programos kodo bazės tvarkymą, mastelio keitimą ir testavimą. Sveikatingumo stebėjimo programai, kurioje duomenų tvarkymas, naudotojo sąveika ir pateikimas yra labai svarbūs aspektai, MVC užtikrina, kad kiekvienas komponentas gali būti kuriamas, keičiamas ir testuojamas nepriklausomai, todėl laikui bėgant palengvėja priežiūra ir atnaujinimai.

Pagrindinės įgyvendintos techninės užduotys:
1. Naudotojo registracija ir autentiškumo nustatymas:
* Vartotojai turėtų turėti galimybę užregistruoti paskyrą.
* Registruojantis turėtų būti reikalaujama pateikti pagrindinę informaciją.
* Naudotojai turėtų galėti saugiai prisijungti naudodami savo prisijungimo duomenis.

2.Treniruočių stebėjimas:
* Vartotojai turėtų turėti galimybę stebėti savo treniruotes, įskaitant pratimo tipą, intensyvumą.
* Sistema turėtų palaikyti įvairių tipų treniruotes, pavyzdžiui, kardio, jėgos ir lankstumo pratimus.
* Vartotojai turėtų galėti įvesti tokius rodiklius kaip svorį, pakartojimus ar serijas.
* Turėtų būti galimybė kurti ir išsaugoti pasirinktas treniruotes (pratimus).

3.Miego stebėjimas:
* Vartotojai turėtų turėti galimybę stebėti savo miego režimą, įskaitant bendrą miego laiką ir miego kokybę.
* Jie turėtų galėti įvesti tokius duomenis, kaip miego laikas, prabudimo laikas ir miego kokybės įvertinimą.

4.Meniu ir navigacija:

* Sistemoje turėtų būti patogus meniu ir navigacijos sistema, kad būtų galima lengvai pasiekti įvairias funkcijas.
* Navigacija turėtų būti intuityvi, su aiškiais pavadinimais.

5. Tinklaraščio įrašai:

* Sistemoje turėtų būti skiltis, kurioje būtų skelbiami tinklaraščio įrašai, susiję su sveikatingumu, mityba ir bendra savijauta.
* Vartotojai turėtų turėti galimybę skaityti tinklaraščio įrašus.

6. Motyvacinių frazių ratas
* Pradiniame puslapyje vartotojas gali išsukti ratą, kuris pateiks motyvacinę dienos frazę.

Nefunkciniai reikalavimai:
* Patikimumas. Programa turi būti pilnai suderinta ir ištestuota, tačiau galimos retos klaidos.
# Architektūra
Atidarius programą, inicializuojamas HomeController valdiklis, kuris atsakingas už pagrindinio meniu atvaizdavimą. Šiame valdiklyje vykdomas Index veiksmas, kuris atvaizduoja Index vaizdą su pagrindine svetaine, kurioje vartotojas gali naviguoti po skirtingas programos dalis. Paspaudus mygtuką "Prisijunk dabar", arba mygtuką "Register" viršutiniame dešiniajame meniu kampe, vykdomas AccountController valdiklis ir jo Register veiksmas, kuris atvaizduoja registracijos formą vartotojo paskyrai sukurti. Sėkmingai užsiregistravus arba prisijungus, AccountController vykdo Login veiksmą, kuris atvaizduoja prisijungimo formą ir autentifikuoja vartotoją. Pasirinkus "Miegas" mygtuką, inicializuojamas SleepController valdiklis, kuris vykdo Index veiksmą, kad atvaizduotų vartotojo miego stebėjimo duomenis. Naudotojas gali pridėti naujus miego įrašus arba peržiūrėti esamus. Paspaudus "Treniruotės" mygtuką, vykdomas WorkoutController valdiklis ir jo Create veiksmas, kuris atvaizduoja formą, leidžiančią vartotojui įvesti savo treniruotės duomenis. Po duomenų įvedimo ir pateikimo Create veiksmas taip pat saugo šiuos duomenis į duomenų bazę. Pasirinkus "Bendruomenė" mygtuką, inicializuojamas BlogController valdiklis, kuris vykdo Index veiksmą, kad atvaizduotų visus blogo įrašus. Vartotojas gali skaityti įrašus bei matyti jų turinį. Paspaudus "Dienos motyvacija" mygtuką pagrindiniame lange, vykdomas HomeController valdiklio SpinWheel veiksmas, kuris atvaizduoja sukimo ratą ir atsitiktinai parenka motyvacinę citatą vartotojui. Visos šios veiklos yra atvaizduojamos naudojant View komponentus, kurie pateikia vartotojui draugišką ir interaktyvų vartotojo sąsają. Model komponentai naudojami duomenų perdavimui ir apdorojimui.
# Testavimas
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/9b26206a-8bde-484b-a8e2-45e1ac0fe2ff)
# Vartotojo dokumentacija
Atsidarius internetinę aplikaciją, matomas pagrindinis puslapis be meniu, tačiau su prisijungimo ir registracijos mygtukais bei dienos citatos mygtuku:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/96466b16-eda2-4e2f-ac7f-f34bd5323234)

Norint prisijungti ar prisiregistruoti prie sistemos, naudotojas turi suvesti atitinkamus duomenis:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/382c0401-6a07-4345-a1ef-ff5d97a6c699)
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/5535010d-0914-4ee0-8fe6-f3ebe6f3d3be)

Prisijungęs prie sistemos vartotojas gali matyti meniu juostą, savo prisijungimo vardą ir turi galimybę atsijungti:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/215d6697-474c-46b5-a945-3fbb2847f49f)

Pagrindiniame lange pasirinkus mygtuką "Dienos motyvacija", perkeliama į naują langą, kuriama, paspaudus mygtuką "Sukti" atsitiktinai sugeneruojama motyvacinė citata:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/097f712b-46f2-4ede-ba22-18e11605915d)

Meniu juostoje pasirinkus "Treniruotės", vartotojas perkeliamas į treniruočių suvestinės langą, kur gali registruoti ir matyti savo treniruotes:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/47a77959-0883-4c80-8098-af31f00ce865)

Meniu juostoje pasirinkus "Miegas", vartotojas perkeliamas į miego suvestinės langą, kuriame gali registruoti savo miego kokybę nurodant datą, trukmę ir įvertinimą. Kiekvieną užregistruotą įrašą taip pat galima redaguoti ar pašalinti.
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/eb3f8417-43db-4475-853d-bf75519725cb)

Meniu juostoje pasirinkus "Bendruomenė" skiltį, vartotojas nukreipiamas į langą, kuriame turi galimybę matyti visus administratorių paskelbtus tinklaraščio įrašus, paspaudus ant betkurio iš jų, galima matyti visą įrašo turinį:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/69944fa8-8897-4b19-a1cb-da3b16debe2e)
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/1fbd0592-4ea2-4b52-a257-9e675ee63725)

Meniu juostoje pasirinkus "Apie mus" skiltį, rodoma informacija apie aplikacijos kūrėjus:
![image](https://github.com/alianskaite/Sveikatele/assets/163037661/c7c363f9-e9a8-4ea7-8a7b-bf229fb1a33a)

