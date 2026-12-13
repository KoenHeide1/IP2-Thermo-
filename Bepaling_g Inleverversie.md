---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.19.5
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
---

<!-- #region id="Q_WIzR3FaYhV" -->
# Slinger
## General
Template for labjournaal. See https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html for options to use markdown.

**Name:**  Vivienne Sewtahal

**Title of the experiment:** Het bepalen van de valversnelling in Delft met een slinger.

**Starting date:**  03-12-2026

**Expected enddate:**  11-12-2026

**Partner:**  Koen van der Heide

**Goal of the experiment:** Het bepalen van de valversnelling in Delft met 4 significante cijfers

**Research question:**  In hoeverre is valversnelling te bepalen uit een slingerbeweging? Kan uit de slingerbeweging de vierde significante cijfer nauwkeurig worden bepaald?

**Expectations or Hypothesis:**  9.812 $m/s^2$

**Desired accuracy:**  Een onzekerheid van 0.5% van de valversnelling in Delft.
<!-- #endregion -->

```python id="DsLMozkOaYhX"
#import necessary libraries
import matplotlib.pyplot as plt
import numpy as np
import math
from scipy.optimize import curve_fit
from scipy.stats import norm
```

<!-- #region id="HkypnhAnaYhY" -->
## Preparation


<!-- #endregion -->

<!-- #region id="aUMzq2WiaYhZ" -->
**Assignments:**  Het bepalen van de valversnelling in Delft.\
**Method:**  
Er zijn rond 20 metingen per touwlengte uitgevoerd. Hierbij is een gemiddelde berekend, waardoor de trillingstijd per lengte nauwkeuriger is.
Er is gemeten met een lengte interval van 15 centimeter. Hierdoor worden er over een groot bereik metingen uitgevoerd. Daarbij zorgt het ook voor een beter beeld bij een bepaald punt. Voor het meten wordt er vooral op grotere lengtes van het touw gemeten. Omdat door een langer touw een meetonzekerheid kleiner is, is de meting nauwkeuriger. Er is ook op een kleinere touwlengte gemeten, zodat een relatie tussen de lengte en de trillingstijd ook bij kleinere touwlengtes geverifieerd kan worden. Daarnaast is er gelet op de baan van het deeltje. Bij een elipsbaan heeft het deeltje een andere trillingstijd. In de proef is dit voorkomen.

<!-- - Er worden metingen gedaan bij een constante hoek(idealiter 5 graden of lager). -->

<!-- Om de verhouding tussen l en $T^2$ te vinden moet de slingertijd worden bepaald van een slinger met verschillende lengtes.
Zo kan er een verband tussen l en $T^2$ worden vastgesteld, vervolgens moet de slinger op een lengte worden losgelaten en tien keer laten slingeren.
Bepaal dan de gemmiddelde T en de onzekerheid, herhaal dit met meerdere lengtes om de l/$T^2$ vast te stellen met de onzekerheden. Er moet een gemiddelde van de slingertijden worden gebruikt om de meetfouten bij de stopwatch drukken de verkleinen.

Als de slinger langer gaat slingeren, neemt de slingerafstand steeds af. Dat heeft een negatieve invloed op de gemiddelde slingertijd. Hierbij wordt luchtweerstand verwaarloosd en wordt het object aan de slinger beschouwd als puntmassa. Ook is aangenomen dat g vrijwel constant blijft tijdens het slingeren.
Er zijn echter afwijkingen omdat de hoogte van de slinger tijdens het slingeren verandert. Dit een invloed op g. Daarnaast is de slinger in deze scenario niet elastisch. -->
**Theory:**

Volgens de theorie zou een fysische slinger, bestaande uit een puntmassa aan een massaloze draad, zie {numref}`Figuur {number} <fig:gbep:sling>`, een periode hebben van:

$$ T = 2\pi\sqrt{\frac{l}{g}}$$

De bovenstaande formule is afgeleid van een Taylor-expansie. Hierbij is de aanname sin($\alpha$) = $\alpha$ gemaakt. Deze aanname klopt echter alleen bij kleine hoeken. Bij grotere hoeken neemt de nauwkeurigheid van de formule af.

