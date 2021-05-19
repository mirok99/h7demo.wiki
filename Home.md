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

Aloitin lisäämällä OBS:n ohjelmakirjastoille file.managed tilat. Sitten lisäsin pkg.installed tilan OBS:n vaatimille paketeille ja viimesenä pakettina itse obs-studio. Tilan ajo ilmoitti, että kaikki on kunnossa eli toimii oikein tähän mennessä.

![](https://i.gyazo.com/ee781515ef2a0244c0b72ad6372e5fcc.png) Etsin ohjelmakirjastojen nimet aiemmin läpikäydyllä find komennolla.

Discordin asennuksessa oli hieman ongelmia. curl ei jostain syystä tahtonut ladata tar.gz tiedostoa, vaan latasi ainoastaan .deb paketin. Tappelin vähän aikaa tuon latauksen kanssa, mutta lopulta luovutin ja päätin asentaa sen tuon .deb paketin kautta. Lisäsin cmd.run tilan joka lataa Discordin deb paketin heidän sivuiltaan. Sitten pienen Googlauksen jälkeen löysin stackoverflowsta avun paketin asentamiseen dpkg:n avulla saltilla.

Asennus toimi oikein, mutta joka kerta kun tila ajetaan, curl lataa tiedoston uudestaan. Tämä pitkittää tilan ajoa turhaan. Googlasin ja taas stackoverflow toimitti ratkaisun. Lisäsin tilaan creates määrityksen. Tämä estää tiedoston lataamisen uudelleen. Tila näyttää vihreää ja discord asentui xubuntuun.

Brave toimi saltilla plug and play tyylisesti. Tein cmd.run tilan yllä oleville komennoille ja pkg.installedin paketille brave-browser. Halusin lisätä myös kirjanmerkkejä selaimeen. Yritin tehdä file.recurse:lla mutta en saanut sitä kopioimaan koko kansiorakennetta. Päädyin käyttämään cmd.runia komennolla

`cp -r /srv/salt/modulitesti/skel /etc/`

Runelite on siis AppImage, eli se toimii ihan sellaisenaan ilman erillistä asennusta. Lisäsin taas cmd.run curlin, joka lataa AppImagen. Käytin samaa tekniikka kuin Discordin kanssa, eli lisäsin creates osan cmd.runiin. Sitten lisäsin vielä file.managedin ja mode 0755 AppImagelle, koska AppImage tarvitsee execute oikeuden.

## Testaus

Asensin testiä varten uuden xubuntu 18.04.5 virtuaalikoneen. Kun kone oli käyttövalmis latasin salt-minionin ja päivitin. Palautin muistiin saltin minion-master toiminnan terokarvinen.com:in ohjeella. Lisäsin /etc/salt/minion tiedostoon masterin ip:n ja minionin id:n.

Tarkistin yhteyden, ei toiminut. Nettiasetukset olivat väärät ja minion oli eri verkossa, kuin master. Vaihdon minionille manuaaliset ip asetukset ja vaihdoin ip:n samaan verkkoon masterin kanssa. Vaihdoin myös virtualboxista verkkoadapterin NAT:ista bridgediksi. Kokeilin pingiä masteriin ja meni läpi. Sain hyväksyttyä avaimen masterilla.

Sitten varsinaiseen testiin. Ajoin masterilla tilan komennolla

`sudo salt 'demo' state.apply modulitesti`

### Lähteet:

OBS: https://obsproject.com/wiki/install-instructions#linux

Discord: https://itsfoss.com/install-discord-linux/

https://stackoverflow.com/questions/31504258/using-file-managed-for-downloading-a-file-in-salt

https://stackoverflow.com/questions/31561510/saltstack-state-to-install-deb-package-file-and-dependencies

Brave: https://brave.com/linux/

minion-master: https://terokarvinen.com/2018/salt-quickstart-salt-stack-master-and-slave-on-ubuntu-linux/


