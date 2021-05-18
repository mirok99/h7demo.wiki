# H7 Oma moduli

Päätin modulini aiheeksi valmiin desktopin asennuksen saltin avulla. Asennettavia sovelluksia ovat OBS-studio, Discord, Brave Browser ja Runelite. Aloitan tekemällä ensiksi käsin ja sitten automatisoin saltilla.

Modulin tarkoituksena on esimerkiksi uuden järjestelmän käyttöönoton jälkeen nopeuttaa tarvittavien ohjelmien asennusta ja tuoda vanhat asetukset suoraan uudelle koneelle.

Tehtävää varten asennan käsin muissa harjoituksissa käyttämälleni xubuntu 18.04 distrolle. Lopuksi kokeilen asentaa paketin täysin uudelle xubuntulle.

## OBS-studio

OBS-studio on tietokoneruudun kuvaamisen ja suoratoistolähetyksen mahdollistava ohjelma. Aloitin asennuksen etsimällä heidän sivuiltaan asennusohjeet. Asensin ohjeen mukaan tarvittavat paketit FFMPEG (oli jo asennettu) ja v4l2loopback-dkms. Sitten lisäsin OBS:n pakettivaraston.

`sudo add-apt-repository ppa:obsproject/obs-studio`

Tämän jälkeen päivitin ja asensin OBS:n apt installilla.

## Discord

Discordin asennus onnistui lataamalla tar.gz paketti heidän verkkosivuiltaan. Käytin asennuksena ohjeena itsfoss.com:in ohjetta. Purin paketin ja loin symlinkin paketissa ollesta skriptistä /etc/bin/:iin. Muokkasin discord.desktop tiedostoon symlinkin sijainnin ja siirsin tiedoston /usr/share/applications kansioon. Discord ilmestyi hakupalkkiin ja ohjelma toimi oikein.

## Brave Browser

Asensin Braven omien ohjeiden mukaan. Aloitin asentamalla curl ja apt-transport-https paketit. Lisäsin pakettivarastot komennoilla

`sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg`

`echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg arch=amd64] https://brave-browser-apt-release.s3.brave.com/ stable main"|sudo tee /etc/apt/sources.list.d/brave-browser-release.list`

Päivitin ja asensin Brave-browser paketin. Surffaus Bravella toimi normaalisti.

## Runelite

Runelite on kolmannen osapuolen client Oldschool Runescape peliä varten. Runelite tulee AppImage tiedostona, eli sitä ei tarvitse varsinaisesti asentaa. Se tarvitsee vain execute oikeuden toimiakseen.

## Salt

OBS repot file managed. pkg installed obs-studio

Discord wget discordin sivuilta, extract paketti, luo symlink, file managed discord.desktop /usr/share/applications

Brave asenna curl ja toinen paketti, command.run repot ja asenna brave, tee jotain hienoja asetuksia ja sitten file.managed.

Runelite wget appimage mode 0755

![](https://i.gyazo.com/ee781515ef2a0244c0b72ad6372e5fcc.png)


### Lähteet:

https://obsproject.com/wiki/install-instructions#linux
https://itsfoss.com/install-discord-linux/
https://brave.com/linux/


