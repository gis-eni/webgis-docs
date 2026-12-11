====================================
Konfiguration der Portal Applikation
====================================

Datei ``_config/portal.config``
===============================

Die Installation des Portals ist optional. Wenn WebGIS nur als API für HTML/JavaScript-Clients genutzt wird, kann darauf verzichtet werden. In diesem Fall können Kartenanwendungen jedoch nur ohne zusätzliche Werkzeuge erstellt werden. Zudem steht ohne die Installation des Portals auch kein **MapBuilder** zur Verfügung.

Diese Datei wird – falls nicht vorhanden – beim ersten Start der API mit ``Default-Werten`` angelegt. Dieser Abschnitt zeigt, wie die Datei an eigene Anforderungen für einen produktiven Betrieb angepasst werden kann.

Die Datei ist – ähnlich wie die ``api.config`` – eine XML-Datei, die verschiedene ``Schlüssel-Werte-Paare`` enthält.

.. code:: xml

  <?xml version="1.0" encoding="utf-8"?>
  <configuration>
    <appSettings>
      <!-- Shared Crypto Keys -->
      <add key="shared-crypto-keys-path" value="C:\apps\webgis/test/webgis-repository/security/keys" />

      <!-- Allgemein -->
      <add key="company" value="my-company" />
      <add key="portal-name" value="webGIS Portal" />
      <add key="portal-name-url" value="http://www.e-steiermark.com" />

      <!-- Security -->
      <!-- windows, token, clientid, forms, anonym (url) -->
      <add key="security" value="anonym" />
      <!-- erlaubte Methoden mit Beistrich getrennt, keine Leerzeichen !! -->
      <add key="security_allowed_methods" value="anonym" />

      <!-- Für die Erzeugung von Auswahllisten (Wenn Windows Auth verwendet wird) -->
      <add key="portal-windows-authentication-ldap-directory" value="LDAP://my-domain" />
      <add key="portal-windows-authentication-ldap-format" value="my-domain\{0}" />

      <add key="use-local-url-scheme" value="true" />
      <add key="allow-subscriber-user-access-page-settings" value="true" />

      <!-- Advanced Security -->
      <!-- default: true  wenn false, ist kein Login mehr möglich (Security: In Internet keine Konfiguration mehr) -->
      <add key="allow-subscriber-login" value="true" />
      <!-- Erlaubte Origins (CORS) für den HMAC-Endpunkt, mit Beistrich getrennt -->
      <add key="add-cors-origins-for-hmac" value="https://localhost,https://example.com" />

      <!-- Url zum Portal, so wie es auch vom Anwender sichtbar ist -->
      <add key="api" value="http://localhost:5001" />
      <!-- Url zum Portal, wie es von Server aus sichtbar ist -->
      <add key="api-internal-url" value="http://localhost:5001" />
      <add key="portal-url" value="http://localhost:5002" />

      <add key="portal-custom-content-rootpath"
        value="C:\apps\webgis/test/webgis-repository/portal-page-content" />
      <!-- EPSG Code der hauptsächlich verwendet wird und in dem Entfernungen gerechnet werden sollten  -->
      <add key="map-calc-crs" value="3857" />
      <!-- Progessive Web App true/false, zu Zeit nicht in Verwendung  -->
      <add key="register-serviceworker" value="false" />

      <!-- Cache  -->
      <add key="cache-provider" value="fs" />
      <!-- Gleicher Connectionstring wie in api.config  -->
      <add key="cache-connectionstring" value="C:\apps\webgis/test/webgis-repository/db/cache" />

      <!-- Cache Aside -->
      <!-- optional: leer, redis, inapp -->
      <add key="cache-aside-provider" value="inapp" />
      <!-- 3600 Sekunden caching -->  <!-- ConnectionString zu redis, zB localhost:6379 -->
      <add key="cache-aside-connectionstring" value="3600" />

      <!-- Subscriber Database -->
      <!-- GleicherConnectionstring wie in api.config  -->
      <add key="subscriber-db-connectionstring"
        value="fs:C:\apps\webgis/test/webgis-repository/db/subscriber" />

      <!-- Benutzerdefinierte Layouots erlauben   -->
      <add key="query-custom-map-layout" value="true" />
    </appSettings>
  </configuration>

