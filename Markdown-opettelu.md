# Hallinta ja suojautuminen

## Virtuaaliympäristö

XXXXXXXXXXXXXXXXXXXXXXXX

HÖPÖ

Käynnistystiedosto luodaan kommennolla `COPY ON AUTOEXEC.BAT`

Käyttäjien lisääminen CSV-tiedostosta tehdään seuraavasti:

```powershell
$credentials = Get-Credentials
$File = "C:Users\Katri\Documents\Käyttäjät.csv"
New-Aduser
```

| Asetus | Arvo |
|---|---|
Asennushakemisto | C:\ProgramFiles\HuuhaaSoft
Käyttäjätunnus | Erkki
Salasana | Q2werty

## Ohjelmistot
Koneeseen on asennettu seuraavat sovellukset:
* ShareX [Lataa](https://getsharex.com/)

![ShareX_7zYwMvr88T](https://user-images.githubusercontent.com/111054270/185346491-ed0b37f6-84c4-4c85-ba4f-1562caa0948a.png)

> ⚠️ :warning: Sovelluksen asennus on syytä tehdä pääkäyttäjänä, koska muuten xxx ei toimi.