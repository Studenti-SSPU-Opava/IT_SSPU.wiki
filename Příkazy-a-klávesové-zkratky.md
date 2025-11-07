# Git Příkazy

Kompletní přehled příkazů pro práci s Git verzovacím systémem.

## 📝 Legenda
- `""` - Vyplnit hodnotu (uvozovky nejsou součástí příkazu)
- `<>` - Volitelný parametr
- `[]` - Povinný parametr

---

## 🔧 Základní konfigurace

### Nastavit globální e-mail pro Git
Nastavení vašeho e-mailu, který bude přiřazen k vašim commitům.

```bash
git config --global user.email "vas@email.com"
```

### Nastavit globální jméno pro Git
Nastavení vašeho jména, které bude zobrazeno u vašich commitů.

```bash
git config --global user.name "Vaše Jméno"
```

---

## 📥 Klonování a stahování

### Klonovat repozitář z GitHubu
Vytvoří lokální kopii vzdáleného repozitáře.

```bash
# HTTPS metoda
git clone https://github.com/jmeno/nazev-repozitaru.git

# SSH metoda
git clone git@github.com:jmeno/nazev-repozitaru.git
```

### Stáhnout změny ze vzdáleného repozitáře
Stáhne a automaticky sloučí změny z remote repozitáře.

```bash
git pull
```

---

## 💾 Commitování změn

### Přidat všechny změny do přípravy na commit
Připraví všechny změněné soubory k commitu.

```bash
git add .
```

### Přidat konkrétní soubor
```bash
git add nazev-souboru.txt
```

### Provést commit s komentářem
Uloží změny s popisnou zprávou.

```bash
git commit -m "Popis provedených změn"
```

### Provést commit (otevře editor pro zprávu)
```bash
git commit
```

---

## 📤 Odesílání změn

### Odeslat změny na GitHub
Nahraje vaše lokální commity na remote repozitář.

```bash
# Odeslat do aktuální branch
git push

# Odeslat do konkrétní branch
git push origin nazev-branch
```

---

## 🔍 Zobrazení informací

### Zobrazit status repozitáře
```bash
git status
```

### Zobrazit historii commitů
```bash
git log
```

### Zobrazit změny v souborech
```bash
git diff
```

---

## 🌿 Práce s větvemi (branches)

### Vytvořit novou větev
```bash
git branch nazev-vetve
```

### Přepnout se na větev
```bash
git checkout nazev-vetve
```

### Vytvořit a přepnout se na novou větev
```bash
git checkout -b nazev-vetve
```

### Seznam všech větví
```bash
git branch -a
```

---

## 🔐 SSH klíče

### Kopírovat SSH klíč na server
Zkopíruje váš veřejný SSH klíč na vzdálený server pro bezpečné připojení.

```bash
ssh-copy-id uzivatelske-jmeno@ip-adresa-serveru
```

---

## 💡 Užitečné tipy

- Před každým `git push` je dobré udělat `git pull` pro stažení aktuálních změn
- Commitujte často a s popisnými zprávami
- Používejte `.gitignore` soubor pro ignorování nepotřebných souborů






# Linux Příkazy

Kompletní přehled užitečných příkazů pro práci s Linuxem.

## 📝 Legenda
- `""` - Vyplnit hodnotu (uvozovky nejsou součástí příkazu)
- `<>` - Volitelný parametr
- `[]` - Povinný parametr

---

## 📁 Správa souborů a složek

### Změnit aktuální složku (Change Directory)
```bash
cd cesta/k/slozce
```

### Vytvořit novou složku (Make Directory)
```bash
mkdir nazev-složky
```

### Vytvořit soubor
```bash
touch adresář/nazev-souboru.txt
```

### Zobrazit obsah složky
```bash
ls
ls -la  # Podrobný výpis včetně skrytých souborů
```

### Kopírovat soubor
```bash
cp zdroj cil
```

### Přesunout/přejmenovat soubor
```bash
mv zdroj cil
```

### Smazat soubor
```bash
rm nazev-souboru
```

### Smazat složku
```bash
rm -r nazev-složky
```

---

## 👤 Správa uživatelů a oprávnění

### Přepnout se na účet root (superuživatel)
```bash
sudo prikaz
```

### Přidat uživatele (jako root)
```bash
adduser název-uživatele
```

### Odebrat uživatele (jako root)
```bash
deluser název-uživatele
```

### Přidat skupinu (jako root)
```bash
addgroup název-skupiny
```

### Odebrat skupinu (jako root)
```bash
delgroup název-skupiny
```

### Přidat uživatele do skupiny (jako root)
```bash
usermod -a -G název-skupiny název-uživatele
```

### Změnit vlastnictví souboru
```bash
chown uzivatel:skupina cesta/k/souboru
```

### Změnit oprávnění souboru
```bash
chmod 755 cesta/k/souboru
# Číselné hodnoty: 7=rwx, 6=rw-, 5=r-x, 4=r--
```

---

## 📦 Správa balíčků (APT)