Abschnitt ``Allgemein``
=======================

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``company``
     - Eindeutige Kennung für das Unternehmen des Portalbetreibers (z. B. ``e``, ``kagis``, ``sagis``). Wird für das Styling verwendet. In einem Unterverzeichnis mit diesem Kürzel können Stylesheet-Dateien gespeichert werden, die bei einem Update nicht überschrieben werden.
   * - ``portal-name``
     - Text, der in der Titelzeile aller Portalseiten angezeigt wird (Standardwert: *WebGIS Portal*).
   * - ``portal-name-url``
     - URL zur Webseite des Portalbetreibers. Wird aufgerufen, wenn der Benutzer auf den Titelzeilen-Text klickt.

.. _portal-config-security:

Abschnitt ``Security``
======================

.. seealso::

   Anhang :ref:`annex-security`: Überblick, Risikostufen und Empfehlungen für alle sicherheitsrelevanten Schlüssel.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``security``
     - Legt die Authentifizierungsmethode für die Anmeldung am Portal fest. Mögliche Werte sind ``windows`` und ``anonym``. In kundenspezifischen Installationen stehen zusätzlich ``pvp``, ``pvp2`` und ``token`` zur Verfügung.
   * - ``security_allowed_methods``
     - Erlaubt die Anmeldung mit einer anderen Methode als der in ``security`` definierten. Der gewünschte Anmeldemodus kann als URL-Parameter übergeben werden (z. B. ``&security=anonym``). Die hier aufgeführten Methoden müssen **durch Komma getrennt** angegeben werden. Ist nur eine Methode zulässig, muss sie mit dem Wert in ``security`` übereinstimmen.
   * - ``allow-subscriber-user-access-page-settings``
     - Bestimmt, ob autorisierte Subscriber Inhalte auf Portalseiten bearbeiten dürfen. In geschlossenen Systemen kann dieser Wert auf ``false`` gesetzt werden.
   * - ``use-local-url-scheme``
     - ``true`` / ``false``  
       
       In lokalen oder Offline-Umgebungen kann dieser Wert auf ``true`` gesetzt werden. In diesem Fall erfolgt der Schlüsselaustausch über eine unverschlüsselte HTTP-Verbindung **ohne SSL**. Bei einem öffentlichen Portal sollte dieser Wert auf ``false`` gesetzt sein, sodass eine verschlüsselte Verbindung über **HTTPS** gewährleistet ist.

       .. danger::  
          Dieser Wert sollte nur in lokalen oder Offline-Umgebungen (z. B. für Testzwecke) auf ``true`` gesetzt werden. Auch für Intranetanwendungen wird heute eine verschlüsselte Verbindung über SSL empfohlen.

   * - ``auth-cookie-generation``
     - Standard: leer. Beliebiger Text, der in jedes Anmelde-Cookie des Portals geschrieben wird. Wird der Wert geändert (z. B. ``2``), werden alle bestehenden Anmeldungen ungültig und alle Benutzer müssen sich neu anmelden (z. B. nach einem Sicherheitsvorfall). Bei mehreren Portal-Instanzen muss der Wert überall gleich sein. Siehe :ref:`annex-security-sessions`.

       .. versionadded:: 8.26.5001
   * - ``cookie-secure``
     - ``auto`` (Standard): Das Anmelde-Cookie des Portals erhält das *Secure*-Flag nur bei HTTPS-Aufrufen, Installationen über ``http://localhost`` oder ohne TLS funktionieren weiterhin. ``always``: immer (nur mit HTTPS verwenden), ``never``: nie. Das Cookie wird immer mit *HttpOnly* und *SameSite=Lax* gesetzt. Hinter einem TLS-terminierenden Reverse Proxy müssen die ``X-Forwarded-*``-Header korrekt weitergegeben werden, damit ``auto`` HTTPS erkennt.

       .. versionadded:: 8.26.4601
   * - ``allowed-redirect-hosts``
     - Kommagetrennte Liste von Hosts, auf die eine Weiterleitung nach der Anmeldung (``/hmac?redirect=...``, z. B. für DataLinq-Seiten, wenn OpenID Connect oder Azure AD verwendet wird) zeigen darf. Beispiel: ``reports.example.com,*.example.com``

       Der Host der Portal-Url und der API-Url sind immer erlaubt. Es sind nur ``http``- und ``https``-Ziele zulässig. Nicht erlaubte Ziele werden nicht signiert und die Weiterleitung wird verworfen. Mit ``*.`` am Anfang werden auch alle Subdomains erlaubt. Es sollten nur **eigene** Hosts eingetragen werden. Siehe :ref:`annex-security-redirects`.

       .. versionadded:: 8.26.4601
   * - `encode-app-template-query-parameters`
     - Standard: `true`. Werte, die einer Portal-App über `?parameters=key=value|...` übergeben werden, werden für JavaScript-Strings codiert. Platzhalter, die im Template außerhalb eines Strings stehen (z. B. `{{title}}`), sowie Werte, die mit `javascript:`, `vbscript:` oder `data:` beginnen, werden dabei nicht ersetzt. Mit `false` werden die Werte wie bisher unverändert eingesetzt (unsicher, Cross-Site-Scripting). In der App gespeicherte Parameter sind nicht betroffen.

       .. versionadded:: 8.26.4904
   * - ``instance-profile``
     - ``internet`` oder ``intranet``. Gibt an, wie das Portal betrieben wird. Der :ref:`Security-Bericht <annex-security-report>` der API zeigt für das Portal dann nur die Bewertung für dieses Profil. Ohne Eintrag werden beide Bewertungen angezeigt.

       .. versionadded:: 8.26.4901
   * - ``hmac-key-lifetime-minutes``
     - .. _portal-config-hmac-key-lifetime:

       Lebensdauer (Minuten) der HMAC-Schlüssel, die das Portal für angemeldete Benutzer erzeugt. ``0`` (Standard) = Standard des Caches (7 Tage).
       Für anonyme Benutzer bleibt der Schlüssel unbegrenzt gültig. Die übrigen HMAC-Einstellungen (Mindestversion, Zeitfenster) werden in der
       ``api.config`` festgelegt, siehe :ref:`api-config-security-hmac`.

       .. versionadded:: 8.26.4904