Wanneer de lengte van de slinger bekend is en de periode bepaald is, volgt uit bovenstaande vergelijking de waarde voor de zwaartekrachtsversnelling.

$$ g = 4\pi^2 \frac{l}{T^2}$$


Dit betekent dus dat de verhouding tussen de lengte en de slingertijd in het kwadraat constant is. Door deze verhouding te vinden kan g bepaald worden.Dit is alleen zo als de hoek die de slinger maakt, wanneer deze bij het terugslingeren vanuit een bepaald punt naar het evenwichtspunt zeer klein is (5 graden). Als de hoek te groot is, is formule 1 niet passend bij de situatie.

``` {figure} Figures/G/Slinger.png
---
width: 15%
name: fig:gbep:sling
---
De opstelling van de fysische slinger.
```

**Independent variable:** Slingertijd (T)  
**Dependent variable:** Valversnelling (g)  
**Controlled variablen:** Lengte van het touw (l)\
**Measurement instruments \& Settings:** Arduino met een Baudrate van 9600 \
**Procedure**:


Als eerst moet de straal van een bol en het haakje ervan gemeten worden. Deze moet aan de bovenkant van een vaste schuifbare plateau worden bevestigd. Hierbij moet Arduino de onderkant van de bol kunnen meten. Vervolgens moet de lengte van het touw tussen het haakje en het hoogst meetbare punt gemeten worden. Daarna moet de overige lengte tot de top van het touw gemeten worden, zodat de totale lengte meegenomen wordt. Voor het meten zelf moet de bol zo losgelaten worden, dat de hoek vanaf het evenwichtspunt van het touw 3 graden is. Als de Arduino ook ingesteld is en gekoppeld is aan een computer, meet deze de periodes. Zo moeten er rond de 20 punten gemeten worden. Dit moet gedaan worden voor 6 lengtes: bijvoorbeeld 0.6, 0.8, 1.0, 1.2 en 1.4 meter. Voor het meten van een andere lengte kan met het schuifbare plateau de gewenste lengte worden bereikt.


**Setup(drawing or picture):![WhatsApp Image 2026-12-07 at 15.33.40.jpeg](attachment:d7bd055b-6beb-43c8-827a-d994219d01b8.jpeg)**  
**Notes:**  
**About accuracy:**
Er is gemeten met een hoek van 3 graden. Aangezien de bovenstaande formule werkt bij kleine hoeken, bevorderdt het de nauwkeurigheid als er bij kleine en constante hoeken gemeten wordt.

<!-- #endregion -->

<!-- #region id="QQaNjSzcaYhZ" -->
## Execution
<!-- #endregion -->

```python colab={"base_uri": "https://localhost:8080/"} id="uKQ88X1RaYhZ" outputId="a35df861-c65d-403b-c5a6-d3efcd74b34a"
# Measurements: Explain the names of variables provide only raw data in np.arrays!

#Data
T_1 = np.array([1585596,1590436,1588080,1585940,1585736,1585756,1586016,1586340,1585292,1585084,1584000,1584516,1585508,1583160,1581664,1582360,1583880,1583056,1584544,1581900,1581200,1578132,1579548])*1e-6   #seconde
T_2 = np.array([1868128,1866984,1855188,1864196,1859596,1860180,1858388,1859612,1858200,1858128,1858040, 1857868,1859000,1858276,1859332,1857800,1856892,1856116,1856064,1854800,1854060,1852804,1852244])*1e-6   #seconde
T_3 = np.array( [2205400,2205148,2205180,2206276,2205072,2204836,2204844,2204772,2204636,2204640,2204600,2204536,2204396,2204388,2204388,2204184,2204040,2204024,2203980,2203816,2203756,2203700,2203644 ]) *1e-6   #seconde
T_4=np.array([2393396,2394684,2394272,2395076,2394644,2393712,2392640,2393012,2393016,2394556,2393568,2393232,2391888,2392756,2390780,2392680,2394588,2392632,2392816,2392288,2390996,2392200,2392508])*1e-6    #seconde
T_5 = np.array([2539728,2599384,2541760,2541544,2541528,2541432,2541460,2541212,2541392,2541116,2541260,2541048,2540996,2540864,2540920,2540912,2541084,2540732,2540784,2540540,2540696,2540536,2540460])*1e-6   #seconde
#T_6= np.array([2696300,2696108,2696044,2695824,2695924,2695824,2695584,2695600,2695656,2695440,2695212,2695036,2695100,2694920,2694912,2694844,2694720,2694648,2694732,2694640,2694432,2694440,2694284])*1e-6
# T_7 = np.array([2697588,2698008,2697148,2697112,2697084,2697020,2696920,2696720,2696668,2696460,2696412,2696388,2696424,2696316,2696272,2696172,2696172,2696044,2696008,2695688,2695764,2695580,2695568 ])*1e-6
T_8 = np.array([2692812,2693688,2692568,2691824,2692128,2691956,2692068,2692272,2692204,2691964,2691996,2691712,2691852,2692020,2691840,2692096,2691828,2691712,2691932,2691712,2691884,2691844,2691740])*1e-6 #seconde


Gemeten_touw = np.array([.594,.843,1.179,1.386,1.582,1.778]) # in meters
```

