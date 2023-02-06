*  Loin uuden projektin Githubiin. Nimeksi tuli ohjelmasi. Tämän ohjelman tarkoituksena on auttaa asiakasta hallitsemaan omaa aikatauluaan.
*  githubin kirjautumisen jälkeen otetaan uusi projekti: kirjoita projektin nimi, kerro tarkemmin mitä ohjelma tekee. Valitse Public, ADD a README File rastitetaan. Add .gitignoressa valitaan python (nuolesta) tai kirjoita py -> valikko aukee ja voit klikata hiirenkorvalla python ja valitse Greate repository.
*  Siiryt automaattisesti githubin code-sivulle. Saat juuri luodun ohjelman (repository) auki valitsemalla Code-nappulaa ja valitsemalla Open with Github Desktop avaa ja ok. Tällöin siirryt näkymään, jossa valitset Open In Visual Studio Code.
*  Ohjelma avautuu Visual Studio Codeen.

 Venv- luonti* * 

*  Avaa Terminaali: Yläpalkki Terminal -> new terminal ja enter. Kijoita terminaaliin `python -m venv venv` Poista terminaali roskakorista ja ota Terminal  -> new terminal
*  Kirjoita terminaaliin (tarkista, että rivin alussa lukee vihreällä venv) 
*  rivillä lukee esim: (venv) PS C:\Users\HelinAnne\Documents\Github\Ohjelmasi> `pip install django` enter 
*  Luo ohjelmistopuuhun kansiot: (tässä tapauksessa; kalenteri ja ohjelmasi. Uusi kansio löytyy projetin nimen(kokonaan isolla) vierestä.
django-admin startproject ohjelmasi
python manage.py startapp esim kalenteri
python manage.py migrate
python manage.py createsuperuser
käyttäjä: `anne`
salasana: `kissa`
Valittaa liian lyhyestä salasanasta, mutta vastaa `y`
python manage.py/runserver

Paina Ctrl + hiirien nappi, pääset Django-projektin aloitussivulle .