Zusätzlich können hier optionale Anmeldeinformationen für gesicherte Endpunkte definiert werden, 
z. B. für das Löschen des (User) Caches. Diese Endpunkte sollten mit einem Passwort geschützt werden, um unbefugten Zugriff zu verhindern. 
Die folgenden Schlüssel ermöglichen die Konfiguration dieser Anmeldeinformationen:

.. code-block:: xml

  <section name="security">
      <!-- optional: credentials for secured endpoints, e.g. cache/clear -->
      <add key="secure-endpoint-url-password" value="****************************" />
      <add key="secure-endpoint-basicauth-username" value="admin" />
      <add key="secure-endpoint-basicauth-password" value="**************************************" />

      <!-- default: false. true disables the validation of TLS server certificates for outbound connections (not recommended) -->
      <add key="allow-untrusted-server-certificates" value="false" />
  </section>

.. versionchanged:: 8.26.4301
   Serverzertifikate bei ausgehenden HTTPS-Verbindungen werden jetzt standardmäßig geprüft. Bei internen Diensten mit selbstsignierten Zertifikaten
   sollte die interne CA im Zertifikatsspeicher des Servers installiert werden. Nur wenn das nicht möglich ist, kann die Prüfung mit
   ``allow-untrusted-server-certificates`` auf ``true`` abgeschaltet werden (Sicherheitsrisiko: Man-in-the-Middle). Details siehe :ref:`api-config-security-untrusted-certificates`.


Abschnitt ``Auswahllisten``
===========================

