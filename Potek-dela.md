## V kakšnem zaporedju so uporabljene datoteke .py

1. **zajem_podatkov.py:** pobere posamezne strani po *id*-ju kot datoteke *.html*. Pri tem se je ustvarilo *ogromno* datotek, zato sem iz dobljenih datotek pobrala bistveno in jih združila.
2. **zdruzi_10000.py:** združi po 10000 datotek s podatki o skupinah v eno datoteko, pri čemer pobere le določene vrstice (kjer se gotovo nahajajo vsi iskani podatki). Seveda niso vsi *id*-ji v uporabi, zato je vsebovanih podatkov precej manj kot se sliši, a kljub temu so nastale datoteke velikosti okoli 20 MB.
3. **urejanje_podatkov.py:** s pomočjo regularnih izrazov izlušči iskane podatke in jih zapiše v csv-datoteko.
4. **tabele.py:** iz ene same datoteke *.csv* ustvari še dve dodatni.
