# jirikhun.cz

Osobní web — Jiří Khun, programový manažer pro data a AI. Statický web bez build nástrojů: co je v repozitáři, to se nahrává na server tak, jak to je.

Hlavní verze webu je **česká** (kořen `/`). Anglická verze je na `/en/`. Návštěvníkům s prohlížečem nastaveným na češtinu nebo slovenštinu se zobrazí česká verze, ostatním anglická; ruční volba přepínačem CZ/EN má přednost a pamatuje se.

## Nasazení přes FTP

### Soubory, které se nahrávají na server (produkční web)

Při každé změně nahrát vždy vše, co se změnilo:

| Soubor / adresář | Účel |
|---|---|
| `index.html` | česká verze webu (kořen webu `/`) — obsahuje i jazykovou detekci |
| `en/index.html` | anglická verze webu (`/en/`) — nahrávat včetně adresáře `en/` |
| `cs/index.html` | jen přesměrování staré adresy `/cs/` na kořen — nahrát jednou, dál se nemění |
| `styles.css` | veškeré CSS, sdílené oběma jazykovými verzemi |
| `main.js` | veškerý JavaScript, sdílený oběma jazykovými verzemi |
| `photo.jpg` | profilová fotka (sekce O mně + náhled při sdílení odkazu) |
| `favicon.svg` | ikona webu v záložce prohlížeče |
| `robots.txt` | pokyny pro vyhledávače, odkaz na mapu webu |
| `sitemap.xml` | mapa webu (česká a anglická adresa) |

Pozor: obsahová změna se téměř vždy týká **obou** souborů `index.html` a `en/index.html` — nahrávat oba.

### Připojení

- **Složka webu na serveru:** `/public_html`
- **Přihlašovací údaje:** v `~/.netrc` pod `machine ftp.jirikhun.cz`, nikdy v repozitáři. Soubor má práva `600`.
- **Adresa pro spojení:** `dw193.nameserver.sk`. Je to stejný server jako `ftp.jirikhun.cz`, ale jen tento název sedí k certifikátu (`*.nameserver.sk`).
- **Šifrování:** vždy FTPS (explicitní TLS, port 21) se zapnutým ověřením certifikátu. Bez něj by heslo šlo po síti čitelně nebo by ho mohl získat cizí server.

### Postup nasazení (Claude na pokyn „nasaď“)

1. Vypsat soubory, které se od posledního nasazení změnily, a nechat si nahrání potvrdit. Texty jsou po nahrání hned veřejné.
2. Stáhnout ze serveru současné verze přepisovaných souborů a porovnat je s verzí v Gitu, která byla nasazená naposledy. Když se liší, nic nenahrávat a zeptat se: někdo mohl web upravit přímo na serveru.
3. Nahrát nejdřív `styles.css` a `main.js`, potom HTML, aby nová stránka nenačetla staré styly.
4. Na serveru nic nemazat bez výslovného pokynu.
5. Porovnat živé adresy se soubory v projektu (`/`, `/en/` a každý další nahraný soubor).
6. Změny commitnout, aby Git odpovídal živému webu a krok 2 příště fungoval.

Když stránka po nasazení vypadá rozházeně, prohlížeč používá starý `styles.css` z mezipaměti; pomůže Cmd+Shift+R.

### Pomocné soubory — přes FTP NENAHRÁVAT

| Soubor / adresář | Účel |
|---|---|
| `README.md` | tento soubor — dokumentace pro správu repozitáře |
| `CLAUDE.md` | instrukce pro Claude Code (AI asistent pro vývoj) |
| `.claude/` | konfigurace Claude Code (lokální dev servery) |
| `.git/` | historie verzí Gitu |

## Lokální spuštění

```bash
python -m http.server 8000
# nebo
php -S localhost:8000
```

Web pak běží na `http://localhost:8000` (CZ) a `http://localhost:8000/en/` (EN). Pozor: s prohlížečem nastaveným na jiný jazyk než čeština/slovenština vás kořen automaticky přesměruje na `/en/` — pro vynucení české verze klikněte na přepínač CZ, nebo v konzoli spusťte `localStorage.setItem('lang', 'cs')`.
