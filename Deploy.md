<h1 data-start="281" data-end="347">🚀 Guide de Déploiement — WSS Server (.NET 9) sur Windows Server</h1>
<blockquote data-start="349" data-end="476">
<p data-start="351" data-end="476"><strong data-start="351" data-end="365">Objectif :</strong> Déployer et maintenir le serveur <strong data-start="399" data-end="406">WSS</strong> sous <strong data-start="412" data-end="430">Windows Server</strong>, de manière stable, sécurisée et automatisée.</p>
</blockquote>
<hr data-start="478" data-end="481">
<h2 data-start="483" data-end="495">🧭 Aperçu</h2>
<p data-start="497" data-end="746">Le <strong data-start="500" data-end="514">WSS Server</strong> est une application <strong data-start="535" data-end="545">.NET 9</strong> auto-hébergée (via <strong data-start="565" data-end="576">Kestrel</strong>), communiquant en <strong data-start="595" data-end="609">HTTP/HTTPS</strong> et <strong data-start="613" data-end="636">SignalR (WebSocket)</strong>.<br data-start="637" data-end="640">
La base de données utilisée est <strong data-start="672" data-end="686">PostgreSQL</strong>, et les schémas sont gérés automatiquement via <strong data-start="734" data-end="745">EF Core</strong>.</p>
<hr data-start="748" data-end="751">
<h2 data-start="753" data-end="776">🧩 Prérequis système</h2>
<h3 data-start="778" data-end="808">🖥️ Système d’exploitation</h3>
<ul data-start="809" data-end="923">
<li data-start="809" data-end="844">
<p data-start="811" data-end="844"><strong data-start="811" data-end="834">Windows Server 2022</strong> (ou 2019)</p>
</li>
<li data-start="845" data-end="874">
<p data-start="847" data-end="874">Compte administrateur local</p>
</li>
<li data-start="875" data-end="923">
<p data-start="877" data-end="923">Accès Internet pour téléchargement de releases</p>
</li>
</ul>
<h3 data-start="925" data-end="948">🔧 Logiciels requis</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Outil | Version minimale | Installation
-- | -- | --
.NET SDK (facultatif) | 9.x | Télécharger SDK ou Runtime

</div></div>