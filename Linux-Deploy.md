<h1>🚀 Guide de Déploiement — WSS Server</h1>
<blockquote>
<p><strong>Objectif :</strong> déployer et maintenir le serveur WSS en environnement de production (ou staging) de manière fiable et automatisée.</p>
</blockquote>
<hr>
<h2>🧭 Aperçu</h2>
<p>Le serveur <strong>WSS</strong> est une application <strong>.NET 9</strong> auto-hébergée (Kestrel) avec une <strong>base de données PostgreSQL</strong>.<br>
Il expose des <strong>endpoints REST</strong> et <strong>SignalR hubs</strong> pour la communication temps réel avec les clients.</p>
<hr>
<h2>⚙️ Architecture</h2>
<pre><code class="language-plaintext">┌──────────────────────────────┐
│          Client TUI          │
│ (Console .NET / Flutter UI)  │
└──────────────┬───────────────┘
               │
       HTTP(S) + WebSocket
               │
┌──────────────┴───────────────┐
│         WSS Server (.NET)    │
│  ├─ REST Endpoints           │
│  ├─ SignalR Hubs             │
│  └─ EF Core + PostgreSQL     │
└──────────────┬───────────────┘
               │
         PostgreSQL DB
</code></pre>
<hr>
<h2>🧩 Prérequis</h2>
<h3>Serveur cible</h3>
<ul>
<li>
<p><strong>OS</strong> : Linux (Ubuntu 22.04+) ou Windows Server 2022</p>
</li>
<li>
<p><strong>Runtime</strong> : .NET 9 (self-contained = pas besoin d’installer le SDK)</p>
</li>
<li>
<p><strong>Ports</strong> :</p>
<ul>
<li>
<p>HTTP : <code>5176</code></p>
</li>
<li>
<p>HTTPS : <code>7032</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Base de données PostgreSQL</strong> (locale ou distante)</p>
<ul>
<li>
<p>Version ≥ 14</p>
</li>
<li>
<p>Schéma géré automatiquement par EF Core</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🗂️ Structure du déploiement</h2>
<p>Le pipeline CI/CD génère les binaires dans les artefacts compressés :</p>
<pre><code>release_artifacts/
├── server-linux-x64.zip
├── server-win-x64.zip
├── server-osx-x64.zip
└── ...
</code></pre>
<p>Chaque archive contient :</p>
<pre><code>/Server/
├── Server.exe / Server
├── appsettings.json
├── appsettings.Production.json
└── ...
</code></pre>
<hr>
<h2>🔧 Étapes de déploiement (Linux)</h2>
<h3>1. Télécharger le binaire</h3>
<p>Depuis la <strong>release GitHub</strong> (créée automatiquement par Semantic Release) :</p>
<pre><code class="language-bash">wget https://github.com/&lt;ORG&gt;/&lt;REPO&gt;/releases/latest/download/server-linux-x64.zip
unzip server-linux-x64.zip -d /opt/wss-server
cd /opt/wss-server
</code></pre>
<hr>
<h3>2. Configurer les variables d’environnement</h3>
<p>Crée un fichier <code>.env</code> (ou ajoute à ton service systemd) :</p>
<pre><code class="language-bash">DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=wss_prod
DB_USER=wss
DB_PASS=WSS
ASPNETCORE_ENVIRONMENT=Production
</code></pre>
<blockquote>
<p>💡 Les valeurs par défaut sont déjà définies dans <code>appsettings.json</code>,<br>
mais tu peux les surcharger via ces variables d’environnement.</p>
</blockquote>
<hr>
<h3>3. Créer le service systemd</h3>
<p>Crée le fichier <code>/etc/systemd/system/wss-server.service</code> :</p>
<pre><code class="language-ini">[Unit]
Description=WSS Server (.NET 9)
After=network.target postgresql.service

[Service]
WorkingDirectory=/opt/wss-server
ExecStart=/opt/wss-server/Server
EnvironmentFile=/opt/wss-server/.env
Restart=always
RestartSec=5
User=www-data
Group=www-data