<!-- #region id="spc00rsGaYha" -->
- **Observations:**  
  Er lijkt een fout gemaakt te zijn bij de 2e meting van T_5. Deze is namelijk een stuk hoger dan de andere metingen in deze array. 
- **Notes:**\
    T_6 en T_7 zijn halverwege de meting foutgegaan. Bij meting 6 draaide de bal in een elipsvorm, wat niet gewenst was. Bij de zevende meting was het touw te hoog afgesteld waardoor de arduino sommige metingen niet opnam. Bij het gebruiken van de data worden $T_6$ en $T_7$ niet gebruikt, wegens deze fouten.
<!-- #endregion -->

<!-- #region id="gavQvxNOaYhb" -->
## Processing
**Description of processing of raw data into scientific evidence:**

<!-- #endregion -->

```python colab={"base_uri": "https://localhost:8080/"} id="uKQ88X1RaYhZ" outputId="a35df861-c65d-403b-c5a6-d3efcd74b34a"
#Verdacht punt onderzoeken 
#Het tweede punt van T_5 is namelijk veel groter dan de rest
x_out = T_5[1]
x_mean = np.mean(T_5)
x_std = np.std(T_5,ddof=1)
Q = norm.cdf(x_out,x_mean,x_std)
if Q > 0.5:
    Q = (1-Q)
#Chauvenet criterium
C =  2 * len(T_5) * Q
if C < 0.5:
    T_5nieuw = np.delete(T_5,1)
else:        #Het 2e punt wordt anders verwijderd
    T_5nieuw = T_5


#Onzekerheden en constantes
afstand_tot_binnenkanttouw = 6e-4 #Meter
straal_bol = 12e-3#Meter
Extra_haakje = 1.3e-2 #Meter 
Onzekerheid_lengte = 0.5e-3 #de meetonzekerheid van de meetlat.
g_delft = 9.812 #meter per seconde kwadraad
Onzekerheid_g_delft = 0.001 #gevonden  in de informatie van de magneetzweeftrein.
T = np.array([np.mean(T_1),np.mean(T_2),np.mean(T_3),np.mean(T_4),np.mean(T_5nieuw),np.mean(T_8)]) #Het gemiddelde nemen van iedere meting voor een optimaal resultaat. 

def zwaartekrachtconstante(l,t):   #De formule boven in het labjournaal omgeschreven, zodat de valversnelling berekend kan worden.
    return 4*np.pi**2*l/t**2


lengte_touw = Gemeten_touw+straal_bol+afstand_tot_binnenkanttouw+Extra_haakje

```