### Instalovat balíček pomocí APT
```bash
sudo apt install název-balíčku
```

### Aktualizovat seznam dostupných balíčků
```bash
sudo apt update
```

### Upgradovat nainstalované balíčky
```bash
sudo apt upgrade
```

### Hledat instalační balíček
```bash
apt-cache search název-balíčku
```

### Odinstalovat balíček
```bash
sudo apt remove název-balíčku
```

---

## 🌐 Síťové příkazy

### Zobrazit IP adresu v terminálu
```bash
ip addr show
# Nebo kratší verze
ip a
```

### Přihlásit se přes SSH na vzdálený server
```bash
ssh uzivatelske-jmeno@ip-adresa-serveru
```

### Odhlásit se ze SSH serveru
```bash
exit
```

### Kopírovat soubor na/z vzdáleného serveru
```bash
# Kopírování na server
scp cesta/k/souboru uzivatel@server:/cilova/cesta/

# Kopírování ze serveru
scp uzivatel@server:/cesta/k/souboru /lokalni/cesta/
```

### Test připojení k serveru
```bash
ping ip-adresa
```

---

## 📄 Práce s textovými soubory

### Zobrazit obsah souboru
```bash
cat nazev-souboru.txt
```

### Editovat soubor v Midnight Commander
```bash
mcedit nazev-souboru.txt
```

### Zobrazit začátek souboru
```bash
head nazev-souboru.txt
head -n 20 soubor.txt  # Prvních 20 řádků
```

### Zobrazit konec souboru
```bash
tail nazev-souboru.txt
tail -n 20 soubor.txt  # Posledních 20 řádků
```

### Sledovat obsah souboru v reálném čase
Užitečné pro sledování log souborů.
```bash
tail -f cesta/k/souboru.log
```

### Hledat text v souborech
```bash
grep "hledany-text" soubor.txt
grep -r "hledany-text" slozka/  # Rekurzivní hledání
```

---

## 🖥️ Správa procesů

### Zobrazit procesy
```bash
ps aux          # Všechny procesy
ps              # Pouze vaše procesy
ps ax           # Všechny aktuální procesy
```

### Interaktivní zobrazení procesů
```bash
top             # Základní monitoring
htop            # Vylepšená verze (může vyžadovat instalaci)
```

### Ukončit proces
```bash
kill PID                # Normální ukončení
kill -9 PID             # Vynucené ukončení
killall nazev-procesu   # Ukončit všechny procesy daného jména
```

### Změnit prioritu procesu
```bash
# nice: nastavit prioritu při spuštění (-20 až +19)
nice -n 10 prikaz

# renice: změnit prioritu běžícího procesu
renice -n 19 -p PID
```

### Sledovat I/O operace
```bash
iotop  # Zobrazí procesy podle využití disku
```

---

## 💾 Správa disků

### Zobrazit informace o blokových zařízeních
```bash
lsblk
```

### Zobrazit UUID disků
```bash
blkid
```

### Vytvořit souborový systém
```bash
mkfs.ext4 /dev/sdXY      # ext4
mkfs.vfat /dev/sdXY      # FAT32
mkfs.ntfs /dev/sdXY      # NTFS
```

### Připojit disk
```bash
mount /dev/sdXY /mnt/pripojny-bod
```

### Odpojit disk
```bash
umount /mnt/pripojny-bod
```

### Zobrazit využití disku
```bash
df -h               # Místo na discích
du -sh slozka/      # Velikost složky
```

---

## 📊 Systémové informace

### Zobrazit systémové zprávy
```bash
dmesg | more
dmesg | less
```

### Zobrazit logy přihlášení
```bash
last
```

### Zobrazit informace o systému
```bash
uname -a            # Všechny informace
lsb_release -a      # Informace o distribuci
```

### Zobrazit využití RAM
```bash
free -h
```

---

## 🔧 Pokročilé nástroje

### Screen - virtuální terminály
Vytváří virtuální terminály, které můžete odpojit a znovu připojit.
```bash
screen              # Spustit novou session
screen -d           # Odpojit session
screen -r           # Znovu připojit session
screen -ls          # Seznam sessions
```

### Spustit příkaz na pozadí
```bash
nohup prikaz &      # Příkaz poběží i po odhlášení
```

### Opakovat příkaz v intervalech
```bash
watch -n 2 prikaz   # Spustí příkaz každé 2 sekundy
```

### Vytvořit symbolický link
```bash
ln -s /cesta/k/zdroji /cesta/k/linku
```

### Spustit VS Code z terminálu
```bash
code .              # Otevře aktuální složku
code soubor.txt     # Otevře konkrétní soubor
```

---

## 💡 Užitečné tipy

- Použijte `man prikaz` pro zobrazení manuálové stránky k příkazu
- Použijte `prikaz --help` pro rychlou nápovědu
- Šipka nahoru/dolů v terminálu zobrazí historii příkazů
- Tab klávesa doplní názvy souborů a příkazů
- Ctrl+C ukončí běžící příkaz
- Ctrl+Z pozastaví běžící příkaz


