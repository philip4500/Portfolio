<style>
  @media screen and (min-width: 960px) {
    .wrapper { width: 1100px !important; max-width: 90% !important; }
    header { width: 200px !important; }
    section { width: 800px !important; float: right !important; }
  }
</style>




# Portfolio

Jag är en civilingenjörsstudent inom maskinteknik på Linköpings universitet. Jag har ett stort teknikintresse och drivs av att förverkliga idéer med hjälp av CAD, 3D-printning och andra praktiska metoder. Nedan presenteras kort ett urval av mina egna projekt.

---

### Kontaktuppgifter
* **E-post:** [Philip.tangerstad@gmail.com](mailto:Philip.tangerstad@gmail.com) 
* **Telefon:** 073-268 41 98 
* [LinkedIn-profil](https://www.linkedin.com/in/philip-t%C3%A4ngerstad/) 
 

---
## RC-flygplan
Januari 2025 påbörjades design av ett viggen inspirerat RC-flygplan vilket flög och havererade, detta inspirerade då Design 2 som byggdes under 2026.

### Viggen-design
Flygplanet designades från grunden i CAD utifrån en 50 mm EDF-fläkt. För att hålla vikten så låg som möjligt 3D-printades flygplanet i 12 delar med LW-PLA.

| Flygklar | Printade delar |
| :--- | :--- |
| ![Flygklar](docs/assets/IMG_4093.JPG) | ![Printade delar](docs/assets/viggenprint.JPG) |

Planet hade endast två roder som styrdes av servon placerade i vingarna via pushrods. Detta gjorde både bygget och pålitligheten mer komplicerad. Vid testflygningen kraschade planet kort efter start.

<img src="docs/assets/viggenkrasch.JPG" width="300">

---

## Design 2

<img src="docs/assets/SD1.JPG" width="420">

Efter lärdomarna från Viggen-designen valdes till nästa bygge ett propellerflygplan med en mer traditionell flygkropp. Fokus låg på att få till en stor vingyta för att öka lyftkraften och få bättre kontroll vid lägre hastigheter.

Konstruktionen förstärktes med en kolfiberstav som löper längs med vingbredden. Planet är till största del printat i LW-PLA, men jag valde att använda PETG till rodren och de delar som behöver tåla mer värme och belastningar.

<img src="docs/assets/SD1_CAD.png" width="400">

Visar flygplanets ving-struktur i CAD med kolfiberstav, servo och roder.

---

## Simracing ratt
Jag designade och konstruerade en egen simracing-ratt i Fusion då jag inte hittade någon på marknaden som passade mina behov och budget.

| Framsida | Baksida |
| :--- | :--- |
| ![Framsida](docs/assets/rattfram.jpg) | ![Baksida](docs/assets/rattbak.jpg) |

Ratten designades utifrån den hårdvara och elektronik jag valt för att göra den kompatibel med min rattbas och PC. Då jag var begränsad av byggvolymen på min 3D-printer printades handtagen separat, vilket som en bonus också gör dem utbytbara inför eventuellt slitage.

För att ratten ska kunna kommunicera med datorn användes en Arduino Pro Micro tillsammans med totalt 12 knappar och 2 potentiometrar.

|  |  |
| :--- | :--- |
| ![Framsida](docs/assets/ratt_el.JPG) | ![Baksida](docs/assets/rattblå.JPG) |

---

## Robot ben prototyp
Jag har tagit fram en prototyp av ett robotben med tre axlar som tillåter foten att röra sig fritt inom en arbetsvolym på ca 200 x 130 x 60 mm.

Styrningen görs i dagsläget av en Arduino, men i en färdig version planeras en Raspberry Pi för att med hjälp av kinematik beräkna de exakta vinklar servomotorerna behöver för att styra fotens position.

<img src="docs/assets/robotdemo.gif" width="400">


---

## Gymnasiearbete

|  |  |
| :--- | :--- |
| ![Framsida](docs/assets/blixtenfram.jpg) | ![Baksida](docs/assets/blixtenbak.jpg) |

I mitt gymnasiearbete på Hitachi Gymnasiet fick jag i uppdrag att bygga en radiostyrd bil med en stomme av Lego, som skulle styras med en Arduino.

Då det endast var krav att stommen skulle vara i Lego, gjorde jag större del av bilen med 3D-printning. Detta gjorde att designmöjligheterna var betydligt större och jag kunde bland annat konstruera en fungerande växellåda. En helt egen kaross ritades och printades för att sedan monteras på chassit.

| Bil i CAD utan motorer, batteri & arduino | Färdig printad kaross del |
| :--- | :--- |
| ![Framsida](docs/assets/Bil_Cad.png) | ![Baksida](docs/assets/printadbil.gif) |
