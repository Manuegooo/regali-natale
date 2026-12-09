# Regali di Natale 🎄

Web app React + Supabase con accesso tramite magic link, database personale, budget, stato regali, ricerca ed esportazione CSV. Pubblicazione automatica con GitHub Pages.

## 1. Crea il database Supabase

1. Vai su https://supabase.com/dashboard e crea un nuovo progetto.
2. Apri **SQL Editor** > **New query**. Incolla il contenuto di `supabase/schema.sql` ed eseguilo **una sola volta**.
3. In **Project Settings > API Keys** copia la **publishable key** (`sb_publishable_...`); in **Project Settings > Data API** recupera il **Project URL**. A seconda della versione della dashboard, le voci possono essere riunite in Settings > API.
4. NON usare mai `service_role`, `secret key` o password del database nel frontend o nei secret VITE.

## 2. Carica il progetto su GitHub

1. Crea un repository, per esempio `regali-natale`, con branch principale `main`.
2. Estrai lo ZIP sul computer. Nel repository GitHub clicca **Add file > Upload files** e carica **il contenuto** della cartella, non lo ZIP. Importante: l'interfaccia Upload files potrebbe non includere cartelle nascoste come `.github`. Per includere il workflow, usa GitHub Desktop / git, oppure crea manualmente `.github/workflows/deploy.yml` dal contenuto dello ZIP.
3. In **Settings > Secrets and variables > Actions > New repository secret** crea:
   - `VITE_SUPABASE_URL`: URL del progetto Supabase.
   - `VITE_SUPABASE_PUBLISHABLE_KEY`: publishable key di Supabase.
4. In **Settings > Pages > Build and deployment > Source** seleziona **GitHub Actions**.
5. In **Actions**, avvia `Pubblica su GitHub Pages` con **Run workflow** (oppure esegui un nuovo commit su `main`).
6. Dopo il deploy, il link sarà `https://TUO-USERNAME.github.io/regali-natale/` se il repository si chiama `regali-natale`.

## 3. Configura i link di accesso Supabase

1. In Supabase vai su **Authentication > URL Configuration**.
2. Imposta **Site URL** uguale all'URL GitHub Pages completo (inclusa la barra finale).
3. Aggiungi lo stesso URL in **Redirect URLs**. Se usi un dominio personalizzato, aggiungi anche quello.
4. In **Authentication > Providers > Email**, verifica che l'accesso via email sia abilitato.
5. Apri l'app, inserisci la tua email e clicca sul link ricevuto. La prima richiesta può creare un nuovo account, a seconda delle impostazioni Auth.

**Privacy:** i dati sono protetti da Row Level Security, ma l'app pubblicata è accessibile a chi conosce l'indirizzo e l'accesso email potrebbe consentire la registrazione di altri utenti. Ogni utente vede soltanto i propri regali. Per consentire solo il tuo account, disabilita la registrazione di nuovi utenti in Supabase Auth dopo aver creato il tuo account, oppure configura un controllo di accesso più restrittivo.

## 4. Uso dal cellulare

Apri l'indirizzo GitHub Pages in Safari/Chrome, effettua l'accesso, poi usa **Aggiungi a schermata Home** dal menu del browser. Le modifiche vengono salvate nel database. Per vedere modifiche effettuate da un altro dispositivo, aggiorna la pagina o premi il pulsante ↻.

## Sviluppo locale (facoltativo)

Richiede Node.js 22+.

```bash
npm install
cp .env.example .env
# compila .env con URL e publishable key
npm run dev
```

Per i magic link in locale aggiungi anche `http://localhost:5173/` ai Redirect URLs in Supabase.

## Problemi comuni

- **App non configurata**: controlla i due GitHub Actions secrets e rilancia il workflow.
- **Link email torna a localhost o pagina errata**: correggi Site URL e Redirect URLs in Supabase.
- **Errore 'relation gifts does not exist'**: esegui `supabase/schema.sql` nel progetto giusto.
- **Nessuna email**: controlla spam, limiti e configurazione email di Supabase Auth.
- **404 dopo pubblicazione**: controlla il nome repository, Pages impostato su GitHub Actions e workflow completato.
