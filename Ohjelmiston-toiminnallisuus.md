* Ensimmäinen koodi, joka kirjoittetaan juurihakemisto 'views.py'. Näkymän kutsumiseksi on yhdistettävä se URL-osoitteeseen. Tämän lisäksi tarvitaan URLconf. Luodaksesi URLconf-kyselyn hakemistoon, pitää luoda tiedosto nimeltä urls.py (kalenteri-kansion alle). 

** Olemme edelleen juurihakemistossa (kalenteri) urls.py, jossa luodaan polku urls ja views välillä.

*** Siirrymme polussa yhden tason ylemmäksi. Tässä projektissa 'ohjelmasi-kansioon'. 

****  Tiedosto urls.py määritellään include toiminto, joka mahdollistaa  osoitteen toisiin URLconfin tiedostoihin. Djangon kohdatessa **include()**, se katkaisee siihen asti oauneen URL-osoitteen osan ja lähettää jäljellä olevan merkkijonon mukana tulevaan URLconfinin jatkoa varten. Ideana include() on helpottaa URL-osoitteiden liittämistä ja käyttöä.

Tietokannan asetukset

Ohjelmasi-kansion, settings.py tiedostoa muokataan; Debug = True sekä   lisäämällä  INSTALLED_APPiin 'kalenteri', sekä language_code = 'fi-fi', time_zone = 'UTC'

urls-tiedostossa luodaan rekisteröinti (admin-tunnukset).

Kyselysovelluksen muokkaaminen : meidän on kerrottava järjestelmänvalvojalle, että Questionobjekteilla on järjestelmänvalvojan käyttöliittymä. Voit tehdä tämän avaamalla tiedoston polls/admin.py ja muokkaamalla sitä tältä:

polls/admin.py[¶](https://docs-djangoproject-com.translate.goog/en/4.1/intro/tutorial02/?_x_tr_sl=en&_x_tr_tl=fi&_x_tr_hl=fi&_x_tr_pto=sc#id6)

    