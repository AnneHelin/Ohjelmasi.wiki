* Ensimmäinen koodi, joka kirjoittetaan juurihakemisto 'views.py'. Näkymän kutsumiseksi on yhdistettävä se URL-osoitteeseen. Tämän lisäksi tarvitaan URLconf. Luodaksesi URLconf-kyselyn hakemistoon, pitää luoda tiedosto nimeltä urls.py (kalenteri-kansion alle). 

** Olemme edelleen juurihakemistossa (kalenteri) urls.py, jossa luodaan polku urls ja views välillä.

*** Siirrymme polussa yhden tason ylemmäksi. Tässä projektissa 'ohjelmasi-kansioon'. 

****  Tiedosto urls.py määritellään include toiminto, joka mahdollistaa  osoitteen toisiin URLconfin tiedostoihin. Djangon kohdatessa **include()**, se katkaisee siihen asti oauneen URL-osoitteen osan ja lähettää jäljellä olevan merkkijonon mukana tulevaan URLconfinin jatkoa varten. Ideana include() on helpottaa URL-osoitteiden liittämistä ja käyttöä.

Tietokannan asetukset

Ohjelmasi-kansion, settings.py tidostoa muokataan lisäämällä INSTALLED_APPiin 'django.contrib.ohjelmasi', sekä language_code = 'fi-fi'
    