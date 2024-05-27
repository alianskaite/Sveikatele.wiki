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