```python
#Het fitten van g
def fitfunctie(l,g):
  return 2*np.pi*np.sqrt(l/g)

pnul = g_delft
val,cov = curve_fit(fitfunctie,lengte_touw,T,p0 = pnul) #het berekenen van de waarde van g

g_fit=val[0]
onzekerheid_fit= np.sqrt(cov[0,0])

print('De waarde van g is',g_fit,'+/-',onzekerheid_fit,'ms^-2')
#Een testreeks maken
xtest = np.linspace(0, np.max(lengte_touw)*1.5,1000)
ytest = fitfunctie(xtest,*val)
xtestresidu = np.linspace(np.min(lengte_touw), np.max(lengte_touw),len(T)) #testreeksen voor de bepaling van het residu hieronder
ytestresidu = fitfunctie(xtestresidu,*val)


#plotten
plt.plot(xtest,ytest,'g--', label = 'Fitfunctie: $2\\pi\\sqrt{\\frac{L}{%f}}$'%(val[0]))
plt.plot(lengte_touw,T, 'r.',label = 'Datapunten')
plt.xlim(0,np.max(lengte_touw)*1.2)
plt.ylim(0,np.max(T)*1.2)
plt.xlabel('Lengte van het touw $(m)$')
plt.ylabel('Slingertijd $(s)$')
plt.legend()
plt.show()

#De waarde g, zoals in het plaatje hieronder afgebeeld.
```

```python
#residu bepalen
residu = T-ytestresidu    #Het verschil van de echte waardes en de plotfunctie 
Gemiddelde_residu = np.mean(residu)

#een visuele lijn maken voor de gemiddelde residu
array = np.linspace(0.8*np.min(lengte_touw),1.2*np.max(lengte_touw),1000)   
residu_lijn = np.array([])
for i in range(len(array)):
    residu_lijn = np.append(residu_lijn,Gemiddelde_residu)

#Het plotten van de residu
plt.plot(array,residu_lijn,'--', label = 'Gemiddelde residu = %.2e'%(Gemiddelde_residu))
plt.plot(lengte_touw,residu,'k.', label = 'Residu')
plt.xlim(np.min(array),np.max(array))
plt.xlabel('Lengte $(l)$')
plt.ylabel('Verschil $(s)$')
plt.legend()
print('Het gemiddelde is', Gemiddelde_residu,'secondes.')

#Het residu hierboven is gigantisch, maar is logisch en te verklaren.
trilling_delft=2*np.pi*np.sqrt(lengte_touw/g_delft)




```

<!-- #region id="rTFefXLmaYhd" -->
**Notes:** De residu, te zien in de afbeelding hierboven, toont niet rond 0.00 seconde te hangen. Daarom is er een tweede fitfunctie en een tweede residu gemaakt om te proberen dit residu te verminderen. Daarbij werd gekeken of de effectieve lengte het probleem was. Er is dus een functie gemaakt waarbij de fitfunctie $2\pi\sqrt{\frac{L+dl}{g}}$ gebruikt. Het resultaat was dat de onzekerheid van de valversnelling significant verhoogd was, terwijl de residu hetzelfde was gebleven. De afwijking is dus niet het veroorzaakt door de effectieve lengte. Het residu hierboven is vooral veroorzaakt door de grote residu waarden van $T_3$ en $T_4$. Een mogelijk voor deze waardes is het niet herhalen van de meting, waardoor dit het resultaat was van een systematische fout,waarvan de oorzaak waarschijnlijk het bewegen in een elipsvorm is. Ook bij een benadering van de weighted uncertainty bleek zowel dat de onzekerheid bijzonder klein was en de valversnelling significant anders was dan de literatuurwaarde.
<!-- #endregion -->

```python id="CEwCrAqMaYhc"
#Data processing and analysis:
#Een grafiek maken met errorbars
Onzekerheid_per_trilling = np.array([])
T_lijst = (T_1,T_2,T_3,T_4,T_5nieuw,T_8)
for i in range(len(T)):
    T_nieuw = T_lijst[i]
    gemiddeld = T[i]                        #Per Periode wordt er een standaardafwijking gemaakt
    standaard_afwijking = np.std(T_lijst[i],ddof = 1)
    Onzekerheid = standaard_afwijking/np.sqrt(len(T_lijst[i]))                  #Door de standaardafwijking kan een onzekerheid worden bepaald per trillingstijd
    Onzekerheid_per_trilling = np.append(Onzekerheid_per_trilling,Onzekerheid)






Onzekerheid_per_lengte = np.array([])
for i in range(len(Onzekerheid_per_trilling)):
    Onzekerheid_per_lengte = np.append(Onzekerheid_per_lengte,Onzekerheid_lengte)        #Doordat er voor iedere meting hetzelfde meetinstrument gebruikt werd
                                                                                 #Is iedere meetonzekerheid gelijk aan de meetonzekerheid van het instrument.

xerr = Onzekerheid_per_lengte
yerr = Onzekerheid_per_trilling
plt.errorbar(lengte_touw,T,fmt = 'k.',xerr=xerr,yerr=yerr,ecolor = 'r',label = 'Meetpunten met error')
plt.xlabel('Lengte van het touw $(m)$')
plt.ylabel('Slingertijd $(s)$')
plt.legend()

#De errorbars tonen een insignificante onzekerheid van de slingertijd en de lengte; deze zijn immers in een kleinere ordegrootte zit (10**(-3) tot 10**(-4). 
```

