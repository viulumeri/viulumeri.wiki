# Jasse total: 175h 0min

## pe 10.10 2h
- Demoon valmistautumista
- UI:n rakentelua
- SignUp bugin metsästystä
- Oikeasti jotain 30+ tuntia, mutta en pitänyt 175 yli kirjaa. Committeja kyllä löytyy.

## ma 15.9 8h

- MusicPlayerin rakentelua ja tonejs:n opettelua
- Looppi päälle pois
- Melodiaraita päälle pois
- Aika/positiodataa ulos transportista.
- useRef olikin uusi mainio tuttavuus. Vai oliko sitä FS-kurssilla.. Ehkä olin vaan unohtanut.
- Hidastusalgoritmin implementoin myös (tonejs granularPlayer siis), mutta se oli niin kökkö, että täytyy tehdä manuaalisesti 80% versiot mp3:sta.
- Viksailin koodia ja API endpointsia harkkatempoisilla mp3:lle. Täytyy niitä alkaa väkertelemään tässä myös..


## su 14.9 3h

- Päivitin kuvien linkit ja poistin kuvien cacheamisen, joka aiheutti harmaita hiuksia.
- Tutkailin ja testailin Iidan puskemaa fronttia, hyvää duunia!
- Aloin rakennella MusicPlayeria

## la 13.9 4h
- Login bugin fixaus
- Oppilaan hallinta fronttiin
- Selvittelin miksi music playerin kuvat ei näy. Syy: localhost on blokattu met:n apiin. Tuotannossa pitäisi siis näkyä kuvat, mutta ei devatessa. Pohdiskelin tähän eri ratkaisuita hyvän tovin.
- Vielä pitäisi tehdä ainakin: QR-koodi, Music Playerin kaikki toiminnallisuus, fixata scripti joka päivittää mp3:t ja metadatat palvelimella. On tässä vielä hommaa.

## pe 12.9 2h
- Toivottavasti viimeinen puuttuva route, eli opiskelijan poistaminen opettajan listasta
- Sille alustavia testejä
- ja fronttiin hookki
- pientä fiksailua siellä täällä

## to 11.9 5h
- Bäkkärin testejä
- Pari puuttuvaa routea

## to 4.9 3h
- PWA vite setup takaisin
- selaimen cache käyttöön mp3:lle ja kuville
- kaikki 40 biisiä nyt filesystem DB:ssä + päivitin kaikkien metadatat. Puuh.
- Bugfix: Frontissa oli session hookista unohtunut isPending muutamasta paikkaa, joka mm. loggasi ulos reloadatessa.
- Englanninkielisiä juttuja suomennettu

## pe 29.8 4h
- Frontin koodikatselmointi Iidan kanssa + palaveria
- biisikohtaisten kuvien valinta

## to 28.8 7h

- Opettajan poisto oppilaan asetuksiin
- Korjasin serverillä olevaa path-issueta, nyt näkyy stagingissakin biisit
- Docker build/push + GitOps konffailua, näyttäisi toimivan!

## ti 26.8 6h
- Kotitehtävän poisto ja päivitys e2e
- Alustava Asetukset sivu
- Asetuksiin salasanan päivitys
- Login-sivulle 'Unohdin salasanani' toiminnallisuus + Better Authin konffailua

## ma 25.8 10h

- Testisetupin kanssa taistelua, tein about kaiken uusiksi.
- GitHub actions testeille ja healthcheckille
- API Song Progressille. Voi hallinnoida soitettujen kappaleiden listoja.


## la 23.8 4h

- Testisetupin konfigurointia. Better Auth aiheutti päänvaivaa.
- 1. versio TestHelperistä

## pe 22.8 5h

### 10-15

- Suunniteltiin äpin kuvitusta ja teknistä toteutusta. Päädyttiin vapaasti käytettäviin maisemamaalauksiin ja linkki metadataan.
- Konffasin serveriä ja kubectl asetuksia, että sain Lens:n toimimaan etänä

## to 21.8 6h

### 8-12

- Backend nyt hyvin suunniteltu ja riittävän johdonmukainen
- Frontendin hookit ja servicet korjattu
- Refaktoroin fronttia selkeämmäksi

### 18-20

- Testisetupin rakentelua, aika paljon piti miettiä miten Better Authin kanssa testaillaan, mutta päädyin simppeliin ja ehkä hyvään ratkaisuun

## ke 20.8 4h

- Backendin API-pisteiden ees taas vääntämistä. Tein ensin kaikista RESTful, sitten kaikista Session-based, jonka jälkeen olin niin solmussa, että nuketin koko branchin ja päätin kokeilla huomenna uudestaan, tosin viisaampana.