Bei Verwendung der Windows-Authentifizierung können hier Konfigurationswerte für das **LDAP-Verzeichnis** definiert werden. Diese Werte werden beispielsweise genutzt, wenn einem Subscriber Berechtigungen für eine Portalseite zugewiesen werden. Die möglichen Optionen werden dann in **Auswahllisten** zur Verfügung gestellt.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``portal-windows-authentication-ldap-directory``
     - Gibt das **LDAP-Verzeichnis** an, das für die Authentifizierung verwendet wird.  
       Beispiel: ``LDAP://Domäne.at``
   * - ``portal-windows-authentication-ldap-format``
     - Definiert das **Format für die Anmeldung** im LDAP-Verzeichnis.  
       Beispiel: ``Domäne\{0}``

.. _portal-config-cache:

Abschnitt ``Cache Datenbank``
=============================

Diese Datenbank speichert die **Sessions**. Sie muss die Tabelle ``webgis_cache`` enthalten (siehe oben). Wird zusätzlich die **Portal-Anwendung** genutzt, müssen sowohl die **API** als auch das **Portal** denselben Session-Cache verwenden.

Die Werte müssen mit denen in der ``api.config`` übereinstimmen:

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``cache-provider``
     - Definiert den Speicherort des Caches.  
       
       Mögliche Werte: 
       
       - ``db``: für eine Datenbank
       - ``fs``: für das Dateisystem

       Im Cache werden auch die Anmeldungen (Sitzungen) des Portals gespeichert. Ohne ``cache-provider`` ist keine Anmeldung am Portal möglich (Warnung im Logfile beim Start).

       .. versionchanged:: 8.26.5001
          Portal-Sitzungen werden im Cache gespeichert.
   * - ``cache-connectionstring``
     - Connection-String für die Datenbank oder Pfad im Filesystem.


Abschnitt ``Cache Aside`` (optional)
====================================

Die hier angegebenen Werte müssen mit denen in der ``api.config`` übereinstimmen.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``cache-aside-provider``
     - Bestimmt den **Cache-Mechanismus** für das **Cache-Aside-Verfahren**.  
       
       Mögliche Werte: ``redis``, ``inapp`` oder leer (kein Cache Aside).
   * - ``cache-aside-connectionstring``
     - Definiert die Verbindungseinstellungen für den Cache-Anbieter.  

       Beispiel: ``localhost:6379`` für Redis oder eine Zeitangabe in Sekunden für In-App-Caching (z. B. ``3600``)

.. _portal-config-subscriber-db:

Abschnitt ``Subscriber Datenbank``
==================================

Die hier angegebenen Werte müssen mit denen in der ``api.config`` übereinstimmen.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``subscriber-db-connectionstring``
     - Connection-String zur zuvor eingerichteten Datenbank oder Pfad zum entsprechenden Verzeichnis im Filesystem.

Abschnitt ``Urls``
==================

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``api``
     - URL zur API, wie sie für den Anwender sichtbar ist.
   * - ``api-internal-url``
     - Interne URL, die vom Portal für die Kommunikation mit der API genutzt wird, z. B. für den Zugriff auf den Storage. Wenn beide Anwendungen auf demselben Server installiert sind, kann eine lokale Adresse verwendet werden, z. B. ``http://localhost/webgis-api``. Standardmäßig kann hier der gleiche Wert wie bei ``api`` gesetzt werden.
   * - ``portal-url``
     - URL des Portals (dieser Anwendung), wie sie für den Anwender sichtbar ist. Diese wird beispielsweise verwendet, um Links für das Teilen von Karten zu generieren.

.. _portal-config-advanced-security:

Abschnitt ``Advanced Security``
===============================

