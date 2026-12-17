# Ciao! Questo è Trasloco 📦

**Trasloco** aggiunge la voce **«Move to…»** al menu del tasto destro del Finder. Selezioni file o cartelle, clic destro → *Move to…*, scegli la cartella e vengono spostati lì. Niente più trascinamenti tra due finestre, niente «copia e poi cancella».

* Funziona con **qualsiasi file o cartella**, ovunque, anche sui dischi esterni.
* Funziona con **più elementi insieme**.
* Se nella cartella c'è già qualcosa con lo stesso nome, ti chiede: **Rinomina** (tiene entrambi, es. «foto 2.jpg»), **Sostituisci** (il vecchio va nel Cestino, non è perso) o **Annulla**.
* Gli elementi vengono **spostati**, non copiati.

---

### 🚀 Download e installazione

👉 **[Scarica l'ultima versione di Trasloco (.zip)](https://github.com/stegidi/trasloco-releases/releases/latest/download/Trasloco.zip)**

#### 1. Trascina l'app
Apri lo zip ed estrai **`Trasloco.app`**. Poi **trascinala nella cartella Applicazioni** (deve stare lì: da Download la voce nel menu non compare).

#### 2. Il primo avvio (perché macOS mostra un avviso?)
Ho fatto Trasloco per me e per voi amici, quindi non pago ad Apple i 99 $ all'anno per diventare «sviluppatore identificato». Per questo, la prima volta macOS dice che *non può verificare l'app*. Si sistema in un minuto, una volta sola:

1. Apri **Trasloco** dalla cartella Applicazioni. Compare l'avviso: clicca **Fine** (non «Sposta nel Cestino»).
2. Apri **Impostazioni di Sistema → Privacy e sicurezza** e scorri in basso fino a *«Trasloco è stato bloccato…»*.
3. Clicca **Apri comunque** e conferma con la password del Mac (o Touch ID).

*(Oppure, dal Terminale, incolla questo comando e premi Invio, poi apri Trasloco normalmente:)*
```bash
xattr -cr /Applications/Trasloco.app
```

#### 3. Accendi la voce nel menu
Si apre una finestrella di Trasloco: se dice **⚠️ Spenta**, clicca **Apri impostazioni estensioni…** e attiva **Trasloco** tra le estensioni del Finder (in **Impostazioni di Sistema → Generali → Elementi login ed estensioni**, sezione *Estensioni*). Quando torni alla finestrella deve dire **✅ Attiva**.

Ora fai clic destro su un file nel Finder: trovi **Move to…**.

#### 4. I permessi
La prima volta che sposti qualcosa dalla Scrivania, da Documenti, da Download o da un disco esterno, macOS chiede *«Trasloco vuole accedere a…»*: clicca **Consenti**. Serve a Trasloco per spostare i file che scegli tu, nient'altro.

---

### 🆘 La voce «Move to…» è sparita (es. dopo un aggiornamento di macOS)

1. Apri **Trasloco** da Applicazioni: la finestrella ti dice se l'estensione è spenta. Clicca **Apri impostazioni estensioni…** e riaccendila.
2. Se è già accesa ma la voce non c'è: spegnila e riaccendila, poi riavvia il Finder (tieni premuto **Opzione**, clic destro sull'icona del Finder nel Dock → **Riapri**).
3. Ancora niente? Trascina di nuovo **Trasloco.app** in Applicazioni (sostituisci), aprila una volta e ripeti il punto 1. Come ultima spiaggia riavvia il Mac.

---

### 🔄 E gli aggiornamenti?

**Non devi fare niente.** Trasloco controlla da solo se ci sono nuove versioni quando lo usi, te lo dice e con un clic si aggiorna. Puoi controllare quando vuoi aprendo Trasloco da Applicazioni → **Controlla aggiornamenti**.

---

<details>
<summary>🇬🇧 English version (click to expand)</summary>

### Meet Trasloco 📦

**Trasloco** adds **"Move to…"** ("Move to…") to the Finder's right-click menu. Select files or folders, right-click → *Move to…*, pick a folder and they are moved there (never copied). Works anywhere, external disks included, with multiple items. On a name clash it asks: **Rinomina** (keep both), **Sostituisci** (replace; the old item goes to the Trash) or **Annulla** (cancel).

#### Install

👉 **[Download the latest release (.zip)](https://github.com/stegidi/trasloco-releases/releases/latest/download/Trasloco.zip)**

1. Unzip and drag **`Trasloco.app`** into **Applications**.
2. **First launch**: I don't pay Apple $99/year to be an "identified developer", so macOS can't verify the app. Open Trasloco, click **Done**, then **System Settings → Privacy & Security**, scroll to *"Trasloco was blocked…"*, click **Open Anyway**. Only once. *(Or in Terminal: `xattr -cr /Applications/Trasloco.app`.)*
3. **Turn it on**: in the small Trasloco window click **Apri impostazioni estensioni…** and enable Trasloco under **System Settings → General → Login Items & Extensions → Extensions**.
4. When macOS asks *"Trasloco would like to access…"* (Desktop, Documents, Downloads, external disks), click **Allow**.

**Menu item gone (e.g. after a macOS update)?** Open Trasloco, re-enable the extension (or toggle it off and on), then relaunch Finder (Option + right-click the Finder icon in the Dock → Relaunch).

#### Updates
Automatic: Trasloco tells you and updates itself. You can also open Trasloco → **Controlla aggiornamenti**.

</details>
