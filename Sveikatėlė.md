# Kūrėjai
Projekto autoriai: Kauno Technologijos Universiteto Informacinių sistemų IFA-2/2 ir IFA-2/1 grupės studentai: Kornelija Daukintytė, Gabija Alianskaitė, Timonas Krasauskas, Titas Jermakovas ir Emilis Vaicieka.

# Projekto aprašymas
Sveikatėlė - internetinė aplikacija, skirta asmeninei sveikatos priežiūrai ir sveikatingumo propagavimui. Sistema suteikia naudotojui galimybę registruotis ir prisijungti prie sistemos, registruoti savo miego kokybę, atliekamas treniruotes, mitybos pokyčius, taip pat skaityti bendruomenės straipsnius, susijusius su sveikatingumo tematika.

# Techninis aprašymas
Šiai sistemai realizuoti pasirinkome .NET MVC (Model-View-Controller) karkasą. MVC užtikrina aiškų problemų atskyrimą, padalydamas programos logiką į tris tarpusavyje susijusius komponentus: modelį, kuriame pateikiami programos duomenys; vaizdą, kuriame naudotojui pateikiama naudotojo sąsaja, ir valdiklį, kuris tvarko naudotojo įvestį ir atitinkamai atnaujina modelį ir vaizdą. Toks atskyrimas pagerina taikomosios programos kodo bazės tvarkymą, mastelio keitimą ir testavimą. Sveikatingumo stebėjimo programai, kurioje duomenų tvarkymas, naudotojo sąveika ir pateikimas yra labai svarbūs aspektai, MVC užtikrina, kad kiekvienas komponentas gali būti kuriamas, keičiamas ir testuojamas nepriklausomai, todėl laikui bėgant palengvėja priežiūra ir atnaujinimai.