<!-- #region id="GriLjq9zaYhc" -->
**Describing the pattern in the processed data:**  

<!-- #endregion -->

```python id="SnEufOe1aYhd"
#Calculations of e.a. measurement uncertainties, and providing final answers
#Strijdigheidsanalyse
print('Conclusie:')
if abs(g_fit-g_delft)>=2*np.sqrt(onzekerheid_fit**2+Onzekerheid_g_delft**2):
    print('Jouw waarde is strijdig met de waarde van g.')
else:
    print('Jouw waarde is niet strijdig met de waarde van g.')

    
if onzekerheid_fit>0.005*g_delft:
    print('Helaas is je onzekerheid te hoog')
else:
    print('Je onzekerheid is goed genoeg')

   

```

<!-- #region id="o2MsPbccaYhd" -->
## Discussion
Daarnaast was het kalibreren van de meetapparatuur in het begin een handige toevoeging om eventuele fouten te voorkomen. Voor het meten van de lengtes is een preciezer meetinstrument handiger, waardoor de totale onzekerheid kleiner wordt. Hierdoor kan de valversnelling nog nauwkeuriger worden bepaald. Hierdoor is de valversnelling constanter, waardoor volgens de theorie een beter verband tussen de slingertijd en de lengte kan worden vastgesteld. Daarnaast zorgt het vasthouden van een interval ook voor een grotere nauwkeurigheid. Een waarde van dit interval niet meten zorgt dan voor onnauwkeurigheid. 
Hoewel er niet bepaald was of de bol magnetisch was, waren er zeker extra magnetische velden aanwezig. Deze zou ook de valversnelling kunnen aanpassen. De luchtweerstand is niet meegenomen in het experiment, omdat de valhoogtes en dus ook de snelheid van de bol klein waren. Deze speelt natuurlijk wel een rol en zou dus de berekende waarde voor de valversnelling minder nauwkeurig maken.
Voor een vervolgonderzoek zou het aantal metingen per lengte vergroot kunnen worden door het gehele onderzoek te herhalen. Hierbij wordt de slingertijd ook gemeten bij een verandering in de opstelling, waardoor meetfouten kunnen worden voorkomen.Daarbij is het ook nauwkeuriger om een vaste hoek en een vaste begintijd te gebruiken. Een magneet die aangeeft wanneer de puntmassa is losgelaten zou daarbij een voorbeeld kunnen zijn. 

<!-- #endregion -->

<!-- #region id="JokXGAAlaYhd" -->
## Conclusion
<!-- #endregion -->

<!-- #region id="Mj1kQKF4aYhf" -->
Aangezien de berekende waarde voor de valversnelling niet strijdig is met de valversnelling in Delft, is de valversnelling uit een slingerbeweging vrij nauwkeurig te bepalen. Echter, de vierde significante cijfer nauwkeurig van de valversnelling uit de theorie kwam niet overeen met de berekende waarde. Een onzekeheid van 0.5% van de theoriewaarde is wel gelukt.
Door het onnauwkeurig gemeten van de lengtes is er wel een onzekerheid onstaan, waardoor de berekende waarde niet overeen komt met de theorie waarde. In een vervolgonderzoek moeten er meer metingen worden gedaan per lengtes op verschillende tijdstippen, zodat er een nauwkeuriger resultaat ontstaat.
    
<!-- #endregion -->