[Install]
WantedBy=multi-user.target
</code></pre>
<p>Applique et démarre le service :</p>
<pre><code class="language-bash">sudo systemctl daemon-reload
sudo systemctl enable wss-server
sudo systemctl start wss-server
</code></pre>
<p>Vérifie le statut :</p>
<pre><code class="language-bash">sudo systemctl status wss-server
</code></pre>
<hr>
<h3>4. Vérifier le démarrage</h3>
<ul>
<li>
<p>Logs :</p>
<pre><code class="language-bash">journalctl -u wss-server -f
</code></pre>
</li>
<li>
<p>Swagger (si activé en mode <code>Development</code>) :<br>
👉 <a href="http://localhost:5176/swagger">http://localhost:5176/swagger</a></p>
</li>
</ul>
<hr>
<h2>🧱 Gestion de la base de données</h2>
<p>Le serveur applique automatiquement les <strong>migrations EF Core</strong> au démarrage :</p>
<pre><code class="language-csharp">context.Database.Migrate();
</code></pre>
<p>Cela crée ou met à jour les tables à chaque nouvelle version du serveur.</p>
<h3>🔁 Mise à jour automatique de statut de partie</h3>
<p>Au démarrage :</p>
<ul>
<li>
<p>Toute partie <strong>non terminée</strong> passe en statut <code>Aborted</code>.</p>
</li>
</ul>
<hr>
<h2>📦 Mises à jour</h2>
<h3>1. Télécharger la nouvelle version</h3>
<pre><code class="language-bash">wget https://github.com/&lt;ORG&gt;/&lt;REPO&gt;/releases/latest/download/server-linux-x64.zip -O /tmp/server.zip
sudo systemctl stop wss-server
sudo unzip -o /tmp/server.zip -d /opt/wss-server
sudo systemctl start wss-server
</code></pre>
<h3>2. Vérifier la version</h3>
<p>Regarde le changelog sur GitHub (créé automatiquement par Semantic Release)<br>
ou affiche la version dans les logs au lancement du service.</p>
<hr>
<h2>🧰 Maintenance et supervision</h2>

Action | Commande
-- | --
Redémarrer le service | sudo systemctl restart wss-server
Voir les logs en direct | journalctl -u wss-server -f
Mettre à jour | Télécharger nouvelle release + redémarrage
Vérifier la santé | curl http://localhost:5176/health (si endpoint ajouté)


<hr>
<h2>🧠 Bonnes pratiques</h2>
<blockquote>
<p>✅ <strong>Sécuriser la base de données</strong></p>
</blockquote>
<ul>
<li>
<p>Restreindre les accès réseau à PostgreSQL (pare-feu, <code>pg_hba.conf</code>).</p>
</li>
<li>
<p>Créer un utilisateur dédié à privilèges limités.</p>
</li>
</ul>
<blockquote>
<p>🔐 <strong>Utiliser HTTPS en production</strong></p>
</blockquote>
<ul>
<li>
<p>Configurer un certificat Let’s Encrypt ou autre.</p>
</li>
<li>
<p>Mettre à jour <code>appsettings.Production.json</code> :</p>
<pre><code class="language-json">"Kestrel": {
  "Endpoints": {
    "Https": {
      "Url": "https://0.0.0.0:7032",
      "Certificate": {
        "Path": "/etc/ssl/certs/wss-server.pfx",
        "Password": "change-me"
      }
    }
  }
}
</code></pre>
</li>
</ul>
<blockquote>
<p>🪶 <strong>Surveiller la charge</strong></p>
</blockquote>
<ul>
<li>
<p>Mettre en place <code>systemd</code> ResourceControl (CPU, RAM).</p>
</li>
<li>
<p>Intégrer Prometheus + Grafana (ou dotnet-counters pour debug local).</p>
</li>
</ul>
<hr>
<h2>🧾 Résumé rapide (TL;DR)</h2>
<pre><code class="language-bash">wget https://github.com/&lt;ORG&gt;/&lt;REPO&gt;/releases/latest/download/server-linux-x64.zip
unzip server-linux-x64.zip -d /opt/wss-server
echo "DB_HOST=..." &gt; /opt/wss-server/.env
sudo systemctl enable wss-server --now
journalctl -u wss-server -f
</code></pre>
<hr>
<h2>🏷️ Tags 📚</h2>
<p>#deployment #dotnet #server #postgresql #ops #semantic-release #systemd #linux</p>