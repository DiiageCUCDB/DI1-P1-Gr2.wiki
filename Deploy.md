<h1>🚀 Guide de Déploiement — WSS Server (.NET 9) sur Windows Server</h1>
<blockquote>
<p><strong>Objectif :</strong> Déployer et maintenir le serveur <strong>WSS</strong> sous <strong>Windows Server</strong>, de manière stable, sécurisée et automatisée.</p>
</blockquote>
<hr>
<h2>🧭 Aperçu</h2>
<p>Le <strong>WSS Server</strong> est une application <strong>.NET 9</strong> auto-hébergée (via <strong>Kestrel</strong>), communiquant en <strong>HTTP/HTTPS</strong> et <strong>SignalR (WebSocket)</strong>.<br>
La base de données utilisée est <strong>PostgreSQL</strong>, et les schémas sont gérés automatiquement via <strong>EF Core</strong>.</p>
<hr>
<h2>🧩 Prérequis système</h2>
<h3>🖥️ Système d’exploitation</h3>
<ul>
<li>
<p><strong>Windows Server 2022</strong> (ou 2019)</p>
</li>
<li>
<p>Compte administrateur local</p>
</li>
<li>
<p>Accès Internet pour téléchargement de releases</p>
</li>
</ul>
<h3>🔧 Logiciels requis</h3>

Outil | Version minimale | Installation
-- | -- | --
.NET SDK (facultatif) | 9.x | Télécharger SDK ou Runtime
PostgreSQL | 14+ | Télécharger PostgreSQL
PowerShell 7+ | 7.2+ | Télécharger PowerShell
NSSM (facultatif, recommandé) | latest | NSSM (pour créer un service Windows facilement)


<hr>
<h2>🔒 Bonnes pratiques OPS</h2>
<blockquote>
<p>🧱 <strong>Base de données</strong></p>
</blockquote>
<ul>
<li>
<p>Restreindre l’accès réseau à PostgreSQL via pare-feu ou tunnel SSH.</p>
</li>
<li>
<p>Utiliser un utilisateur applicatif avec privilèges minimaux.</p>
</li>
</ul>
<blockquote>
<p>🔐 <strong>Sécuriser HTTPS</strong></p>
</blockquote>
<ul>
<li>
<p>Utiliser un certificat valide (ACME, Let’s Encrypt, etc.)</p>
</li>
<li>
<p>Mettre à jour <code>appsettings.Production.json</code> pour pointer vers le <code>.pfx</code>.</p>
</li>
</ul>
<blockquote>
<p>🪶 <strong>Supervision</strong></p>
</blockquote>
<ul>
<li>
<p>Intégrer <strong>Windows Event Viewer</strong>, <strong>Grafana Agent</strong>, ou <strong>Elastic Agent</strong> pour logs.</p>
</li>
<li>
<p>Planifier un backup PostgreSQL (via <code>pg_dump</code>).</p>
</li>
</ul>
<blockquote>
<p>🧩 <strong>CI/CD</strong></p>
</blockquote>
<ul>
<li>
<p>Le workflow GitHub (<code>Release &amp; Changelog</code>) publie automatiquement les binaires et changelogs.</p>
</li>
<li>
<p>Il suffit de télécharger la release correspondante depuis GitHub pour mise à jour.</p>
</li>
</ul>
<hr>
<h2>🧾 Résumé rapide (TL;DR)</h2>
<pre><code class="language-powershell">Invoke-WebRequest -Uri "https://github.com/&lt;ORG&gt;/&lt;REPO&gt;/releases/latest/download/server-win-x64.zip" -OutFile "C:\deploy\server.zip"
Expand-Archive -Path "C:\deploy\server.zip" -DestinationPath "C:\WSS\Server" -Force
nssm install WSS-Server "C:\WSS\Server\Server.exe"
nssm start WSS-Server
</code></pre>
<hr>
<h2>🏷️ Tags 📚</h2>
<p>#deployment #dotnet #windows-server #systemd-alternative #nssm #postgresql #ops #semantic-release #self-contained</p>
<hr>
<p>Souhaites-tu que je t’ajoute une <strong>section “🧑‍💻 rollback rapide”</strong> (revenir à une version précédente du serveur via backup automatique ou GitHub Releases) ?<br>
C’est souvent utile en production pour restaurer en 1 commande.</p></body></html>Parfait 👍 Voici la **version complète du guide de déploiement pour Windows Server**, adaptée à un environnement d’exploitation typique (Windows Server 2022 + PostgreSQL).
Elle suit la même logique que la version Linux, mais en utilisant les outils et conventions Windows.