## ti 19.8 7h

### 10-14
- Tailwindin asentelua ja siihen tutustumista Iidan kanssa
- Frontin komponenttirakenteen suunnittelua Figman designin perusteella

### 18-21
- API endpointsien uudelleensuunnittelua.
- Backendin refaktorointia ja pari uutta routea kotitehtäville

## su 17.8 8h
- Hommat tulille!
- Secrets scriptin tekoa
- Dockerfilen fiksaamista
- Healthcheck-scripti TypeScript erroreiden metsästykseen
- Filejen siirtoa serverille (manifests, scripts, audio)
- Ngingx -> Traefik
- Hirveä määrä debuggaamista
- Dokumentointia
- Päivän päätteeksi: staging.viulumeri.fi toimii

## la 16.8 2h

- Kubernetesia eteenpäin
- k3s serverille
- Secrettien dokumentointia ja suunnittelua
- ArgoCD asentelua

## pe 15.8 4h
- Koodikatselmus, Iida oli tehnyt Oppilaan ja Opettajan linkkausta aika pitkälle.
- Docker-katselmus
- Ensimmäiset manifestit


## to 14.8 5h 30 min

- Kubernetesia:
- https setuppia
- sertifikaatteja
- GitOpsiin tutustumista


## ke 13.8 4h

- Turha päivä.. Tutustuin aiheeseen ja konffailin PWA-setuppia Viteen, koska haluaisin kiertää puhelimen _silent_-moden, mutta turhaan. Nuketin working treen.
- No ei silleen turha päivä, että täytyy ehkä kuitenkin tehdä tuo PWA. Ei olis pitänyt tuhota päivän saldoa..
- Illalla aloin suunnittelemaan Kubernetes-setuppia

## ti 12.8 2h

- Asiakastapaaminen
- UI aiheutti ihastusta

## ma 11.8 6h

### 9-15

- Koodikatselmus Iidan kanssa
- Oppilaan ja Opettajan linkkauksen suunnittelua
- Dockerfile

## su 10.8 6h

- MusicServicen ja bäkkärin säätöä mp3:sten osalta
- Route biiseille
- Fronttiin alustava biisilista
- Fronttiin alustava MusicPlayer
- Tällä hetkellä siis kirjautuminen toimii sähköpostivahvistuksineen e2e, samoin MusicPlayer toimii e2d. Erittäin jees. Teknistä velkaa on kyllä aika paljon, mutta harkitusti.

## la 9.8 3h

- MusicServicen suunnittelua ja toteutusta bäkkäriin.

## pe 8.8 6h

### 9-13.30 & 18-23 (hajanaisesti)
- UI designia Figmassa
- Oppilas/Opettaja skeeman rakentelu
- Oppilas/Opettaja valinta uuden käyttäjän luomiseen
- mm. databaseHook Better Authiin, paljon pientä nyperrystä että sai toimimaan.
- Alustava API-dokumentaatio

## to 7.8 4h

### 10-14

- Resendin konffausta, email verifikaatio käyttäjän luontiin

## ke 6.8 6h

### 9-15

- UI designia
- Domain osoittamaan serverille

## ti 5.8 8h

### 10-16

- Kirjautuminen e2e + alustavaa navigointia + DB-skeeman suunnittelua/dokumentointi

### 18:30-20:30

- domainin vuokraus, serverin vuokraus + alustavaa konffausta. Resendiin tutustumista. Olisi kiva saada Email-vahvistus toimimaan asap.

## ma 4.8 6h

### 9-15

- UI:n suunnittelua, Figmaa. Player-näkymä, läksy-näkymä.

## to 31.7 5h 30 min

### 9-14

- UI:n suunnittelua, Figmaa ja käytön simulointia.

### 20.30-21.00

- DB skeeman suunnittelua. 

## ke 30.7 10h 30min

### 8-18.30

- MVP:n rakentelua
- Better Authiin tutustumista + conffaus
- MongoDB Compass
- SignUp toiminnallisuus frontiin
- SignUp backiin
- SignUp kantaan asti, eli e2e baby!
- Tanstack Query frontiin
- useField custom hook frontiin

## ti 29.7 8h 30min

### 9-14

- UI:n suunnittelua
- Teknistä suunnittelua
- Dokumentaatiota (init todo-lista, teknologiat)

### 17.30 - 21.00

- GitHub Organisaatio + Repo
- Discord Server
- Mono-repon config: riippuvuuksien asentelua, serverin alustavaa setuppia
- docker-compose lokaalille dev MongoDB:lle
- mongoose config
- teknologia dokumentaation tekoa

