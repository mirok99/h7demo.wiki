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

demo:
----------
          ID: OBS-studio
    Function: file.managed
        Name: /etc/apt/sources.list.d/obsproject-ubuntu-obs-studio-bionic.list
      Result: True
     Comment: File /etc/apt/sources.list.d/obsproject-ubuntu-obs-studio-bionic.list is in the correct state
     Started: 17:38:27.714415
    Duration: 52.513 ms
     Changes:   
----------
          ID: OBS-studio
    Function: file.managed
        Name: /etc/apt/trusted.gpg.d/obsproject_ubuntu_obs-studio.gpg
      Result: True
     Comment: File /etc/apt/trusted.gpg.d/obsproject_ubuntu_obs-studio.gpg is in the correct state
     Started: 17:38:27.767098
    Duration: 20.5 ms
     Changes:   
----------
          ID: OBS-studio
    Function: pkg.installed
      Result: True
     Comment: All specified packages are already installed
     Started: 17:38:31.193419
    Duration: 1094.3 ms
     Changes:   
----------
          ID: Discord
    Function: cmd.run
        Name: curl -L -o /home/discord.deb https://discord.com/api/download?platform=linux&format=deb
      Result: True
     Comment: Command "curl -L -o /home/discord.deb https://discord.com/api/download?platform=linux&format=deb" run
     Started: 17:38:32.289976
    Duration: 3834.121 ms
     Changes:   
              ----------
              pid:
                  16184
              retcode:
                  0
              stderr:
                    % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                                   Dload  Upload   Total   Spent    Left  Speed
                  
                    0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
                  100   331  100   331    0     0   1497      0 --:--:-- --:--:-- --:--:--  1497
                  
                   41 68.2M   41 28.2M    0     0  46.5M      0  0:00:01 --:--:--  0:00:01 46.5M
                   59 68.2M   59 40.6M    0     0  25.4M      0  0:00:02  0:00:01  0:00:01 12.4M
                   77 68.2M   77 53.1M    0     0  20.4M      0  0:00:03  0:00:02  0:00:01 12.4M
                   96 68.2M   96 65.4M    0     0  18.1M      0  0:00:03  0:00:03 --:--:-- 12.4M
                  100 68.2M  100 68.2M    0     0  17.8M      0  0:00:03  0:00:03 --:--:-- 12.4M
              stdout:
----------
          ID: Discord
    Function: pkg.installed
      Result: True
     Comment: All specified packages are already installed
     Started: 17:38:36.124273
    Duration: 16.216 ms
     Changes:   
----------
          ID: Brave
    Function: cmd.run
        Name: curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
      Result: True
     Comment: Command "curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg" run
     Started: 17:38:36.140635
    Duration: 172.492 ms
     Changes:   
              ----------
              pid:
                  16198
              retcode:
                  0
              stderr:
              stdout:
----------
          ID: Brave
    Function: cmd.run
        Name: echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg arch=amd64] https://brave-browser-apt-release.s3.brave.com/ stable main"|sudo tee /etc/apt/sources.list.d/brave-browser-release.list
      Result: True
     Comment: Command "echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg arch=amd64] https://brave-browser-apt-release.s3.brave.com/ stable main"|sudo tee /etc/apt/sources.list.d/brave-browser-release.list" run
     Started: 17:38:36.313305
    Duration: 10.989 ms
     Changes:   
              ----------
              pid:
                  16201
              retcode:
                  0
              stderr:
              stdout:
                  deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg arch=amd64] https://brave-browser-apt-release.s3.brave.com/ stable main
----------
          ID: Brave
    Function: pkg.installed
      Result: True
     Comment: The following packages were installed/updated: brave-browser
     Started: 17:38:36.324463
    Duration: 46486.706 ms
     Changes:   
              ----------
              brave-browser:
                  ----------
                  new:
                      1.24.85
                  old:
              brave-keyring:
                  ----------
                  new:
                      1.12
                  old:
----------
          ID: Runelite
    Function: cmd.run
        Name: curl -L -o /home/RuneLite.AppImage https://github.com/runelite/launcher/releases/download/2.1.5/RuneLite.AppImage
      Result: True
     Comment: /home/RuneLite.AppImage exists
     Started: 17:39:22.813109
    Duration: 0.59 ms
     Changes:   
----------
          ID: Runelite
    Function: file.managed
        Name: /home/RuneLite.AppImage
      Result: True
     Comment: File /home/RuneLite.AppImage exists with proper permissions. No changes made.
     Started: 17:39:22.815056
    Duration: 11.483 ms
     Changes:   
----------
          ID: /etc/skel
    Function: file.recurse
      Result: True
     Comment: The directory /etc/skel is in the correct state
     Started: 17:39:22.826623
    Duration: 266.368 ms
     Changes:   

Summary for demo
-------------
Succeeded: 11 (changed=4)
Failed:     0
-------------
Total states run:     11
Total run time:   51.966 s

Sain tilasta tämän näköisen tulosteen. Tulosteessa näkyy, että paketteja olisi jo asennettu. Tämä johtuu siitä, että ajoin aluksi tilan ilman debug modea. Pysäytin tilan ajon ctrl+c ja ajoin uudestaan debug päällä.

Tässä tilassa on vahingossa file.recurse etc/skel kansiolle ja näyttää virheellisesti, että kaikki olisi kunnossa. Huomasin testin jälkeen, että tuo cmd.run cp ei voi toimia muulla kuin minionilla, joka on masterin kanssa samalla koneella. Kokeilin vielä file.directory ja file.recurse tiloja mutta en saanut niitä toimimaan. Yksittäiset tiedostot liikkuvat minionille mutta kokonainen kansiorakenne ei toimi.

Tässä vielä kuvia ohjelmista uudella desktopilla:

![](https://i.gyazo.com/e3c9ec46a4084743d55f4d7c4329c5f3.png) Brave

![](https://i.gyazo.com/a8699518f6d5e6ea254bb7549e5e7043.png) Discord

![](https://i.gyazo.com/40da18e48bcf4303d92bf0035b8e5f5d.png) OBS studio

![](https://i.gyazo.com/c33d47b6d3bbd5ab56146edb286100ed.png) Runelite


### Lähteet:

OBS: https://obsproject.com/wiki/install-instructions#linux

Discord: https://itsfoss.com/install-discord-linux/

https://stackoverflow.com/questions/31504258/using-file-managed-for-downloading-a-file-in-salt

https://stackoverflow.com/questions/31561510/saltstack-state-to-install-deb-package-file-and-dependencies

Brave: https://brave.com/linux/

minion-master: https://terokarvinen.com/2018/salt-quickstart-salt-stack-master-and-slave-on-ubuntu-linux/