.. seealso::

   Anhang :ref:`annex-security-cors` und :ref:`annex-cors` sowie :ref:`annex-security-keys`.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``allow-subscriber-login``
     - Steuert, ob sich Subscriber an dieser Instanz anmelden können. Eine detaillierte Beschreibung dieses Schlüssels befindet sich in der ``api.config`` unter dem Abschnitt ``Subscriber Registration``.

       Ab Version 8.26.5001: Bei ``false`` ist auch die Anmeldung als Administrator (``/auth/loginAsAdmin``) gesperrt. Das Anmelde-Cookie des Portals wird nur verwendet, wenn eine Anmeldemethode es benötigt (:ref:`Details <annex-security-cookies-required>`).
   * - ``query-custom-map-layout``
     - Ermöglicht die Verwendung benutzerdefinierter Layouts im Kartenviewer, abhängig von der Bildschirmgröße. Mit diesem Schlüssel kann festgelegt werden, ob benutzerdefinierte Layouts zugelassen (``true``) oder untersagt (``false``) werden.
   * - ``add-cors-origins-for-hmac``
     - Kommagetrennte Liste der Origins (Server), von denen aus der ``hmac``-Endpunkt des Portals (``https://webgisserver.com/portal/hmac``) per Browser aufgerufen werden darf (CORS-Policy). Beispiel: ``https://localhost,https://example.com``

       Über diesen Endpunkt werden Zugangsdaten (Keys) für den Zugriff auf die API für den aktuell angemeldeten Benutzer abgeholt. Das darf nicht von beliebigen Seiten aus möglich sein: Eine Schadseite könnte sonst im Hintergrund den ``hmac``-Request aufrufen und Keys für den Besucher der Seite abfragen. Daher müssen hier alle Drittseiten angeführt werden, in die eine WebGIS API Anwendung eingebunden ist. Die Angabe erfolgt mit Schema und ggf. Port, ohne Pfad (z. B. ``https://example.com``). Seiten, die auf demselben Server wie das Portal liegen, sind davon nicht betroffen.

       Der Wert ``~`` ist ein Wildcard und erlaubt **alle** Seiten.

       Eine ausführliche Erklärung mit Beispiel steht im Anhang: :ref:`annex-cors`.

       .. danger::
          Der Wildcard ``~`` sollte nur in Ausnahmefällen zum Testen verwendet werden und niemals in einer Produktionsumgebung, da damit jede beliebige Webseite Zugangsdaten für angemeldete Benutzer abfragen kann.

   * - ``add-cors-origins-for-default``
     - Kommagetrennte Liste zusätzlicher Origins (Server), die Aufrufe an das Portal (alle Seiten außer ``hmac``) per Browser **mit Anmeldung (Cookies)** durchführen dürfen. Beispiel: ``https://example.com``

       Die Portal-Url und die API-Url sind immer erlaubt und müssen nicht angegeben werden. Aufrufe von nicht angeführten Origins werden vom Browser blockiert. Normalerweise ist hier kein Eintrag notwendig. Die Angabe erfolgt mit Schema und ggf. Port, ohne Pfad (z. B. ``https://example.com``). Für den ``hmac``-Endpunkt gilt ``add-cors-origins-for-hmac``.

       Der Wert ``~`` ist ein Wildcard und erlaubt **alle** Seiten. Beim Start der Anwendung wird in diesem Fall eine Warnung ins Logfile geschrieben.

       Bisher wurde für diese Aufrufe jede anfragende Origin (inklusive Anmeldung) erlaubt. Seiten auf fremden Servern müssen nun hier angeführt werden.

       .. danger::
          Der Wildcard ``~`` sollte nur in Ausnahmefällen zum Testen verwendet werden und niemals in einer Produktionsumgebung.
   * - ``cors-default-allow-any-origin-without-credentials``
     - Standard: ``false``. Bei ``true`` dürfen auch nicht in ``add-cors-origins-for-default`` angeführte Origins Antworten des Portals lesen, jedoch **ohne** Anmeldung (Cookies). Nur notwendig, wenn fremde Seiten öffentliche Portal-Seiten ohne Anmeldung abrufen.

Abschnitt ``Logging``
=====================

.. code-block:: xml

   <!-- only for debugging, never in production -->
   <add key="trace" value="true" />
   <add key="tracePath" value="C:\\apps\\webgis\\local\\webgis-repository\\logs" />

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``trace``
     - Aktiviert das Logging für Debugging-Zwecke. Bei Aktivierung wird eine ``trace.log``-Datei im angegebenen Verzeichnis erstellt. Das Logging enthält beispielsweise Informationen zu den Anmeldeparametern eines Nutzers.
     
       .. danger::
      
          Diese Funktion sollte ausschließlich zu Debugging-Zwecken genutzt und niemals in einer Produktionsumgebung aktiviert werden.

   * - ``tracePath``
     - Definiert das Verzeichnis, in dem die ``trace.log``-Datei gespeichert wird.