# Windows Příkazy

Přehled užitečných příkazů pro práci s Windows.

---

## 🖥️ Základní příkazy

### Otevřít příkazový řádek (Command Prompt)
Stiskněte `Win + R` a napište:
```bash
cmd
```

### Otevřít PowerShell
Stiskněte `Win + R` a napište:
```bash
powershell
```

### Otevřít PowerShell jako správce
Stiskněte `Win + X` a vyberte "Windows PowerShell (správce)"

---

## 📁 Správa souborů

### Zobrazit obsah složky
```bash
dir
```

### Změnit složku
```bash
cd cesta\ke\slozce
```

### Vytvořit složku
```bash
mkdir název-složky
```

### Smazat soubor
```bash
del nazev-souboru.txt
```

### Smazat složku
```bash
rmdir /s název-složky
```

### Kopírovat soubor
```bash
copy zdroj cil
```

### Přesunout soubor
```bash
move zdroj cil
```

---

## 🌐 Síťové příkazy

### Zobrazit IP konfiguraci
```bash
ipconfig
ipconfig /all  # Podrobné informace
```

### Test připojení
```bash
ping adresa
```

### Zobrazit síťová připojení
```bash
netstat
netstat -an  # Všechna připojení a porty
```

### Obnovit IP adresu
```bash
ipconfig /release
ipconfig /renew
```

### Vyčistit DNS cache
```bash
ipconfig /flushdns
```

---

## 💡 Užitečné tipy

- Použijte `prikaz /?` pro zobrazení nápovědy k příkazu
- Tab klávesa doplní názvy souborů a složek
- Šipka nahoru/dolů zobrazí historii příkazů
- Pro spuštění příkazu jako správce, klikněte pravým tlačítkem na CMD/PowerShell a vyberte "Spustit jako správce"



# Užitečné Odkazy

Kolekce užitečných odkazů na tutoriály, nástroje a validátory.

---

## 🐍 Python

### Naučte se Python za hodinu
Rychlý úvod do Pythonu pro začátečníky.
- **Odkaz:** https://www.youtube.com/watch?v=kqtD5dpn9C8

### Podrobný Python tutoriál
Kompletnější tutoriál pro hlubší pochopení Pythonu.
- **Odkaz:** https://www.youtube.com/watch?v=_uQrJ0TkZlc

---

## 🌐 Web Development

### Validátor HTML stránek
Oficiální nástroj W3C pro ověření validity HTML kódu.
- **Odkaz:** https://validator.w3.org
- **Použití:** Vložte URL nebo nahrajte HTML soubor pro kontrolu chyb a varování

### CSS Validátor
Nástroj pro validaci CSS kódu.
- **Odkaz:** https://jigsaw.w3.org/css-validator/

---

## 📚 Dokumentace

### MDN Web Docs
Komplexní dokumentace pro web technologie (HTML, CSS, JavaScript).
- **Odkaz:** https://developer.mozilla.org/

### Git Dokumentace
Oficiální dokumentace pro Git.
- **Odkaz:** https://git-scm.com/doc

---

## 🔧 Online Nástroje

### GitHub
Platforma pro hosting Git repozitářů.
- **Odkaz:** https://github.com

### Stack Overflow
Q&A komunita pro programátory.
- **Odkaz:** https://stackoverflow.com

---

## 💡 Tipy

- Většina výukových videí má české titulky, které můžete zapnout v nastavení
- Pro validaci webových stránek používejte validátory pravidelně během vývoje
- Dokumentace je nejlepší zdroj informací - naučte se v ní vyhledávat




# Klávesové Zkratky

Jak psát speciální znaky na klávesnici (české rozložení, pokud není uvedeno jinak).

---

## 🔤 Speciální znaky

### Vlnovka ~
```
Alt Gr + Shift + 1
```
(Číslo 1 nahoře nad písmeny, ne v numerické klávesnici)

### Hashtag #
```
Alt Gr + X
```

### Ampersand &
```
Alt Gr + C
```

### "Trubka" (pipe) |
```
Alt Gr + W
```

### Zpětné lomítko \
```
Alt Gr + Q
```

### Složená závorka levá {
```
Alt Gr + B
```

### Složená závorka pravá }
```
Alt Gr + N
```

### Hranaté závorky [ ]
```
Alt Gr + F  (levá [)
Alt Gr + G  (pravá ])
```

### Dolní znak _
```
Shift + -  (pomlčka)
```

### Dolar $
```
Alt Gr + Ů
```

### Euro €
```
Alt Gr + E
```

### Zavináč @
```
Alt Gr + V
```

---

## 💡 Užitečné tipy

- **Alt Gr** (pravý Alt) se používá pro psaní speciálních znaků
- Na české klávesnici jsou některé znaky přístupné jen přes Alt Gr
- Pokud Alt Gr nefunguje, zkuste použít **Ctrl + Alt** současně


