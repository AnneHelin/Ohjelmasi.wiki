## PROJEKTIN ALOITUS
*  Loin uuden projektin Githubiin. Nimeksi tuli ohjelmasi. Tämän ohjelman tarkoituksena on auttaa asiakasta hallitsemaan omaa aikatauluaan.
*  githubin kirjautumisen jälkeen otetaan uusi projekti: kirjoita projektin nimi, kerro tarkemmin mitä ohjelma tekee. Valitse Public, ADD a README File rastitetaan. Add .gitignoressa valitaan python (nuolesta) tai kirjoita py -> valikko aukee ja voit klikata vasemmalla hiirenkorvalla python ja valitse Greate repository.
*  Siiryt automaattisesti githubin code-sivulle. Saat juuri luodun ohjelman (repository) auki valitsemalla Code-nappulaa ja valitsemalla Open with Github Desktop avaa ja ok. Tällöin siirryt näkymään, jossa valitset Open In Visual Studio Code.
*  Ohjelma avautuu Visual Studio Codeen.
* Luodaan kansio (hakemistopuun) isolla kirjoitetun nimen vieressä on kuvakkeet valitse 'New Folder' klikkaamalla ja anna nimi, paina enter. Siirrä ylös 'OHJELMA'- nimen alle. Klikataan uudestaan 'New Folder' ja nimi. Kansio siirrettiin edellisen kansion alle. 
## Vevin-luonti ja virtuaaliympäristön luonti

 Venv- luonti* * 

*  Avaa Terminaali: Yläpalkki Terminal -> new terminal ja enter. Kijoita terminaaliin `python -m venv venv`paina enter. Poista terminaali roskakorista ja ota Terminal  -> new terminal
*  Kirjoita terminaaliin (tarkista, että rivin alussa lukee vihreällä venv) 
*  rivillä lukee esim: (venv) PS C:\Users\HelinAnne\Documents\Github\Ohjelmasi> jatka riviä kirjoittamalla `pip install django` ja paina enter 
*  Luo ohjelmistopuuhun kansiot: (tässä tapauksessa; kalenteri ja ohjelmasi). Uusi kansio löytyy projetin nimen(kokonaan isolla) vierestä. Terminaali-ikkunassa ajetaan seuraavat kommennot, jolloin pääset sovelluskehitykset nettisivuille.
django-admin startproject esim ohjelmasi
python manage.py startapp esim kalenteri
python manage.py migrate
python manage.py createsuperuser
käyttäjä: `anne`
salasana: `kissa`
Valittaa liian lyhyestä salasanasta, mutta vastaa `y`
python manage.py/runserver

Paina Ctrl + hiiren vasenkorva, pääset Django-projektin aloitussivulle .

django.core.urlresolvers --> django.urls import reverse (models/admin)