---

# 🚀 Guide de Déploiement — WSS Server (.NET 9) sur Windows Server

> **Objectif :** Déployer et maintenir le serveur **WSS** sous **Windows Server**, de manière stable, sécurisée et automatisée.

---

## 🧭 Aperçu

Le **WSS Server** est une application **.NET 9** auto-hébergée (via **Kestrel**), communiquant en **HTTP/HTTPS** et **SignalR (WebSocket)**.
La base de données utilisée est **PostgreSQL**, et les schémas sont gérés automatiquement via **EF Core**.

---

## 🧩 Prérequis système

### 🖥️ Système d’exploitation

* **Windows Server 2022** (ou 2019)
* Compte administrateur local
* Accès Internet pour téléchargement de releases

### 🔧 Logiciels requis

| Outil                           | Version minimale | Installation                                                                         |
| ------------------------------- | ---------------- | ------------------------------------------------------------------------------------ |
| .NET SDK (facultatif)           | 9.x              | [[Télécharger SDK ou Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) |
| PostgreSQL                      | 14+              | [[Télécharger PostgreSQL](https://www.postgresql.org/download/windows/)](https://www.postgresql.org/download/windows/)               |
| PowerShell 7+                   | 7.2+             | [[Télécharger PowerShell](https://github.com/PowerShell/PowerShell)](https://github.com/PowerShell/PowerShell)                   |
| [NSSM](https://nssm.cc/download) *(facultatif, recommandé)* | latest           | [NSSM](https://nssm.cc/download) (pour créer un service Windows facilement)          |

---

## 🗂️ Structure du binaire

Depuis le workflow GitHub Actions, les artefacts produits sont compressés dans :

```
release_artifacts/
└── server-win-x64.zip
```

Contenu du dossier une fois extrait :

```
/Server/
├── Server.exe
├── appsettings.json
├── appsettings.Production.json
└── *.dll
```

---

## 🧰 Étapes de déploiement

### 1. Télécharger et extraire la release

Télécharge la dernière release depuis GitHub :

```powershell
Invoke-WebRequest -Uri "https://github.com/<ORG>/<REPO>/releases/latest/download/server-win-x64.zip" -OutFile "C:\deploy\server.zip"
Expand-Archive -Path "C:\deploy\server.zip" -DestinationPath "C:\WSS\Server" -Force
```

> 💡 Le répertoire final sera :
> `C:\WSS\Server`

---

### 2. Créer un fichier d’environnement

Crée `C:\WSS\Server\.env` (ou un fichier PowerShell `wss.env.ps1` si tu préfères l’approche scriptée) :

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=wss_prod
DB_USER=wss
DB_PASS=WSS
ASPNETCORE_ENVIRONMENT=Production
```

> ✅ Ces variables seront lues automatiquement par .NET au démarrage (via `Environment`).

---

### 3. Tester localement le serveur

Ouvre PowerShell dans `C:\WSS\Server` :

```powershell
cd C:\WSS\Server
.\Server.exe
```

Tu devrais voir dans la console :

```
Database migrations applied successfully.
Now listening on: http://0.0.0.0:5176
```

Teste ensuite via navigateur :

```
http://localhost:5176/swagger
```

---

## 🛠️ Configuration HTTPS (optionnelle, recommandée)

### Génération d’un certificat auto-signé

```powershell
$cert = New-SelfSignedCertificate -CertStoreLocation Cert:\LocalMachine\My -DnsName "wss.local"
Export-PfxCertificate -Cert $cert -FilePath "C:\WSS\Server\wss.pfx" -Password (ConvertTo-SecureString -String "change-me" -Force -AsPlainText)
```

### Mise à jour du fichier `appsettings.Production.json`

```json
"Kestrel": {
  "Endpoints": {
    "Https": {
      "Url": "https://0.0.0.0:7032",
      "Certificate": {
        "Path": "C:\\WSS\\Server\\wss.pfx",
        "Password": "change-me"
      }
    }
  }
}
```

---

## 🧩 Création du service Windows

### Option 1 — Avec **NSSM** *(recommandé)*

Télécharge et place `nssm.exe` dans `C:\nssm`.

Puis exécute :

```powershell
nssm install WSS-Server "C:\WSS\Server\Server.exe"
```

Dans la fenêtre NSSM :

* **Path** : `C:\WSS\Server\Server.exe`
* **Startup directory** : `C:\WSS\Server`
* **Environment** : ajoute les variables du `.env` (ou référence le fichier)
* **Startup type** : Automatic

Applique et démarre le service :

```powershell
nssm start WSS-Server
```

---

### Option 2 — Avec `sc.exe` (sans outil externe)

```powershell
sc create "WSS-Server" binPath= "C:\WSS\Server\Server.exe" start= auto
sc start "WSS-Server"
```

> ⚠️ Attention : cette méthode ne gère pas automatiquement les variables d’environnement.

---

### Vérifier le statut du service

```powershell
Get-Service WSS-Server
```

Logs en direct (PowerShell) :

```powershell
Get-Content "C:\WSS\Server\logs.txt" -Wait
```

*(ou surveiller via l’Event Viewer)*

---

## 🧱 Base de données

Le serveur applique automatiquement les migrations EF Core au démarrage :

```csharp
context.Database.Migrate();
```

Si la DB est vierge, elle sera créée.
Si des changements de modèle existent, les migrations seront appliquées.

### Vérification manuelle

Dans PowerShell :

```powershell
dotnet ef database update --project C:\WSS\Server\Server.csproj
```

---

## 🔄 Mise à jour du serveur

1. **Arrêter le service :**

   ```powershell
   nssm stop WSS-Server
   ```

2. **Télécharger la nouvelle version :**

   ```powershell
   Invoke-WebRequest -Uri "https://github.com/<ORG>/<REPO>/releases/latest/download/server-win-x64.zip" -OutFile "C:\deploy\server.zip"
   Expand-Archive -Path "C:\deploy\server.zip" -DestinationPath "C:\WSS\Server" -Force
   ```

3. **Redémarrer :**

   ```powershell
   nssm start WSS-Server
   ```

---

## 🧰 Maintenance et supervision

| Action              | Commande PowerShell                                                            |
| ------------------- | ------------------------------------------------------------------------------ |
| Démarrer le service | `Start-Service WSS-Server`                                                     |
| Arrêter le service  | `Stop-Service WSS-Server`                                                      |
| Redémarrer          | `Restart-Service WSS-Server`                                                   |
| Logs en direct      | `Get-Content "C:\WSS\Server\logs.txt" -Wait`                                   |
| Vérifier la santé   | `Invoke-WebRequest -Uri "http://localhost:5176/health"` *(si endpoint ajouté)* |

---

## 🔒 Bonnes pratiques OPS

> 🧱 **Base de données**

* Restreindre l’accès réseau à PostgreSQL via pare-feu ou tunnel SSH.
* Utiliser un utilisateur applicatif avec privilèges minimaux.

> 🔐 **Sécuriser HTTPS**

* Utiliser un certificat valide (ACME, Let’s Encrypt, etc.)
* Mettre à jour `appsettings.Production.json` pour pointer vers le `.pfx`.

> 🪶 **Supervision**

* Intégrer **Windows Event Viewer**, **Grafana Agent**, ou **Elastic Agent** pour logs.
* Planifier un backup PostgreSQL (via `pg_dump`).

> 🧩 **CI/CD**

* Le workflow GitHub (`Release & Changelog`) publie automatiquement les binaires et changelogs.
* Il suffit de télécharger la release correspondante depuis GitHub pour mise à jour.

---

## 🧾 Résumé rapide (TL;DR)

```powershell
Invoke-WebRequest -Uri "https://github.com/<ORG>/<REPO>/releases/latest/download/server-win-x64.zip" -OutFile "C:\deploy\server.zip"
Expand-Archive -Path "C:\deploy\server.zip" -DestinationPath "C:\WSS\Server" -Force
nssm install WSS-Server "C:\WSS\Server\Server.exe"
nssm start WSS-Server
```

---

## 🏷️ Tags 📚

#deployment #dotnet #windows-server #systemd-alternative #nssm #postgresql #ops #semantic-release #self-contained