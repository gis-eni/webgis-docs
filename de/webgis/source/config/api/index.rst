=================================
Konfiguration der API-Applikation
=================================

Datei ``_config/api.config``
============================

Falls diese Datei nicht existiert, wird sie beim ersten Start der API mit Standardwerten automatisch angelegt. In diesem Abschnitt wird gezeigt, wie sie für den **produktiven Betrieb** angepasst werden kann.

Die Datei ist eine **XML-Konfigurationsdatei**, die verschiedene **Schlüssel-Werte-Paare** enthält.

.. code-block:: xml

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
        <appSettings>

            <!-- App Roles -->
            <add key="app-roles" value="all" />

            ...

        </appSettings>
    </configuration>


Im Folgenden findet sich eine Übersicht der wichtigsten Konfigurationsparameter.

Abschnitt ``CMS``
-----------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``cmspath_default``, ``cmspath_custom``
     - Pfade zu den CMS-Dateien, die in die API eingebunden werden. Die Namen der CMS-Dateien sollten nachträglich nicht mehr geändert werden, da sie zur eindeutigen Identifikation beim Erstellen von Karten verwendet werden.
   * - ``cmsgdischema_default``
     - Standardmäßig verwendetes GDI-Schema aus dem CMS. Falls leer, wird kein spezifisches Schema vorgegeben.
   * - ``outputPath``
     - Pfad zum Output-Verzeichnis, in dem Bilder und generierte Dateien abgelegt werden. Die Webapplikation sollte darauf zugreifen und Schreibrechte besitzen.
   * - ``outputUrl``
     - URL des Output-Verzeichnisses, die für den Anwender erreichbar sein muss. Dies kann ein virtuelles Verzeichnis sein, sollte aber nicht über den Browser aufgelistet werden können.
   * - ``server-side-configuration-path``
     - Pfad zur serverseitigen Konfiguration der API. In diesem Verzeichnis befinden sich Konfigurationsdateien für die komplette Instanz, einschließlich ``etc`` (z. B. Drucklayouts) und ``config``.
   * - ``allow-branches``
     - Ist dieser Wert ``true``, sucht die API unterhalb jeder CMS-Datei (``cmspath_...``) im Ordner ``branches/`` nach Branch-Deploys aus dem WebGIS CMS und akzeptiert Branch-Uploads. Kartenautoren können diese Branches dann im Portal auswählen und testen (siehe :ref:`cms-deploy-branch` und :ref:`portal-branches`). Standard: ``false``.

       Sollte nur auf Entwicklungs- und Testsystemen aktiviert werden.

       .. code-block:: xml

           <add key="allow-branches" value="true" />

       .. versionadded:: 9.26.4102

Abschnitt ``Proj4 Database``
-----------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``p4database``
     - Connection-String zu einer Datenbank, die Projektionsinformationen enthält (Tabelle ``P4``). Hier kann die gleiche Datenbank angegeben werden, die auch von WebGIS genutzt wird. Dieser Schlüssel wird nur aus Kompatibilitätsgründen zu WebGIS bereitgestellt. Möchte man die Standard-Projektionsinformationen verwenden, reicht es, ``value="#"`` anzugeben.
     

Abschnitt ``Cache Datenbank``
-----------------------------

In dieser Datenbank werden die **Sessions** gespeichert. Sie muss die Tabelle ``webgis_cache`` enthalten (siehe unten). Wird zusätzlich die **Portal-Anwendung** genutzt, müssen beide Systeme denselben **Session-Cache** verwenden. Alternativ kann der Cache im **Dateisystem** abgelegt werden, wodurch keine Datenbank-Tabelle erforderlich ist.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``cache-provider``
     - Bestimmt, ob die Cache-Datenbank als **Datenbank** (``db``) oder im **Dateisystem** (``fs``) abgelegt wird.
   * - ``cache-connectionstring``
     - Connection-String zur Datenbank oder Pfad im Dateisystem.

Abschnitt ``Cache Aside``
------------------------------------

Um die Anzahl der Zugriffe auf die **Cache-Datenbank** zu reduzieren (da bei jedem API-Request darauf zugegriffen wird), empfiehlt es sich für **hoch ausgelastete Instanzen**, einen **zusätzlichen Cache** neben der Datenbank einzurichten. Dadurch werden schnelle Zugriffe ermöglicht.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``cache-aside-provider``
     - Definiert den verwendeten **Side-Cache**:

       - ``redis``: Redis-Cache verwenden (ermöglicht die gemeinsame Nutzung durch mehrere Instanzen).  
       - ``InApp``: InApp-Cache verwenden (Daten werden direkt im Speicher der Anwendung gehalten).  
       - ``""``: Kein Cache-Aside aktiv.
   * - ``cache-aside-connectionstring``
     - Der zugehörige **Connection-String**. 

       - Für **Redis** z. B. ``localhost:6379``.  
       - Für **InApp** wird hier die Zeit in Sekunden angegeben, für die ein Wert im Side-Cache gehalten werden soll (z. B. ``3600`` für eine Stunde).

.. _api-config-subscriber-db:

Abschnitt ``Subscriber Datenbank``
----------------------------------

Subscriber sind Benutzer, die sich am **WebGIS-Portal** anmelden können, um Karten zu erstellen. Die Informationen dieser Benutzer können entweder in einer **Datenbank** oder vereinfacht im **Dateisystem** gespeichert werden.  
Für die Speicherung im Dateisystem kann der Connection-String wie folgt angegeben werden:  
``value="fs:C:\webgis\webgis-repository\..."``

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``subscriber-db-connectionstring``
     - Connection-String zur **Subscriber-Datenbank** oder zum Speicherort im Dateisystem.
   * - ``subscriber-admins``
     - Liste von **Administrator-Subscriber-Namen**, durch Komma getrennt (z. B. ``admin``). Diese Benutzer können andere Profile verwalten (löschen, ändern usw.).

.. _api-config-subscriber-registration:

Abschnitt ``Subscriber Registration``
-------------------------------------

.. seealso::

   Anhang :ref:`annex-security-subscriber-login`: Empfehlungen für Internet und Intranet.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow-subscriber-login``
     - Gibt an, ob sich Subscriber in dieser Instanz anmelden können (``true`` oder ``false``).  
       Diese Option ist für geschlossene Instanzen sinnvoll, die ausschließlich von einem Administrator verwaltet werden. Dadurch wird böswilliger Zugriff auf die Konfiguration verhindert.

       Beispiel: Eine **Intranet-Instanz** könnte zur Konfiguration genutzt werden, während die **Internet-Instanz** für den Zugriff gesperrt ist. Beide Instanzen können sich den **Storage** teilen oder dieser kann zwischen ihnen kopiert werden.

       Ab Version 8.26.5001: Bei ``false`` sind auch die Anmeldung mit ClientId/ClientSecret (``/rest/login``) und die Selbstregistrierung gesperrt, das Anmelde-Cookie der API wird nicht verwendet (:ref:`Details <annex-security-cookies-required>`).
   * - ``subscriber-login-allowed-redirect-hosts``
     - Optionale, kommagetrennte Liste von Hosts (``host`` oder ``host:port``), auf die nach einem Subscriber-Login weitergeleitet werden darf (z. B. wenn das Portal über einen anderen Hostnamen als ``portal-url`` erreichbar ist).

       Der Host von ``portal-url`` (Pfad ``/auth/loginAsAdmin/...``) ist immer erlaubt. Andere Weiterleitungsziele werden mit ``400 Bad Request`` abgelehnt.

       Ab Version 8.26.4301.
   * - ``allow-register-new-subscribers``
     - Gibt an, ob sich neue Subscriber selbst für die API registrieren dürfen (``true`` oder ``false``).

       - Bei der **Erstinstallation** sollte dieser Wert auf ``true`` gesetzt werden, damit mindestens ein Administrator-Subscriber erstellt werden kann.  
       - Anschließend kann der Wert auf ``false`` gesetzt werden. Es empfiehlt sich dann, eine separate **Intranet- oder Testinstanz** der API bereitzustellen, auf die nur der Administrator Zugriff hat und über die bei Bedarf neue Subscriber angelegt werden können. Diese Instanz muss auf die gleiche **Datenbank** zugreifen.

       Ab Version 8.26.5001 wirkt der Wert nur, wenn auch ``allow-subscriber-login`` = ``true`` ist.
   * - ``subscription-tools``
     - Bestimmt, welche Funktionen ein Subscriber im **Portal** erstellen darf.

       Mögliche Werte:  
       - ``clients``: Erlaubt das Erstellen von Clients.  
       - ``portal-pages``: Erlaubt das Erstellen von Portal-Seiten.  
       - ``dataLinq-endpoints``: Erlaubt das Erstellen von DataLinq-Endpunkten.


Abschnitt ``Api/Portal Url``
----------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``api-url``
     - URL der API, wie sie für den Anwender sichtbar ist.
   * - ``portal-url``
     - URL des Portals, wie es für den Anwender sichtbar ist.
   * - ``portal-internal-url``
     - Die API muss mit dem Portal kommunizieren können, z. B. um Auswahllisten für die Authentifizierung zu befüllen. Hier empfiehlt sich eine **interne URL**, falls beide Anwendungen auf demselben Server installiert sind (z. B. ``http://localhost/webgis-portal``). Wird dieser Wert nicht gesetzt, nutzt die API automatisch ``portal-url`` für interne Anfragen.

Abschnitt ``Storage``
---------------------

Benutzerprojekte, Inhalte von Portalseiten usw. werden hier gespeichert. Es handelt sich **nicht** um eine klassische Datenbank, sondern um eine **Dateisystem-basierte Speicherung** (Blobs).

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``storage-rootpath``
     - Pfad zu einem Verzeichnis, das als **Storage** verwendet wird. Das Verzeichnis kann jederzeit geändert werden, indem der Inhalt an einen anderen Speicherort kopiert wird.

       .. important::  
          Die API-Applikation benötigt **Lese- und Schreibrechte** für dieses Verzeichnis!

Abschnitt ``Marker``
--------------------

* ``default-marker-colors``
  Verwendet man dynamische Marker (empfohlen), können hier die Standardfarbwerte für die Marker definiert werden. Der Wert muss mit Beistrich getrennt aus drei Hexwerten für Füllfarbe, Umrandungsfarbe und Textfarbe bestehen, z.B.: ``82C828,b5dbad,fff``.
  
  Wie Dynamische Marker in den Viewer eingebunden werden, wird in der ``custom.js`` Beschreibung gezeigt:
 
  https://docs.webgiscloud.com/de/webgis/apps/viewer/customjs/benutzerdefmarker.html
  
  Verwendet man die ``custom-recommendtion.js``, werden dynamische Marker automatisch für Suchergebnisse verwendet.

  .. note::

     Änderung dieses Wertes werden nicht zwingend sofort sichtbar, weil Marker am Client gecached werden => Browser Cache leeren!

* ``default-text-download-encoding``
  Werden vom Anwender beispielsweise CSV Dateien heruntergeladen, muss das Encoding so eingestellt werden, dass alle enthaltenen Sonderzeichen richtig codiert werden. Der Name des *Encodings* kann hier eingestellt werden. Der Default Wert ist ``iso-8859-1`` und sollte alle deutschen Sonderzeichen berücksichtigen. Welche Werte möglich sind, ist ersichtlich, wenn man ``/admin/info`` Seite für die API aufruft. Dort wird auch angezeigt, welches *Encoding* aktuell verwendet wird.

.. _api-config-logging:

Abschnitt ``Logging``
---------------------

.. note::

   WebGIS unterscheidet zwei weitgehend unabhängige Logging-Ebenen: Das **GeoService
   Performance-/Exception-Logging** (``logging-type``), das hier beschrieben wird, und das
   allgemeine **Applikations-/Host-Logging** von ASP.NET Core (Konsole, OpenTelemetry,
   Serilog-Sinks, Seq, ...), siehe :doc:`../appsettings-json` und :doc:`../../annex/logging`.

.. code-block:: xml

  <!-- Logging (optional) -->
  <!-- Kommagetrennte Liste: files, microsoft, sqlserver, postgres, sqlite, oracle (beliebige Kombination) -->
  <add key="logging-type" value="files" />
  <!-- Pfad für das Logging: Verzeichnis muss für WebGIS Schreibrechte aufweisen -->
  <add key="Log_Path" value="C:\\apps\\webgis\\local\\webgis-repository\\logs" />

  <add key="logging-log-performance" value="true" />
  <add key="Log_Performance_Columns" value="SESSIONID;MAPREQUESTID;CLIENTIP;DATE;TIME;MAPNAME;USERNAME;X;Y;SCALE" />
  <add key="logging-log-exceptions" value="true" />

  <!-- optional: wie Benutzernamen in den Performance-/Exception-Logs gespeichert werden: "plaintext" (default), "hash", "none", "domain", "masked", "domainhash", "partial", "prefix" -->
  <add key="logging-username-mode" value="plaintext" />

  <!-- nur für die Datenbank-basierten Typen unten erforderlich -->
  <add key="logging-sqlserver-connectionstring" value="Server=sql-host;Database=webgis;User Id=webgis;Password=...;" />
  <add key="logging-postgres-connectionstring" value="Host=pg-host;Database=webgis;Username=webgis;Password=...;" />
  <add key="logging-oracle-connectionstring" value="Data Source=ora-host:1521/orclpdb;User Id=webgis;Password=...;" />
  <add key="logging-sqlite-connectionstring" value="Data Source=C:\\apps\\webgis\\local\\webgis-repository\\logs\\webgis.db" />

  <!-- Nur für Debugging, nicht in Produktion verwenden -->
  <add key="trace" value="true" />
  <add key="logging-log-service-requests" value="true" />

``logging-type`` ist eine **kommagetrennte Liste** aus einem oder mehreren der Werte ``files``,
``microsoft``, ``sqlserver``, ``postgres``, ``sqlite``, ``oracle`` (z. B. ``"files,microsoft"``
oder ``"files,sqlserver"``). Alle angegebenen Backends sind **gleichzeitig aktiv**: Jeder
``GetMap``-/``GetSelection``-/``GetLegend``-/``GetPrintImage``-/Druckjob-Request wird zeitgemessen
und an **alle** konfigurierten Backends gemeldet (Exceptions ebenso).
``logging-log-performance``/``logging-log-exceptions`` schalten Performance- bzw.
Exception-Logging weiterhin für **alle** konfigurierten Typen gemeinsam ein oder aus (nicht pro
Backend).

- ``files`` schreibt die klassischen CSV-Logdateien nach ``Log_Path`` (``webgis_performance.csv``,
  ``webgis_exceptions.csv``).
- ``microsoft`` leitet dieselben Ereignisse zusätzlich über ``Microsoft.Extensions.Logging``
  (``ILogger``) - das ist der Einstiegspunkt in das allgemeine Applikations-/Host-Logging, siehe
  :doc:`../../annex/logging`.
- ``sqlserver``/``postgres``/``sqlite``/``oracle`` schreiben direkt in die Tabellen
  ``webgis_performance``/``webgis_exceptions`` einer relationalen Datenbank, konfiguriert über
  die Schlüssel ``logging-sqlserver-connectionstring``/``logging-postgres-connectionstring``/
  ``logging-sqlite-connectionstring``/``logging-oracle-connectionstring``. Die Tabellen werden
  beim ersten Gebrauch **automatisch angelegt** - es ist keine manuelle Migration nötig. (Das
  sind eigenständige, für GeoService-Performance-/Exception-Daten vorgesehene Tabellen - nicht zu
  verwechseln mit den generischen Serilog-DB-Sinks aus :doc:`../../annex/logging`, die
  Applikations-Ereignisse in eine ``Logs``-Tabelle schreiben.)

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``logging-log-performance``
     - Speichert **Karten-Requests** und deren Zugriffszeiten in allen konfigurierten
       ``logging-type``-Backends.
   * - ``logging-log-exceptions``
     - Protokolliert **Exceptions**, die während der Laufzeit der **WebGIS API** auftreten, in
       allen konfigurierten ``logging-type``-Backends.
   * - ``logging-log-service-requests``
     - Speichert **Anfragen an den Kartenserver** sowie deren Antworten.

       Diese Einstellung sollte **nur zum Debugging** verwendet werden, da sie eine **große Datenmenge** erzeugt und die **Performance** negativ beeinflussen kann.

       .. important::
          **Wichtig:** Die Requests werden nur geloggt, wenn zusätzlich ``trace=true`` gesetzt ist.
   * - ``logging-username-mode``
     - Legt fest, wie der Benutzername in den Performance-/Exception-Logs gespeichert wird.
       Gilt einheitlich für **alle** konfigurierten ``logging-type``-Backends, also auch für
       ``files`` und ``microsoft``, nicht nur für die Datenbank-Backends:

       - ``plaintext`` (Default, aus Kompatibilitätsgründen) - der Benutzername wird
         unverändert gespeichert.
       - ``hash`` - es wird ein SHA-256-Hash des (getrimmten, kleingeschriebenen)
         Benutzernamens gespeichert, sodass ein Administrator "denselben Benutzer" über mehrere
         Log-Zeilen hinweg wiedererkennen kann, ohne den tatsächlichen Benutzernamen zu
         speichern.
       - ``none`` - das Feld bleibt immer leer, es wird kein Benutzername protokolliert.

       Ab Version 8.26.5001 zusätzlich (ein WebGIS-Präfix wie ``nt-user::``/``subscriber::``
       bleibt dabei immer erhalten; als Domain gilt bei ``DOMAIN\user`` der Teil vor dem ``\``,
       sonst der Teil nach dem letzten ``@`` - getrimmt und kleingeschrieben):

       - ``domain`` - nur die Domain (``user123@example.com`` → ``example.com``,
         ``nt-user::DOM\max`` → ``nt-user::dom``); ohne Domain nur das Präfix bzw. leer.
       - ``masked`` - der Benutzerteil wird durch ``*`` ersetzt (``*@example.com``,
         ``nt-user::dom\*``; ohne Domain ``*``).
       - ``domainhash`` - wie ``masked``, aber statt ``*`` steht der ``hash`` des gesamten
         Benutzernamens (``<hash>@example.com``). So lassen sich Benutzer pro Domain
         unterscheiden, der Hash ist identisch mit dem aus ``hash``.
       - ``partial`` - wie ``masked``, aber die ersten zwei Zeichen bleiben sichtbar
         (``us***@example.com``; bei maximal zwei Zeichen nur ``***``).
       - ``prefix`` - nur das WebGIS-Präfix (z. B. ``nt-user::``, ``subscriber::``); ohne Präfix
         bleibt das Feld leer.

.. _api-config-logging-db:
Datenbank-Backends (``sqlserver``/``postgres``/``sqlite``/``oracle``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``logging-sqlserver-connectionstring``
     - Roher, **provider-nativer** ADO.NET-Connection-String im
       ``Microsoft.Data.SqlClient``-Format.
   * - ``logging-postgres-connectionstring``
     - Roher, **provider-nativer** ADO.NET-Connection-String im ``Npgsql``-Format.
   * - ``logging-sqlite-connectionstring``
     - Roher, **provider-nativer** ADO.NET-Connection-String im ``System.Data.SQLite``-Format
       (z. B. ``Data Source=C:\...\webgis.db``).
   * - ``logging-oracle-connectionstring``
     - Roher, **provider-nativer** ADO.NET-Connection-String im
       ``Oracle.ManagedDataAccess``-Format.

Zu beachten:

- Die Datenbank-Backends schreiben ausschließlich **Performance**- (``webgis_performance``) und
  **Exception**-Einträge (``webgis_exceptions``). Usage-, OGC-, DataLinq- und Warnungs-Logging
  wird von ihnen nicht unterstützt (dafür ``files``/``microsoft`` verwenden).
- Der Datenbankbenutzer aus dem Connection-String benötigt ``INSERT``-Rechte. Damit die Tabellen
  automatisch angelegt bzw. um fehlende Spalten ergänzt werden können, zusätzlich
  ``CREATE TABLE``/``ALTER TABLE`` (bei Oracle auch ``CREATE SEQUENCE``/``CREATE TRIGGER``).
  Existieren die Tabellen bereits mit allen Spalten (z. B. einmalig von einem berechtigten
  Benutzer angelegt), reicht ``INSERT``.
- WebGIS stellt jedem Connection-String intern selbst ein Präfix (``mssql:``/``postgres:``/
  ``sqlite:``/``oracle:``) voran, bevor er an ``E.Standard.DbConnector`` übergeben wird, der ihn
  an den passenden ADO.NET-Provider weiterreicht.
- Ist ein in ``logging-type`` gelisteter Typ ohne (oder mit leerem) Connection-String-Schlüssel
  konfiguriert, wird dieser Typ **stillschweigend übersprungen** (keine Tabelle wird angelegt,
  nichts wird für ihn geloggt).
- Um bei hoher gleichzeitiger Request-Last nicht für jeden einzelnen Request eine neue
  DB-Verbindung öffnen zu müssen, werden Einträge der ``sqlserver``-/``postgres``-/``sqlite``-/
  ``oracle``-Backends im Speicher **gepuffert** und in **Batches** geschrieben (eine Verbindung,
  eine Transaktion, ein Commit pro Batch): Ein Batch wird geschrieben, sobald sich 200 Einträge
  angesammelt haben, spätestens aber alle 5 Sekunden im Hintergrund (damit bei geringer Last
  keine Einträge lange ungeschrieben bleiben), oder sofort über
  ``Instance/Logging?flush=true`` (ruft ``Flush()`` auf allen konfigurierten Backends auf). Ein
  gepufferter Batch geht nur verloren, wenn der Prozess hart beendet wird (nicht bei einem
  regulären Stopp) oder die Datenbank bei einem Flush-Versuch nicht erreichbar ist - dieselbe
  "best effort, den eigentlichen Request nicht gefährden"-Garantie wie bei den anderen Backends.
- Neben den Basisspalten (``timestamp_utc``, ``server``, ``service``, ``command``, ``map``,
  ``success``/``duration_ms`` bei ``webgis_performance``, ``exception_type``/``message``/
  ``stack_trace`` bei ``webgis_exceptions``) führen beide Tabellen dieselben zusätzlichen,
  pro Request erfassten Spalten wie das ``files``-CSV-Log bereits heute: ``session_id``,
  ``map_request_id``, ``client_ip``, ``user``, ``center_x``, ``center_y``, ``scale``. Da
  ``user`` in SQL Server/PostgreSQL/Oracle ein reserviertes Wort ist, wird die Spalte im
  generierten SQL immer gequotet - beim direkten Abfragen der Tabellen ist dasselbe zu
  beachten (``"user"`` bei SQL Server/PostgreSQL/SQLite; ``"USER"`` bei Oracle, da Oracle alle
  anderen, nicht gequoteten Spalten-/Tabellennamen auf Großschreibung normalisiert - also z. B.
  ``SELECT "USER" FROM webgis_performance``). Wie diese Spalte befüllt wird, steuert
  ``logging-username-mode`` (siehe oben) - einheitlich für **alle** Backends, nicht nur die
  Datenbank-Typen.
- Fehlen einzelne dieser Spalten in einer von einer älteren Version angelegten Tabelle, werden
  sie beim nächsten Start der Anwendung automatisch ergänzt (``ALTER TABLE ... ADD ...``) - auch
  hier ist keine manuelle Migration nötig. Das schließt die Umbenennung der älteren Spalte
  ``username_hash`` ein: Diese wird **nicht** direkt umbenannt, sondern es wird zusätzlich eine
  neue Spalte ``user`` angelegt; die alte, nun ungenutzte Spalte ``username_hash`` bleibt in der
  Tabelle bestehen und kann bei Bedarf manuell gelöscht werden.
- Da Oracle keine über alle unterstützten Versionen hinweg einheitliche
  Auto-Increment-Syntax kennt, wird der ``id``-Primärschlüssel dort stattdessen über einen
  ``BEFORE INSERT``-Trigger befüllt, der aus einer dedizierten Sequenz
  (``webgis_performance_seq0``/``webgis_exceptions_seq0``) liest - dasselbe Muster, das in
  WebGIS bereits an anderer Stelle für Oracle-"Serial"-Spalten verwendet wird. Trigger und
  Sequenz werden zusammen mit der Tabelle automatisch angelegt.

Abschnitt ``Query Results``
---------------------------

(ab Version 8.26.801)

In dieser Sektion kann eingestellt werden, wie die Ergebnisse von 
**Identify- oder Suchanfragen** in der Karte angezeigt werden.

.. code:: xml

  <section name="query-results">
    <add key="selection-color" value="#0ff" />  <!-- optional, default: Cyan -->
    <add key="selection-fill-color" value="#10ff" /> <!-- option, if differs from color -->
		
    <add key="highlight-color" value="#0f0" />	<!-- optional, default: Yello -->
    <add key="highlight-fill-color" value="#cf00" /> <!-- option, if differs from color -->

    <add key="buffer-color" value="#f00" /> <!-- optional, default: Gray -->
    <add key="buffer-fill-color" value="#300f" /> 	<!-- option, if differs from color -->
  </section>

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``selection-color``
     - Legt die Farbe für die Auswahl von Features fest.
   * - ``selection-fill-color``
     - Legt die Füllfarbe für die Auswahl von Features fest.
   * - ``highlight-color``
     - Legt die Farbe für die Hervorhebung von Features fest.
   * - ``highlight-fill-color``
     - Legt die Füllfarbe für die Hervorhebung von Features fest.
   * - ``buffer-color``
     - Legt die Farbe für Pufferzonen fest.
   * - ``buffer-fill-color``
     - Legt die Füllfarbe für Pufferzonen fest.

Die ``fill-color`` ist jeweils optional muss nur angegeben werden, wenn sie nicht ident mit 
der entsprechenden ``color`` ist. Per Default wird die Füllfarbe automatisch aus der entsprechenden
Farbe abgeleitet, indem die Transparenz erhöht wird (z. B. aus Cyan wird ein transparentes Cyan).
Möchte man eine andere Farbe für die Füllung, bzw die Transparenz selber definieren,
kann dies über die ``fill-color`` erfolgen.

Als Werte können **Hex-Farbcodes** angegeben werden, z. B. ``#0ff``, ``#00ffff`` für Cyan
oder ``#f00``, ``#ff0000`` für Rot.
Gibt man vier oder acht Zeichen an, kann zusätzlich die Transparenz definiert werden, 
z. B. ``#300f`` für ein transparentes Rot (20% Deckkraft) oder ``#300000ff`` für ein 
transparentes Blau (20% Deckkraft). Der erste Teil des Hex-Codes definiert die Transparenz 
(00 = vollständig transparent, ff = vollständig deckend), während der zweite Teil die Farbe definiert.

Abschnitt ``Schnellsuche``
---------------------------

In diesem Abschnitt legen Sie fest, welche Ergebnisse in der Schnellsuche angezeigt werden und welche Suchkriterien dafür genutzt werden können.

.. code:: xml

  <section name="quick-search">
    <add key="max-result-items" value="10" />  <!-- default: 5 -->
    <add key="allowed-geocodes" value="*" />
  </section>

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``max-result-items``
     - Legt die maximale Anzahl an Ergebnissen fest, die in der Schnellsuche angezeigt werden (z. B. 3). Es wird empfohlen, diesen Wert nicht zu hoch zu setzen, um die Übersichtlichkeit der Ergebnisse zu gewährleisten.
   * - ``allowed-geocodes``
     - Legt fest, welche GeoCodes in der Schnellsuche erkannt werden sollen, durch Komma getrennt (z. B. ``mrgs,pluscode,geohash``). Es können alle GeoCodes aktiviert werden, die auf https://docs.webgiscloud.com/de/webgis/annex/geocodes.html angeführt sind. ``*`` aktiviert alle verfügbaren GeoCodes.

Werkzeug Konfiguration
----------------------

Einige Werkzeuge, die im **WebGIS Viewer** angeboten werden, benötigen eigene Konfigurationseinträge. Diese befinden sich in der ``api.config``. Damit die ``api.config`` übersichtlich bleibt, werden die Einträge über *Sections* gruppiert.  

``<section>``-Tags müssen sich innerhalb des ``<appSettings>``-Tags befinden.

In allen Sections für Werkzeuge können folgende Attribute definiert werden:

.. code:: xml

    <section name="tool-...">
      <add key="allow-anoymous-access" value="false" />  <!-- optional, default: true -->
    </section>

* ``allow-anonymous-access`` (ab 8.26.1001): Gibt an, ob das Werkzeug auch von **anonymen Benutzern** genutzt werden darf.
  Standardmäßig ist dies erlaubt (``true``), aber für bestimmte Werkzeuge, 
  die sensible Funktionen bieten, sollte dies auf ``false`` gesetzt werden, 
  damit nur angemeldete Benutzer Zugriff haben. 

    .. note:: 

      Das Werkzeug ist immer im Viewer sichtbar, wenn es über den **MapBuilder** eingebunden wurde.
      Klickt ein anonymer Benutzer darauf, erhält er eine Fehlermeldung 
      (z.B. *Anonymous access is not allowed for this tool*).

      Um ein Werkzeug bei anonymen Benutzern aus dem Viewer auszublenden, muss das zusätzlich 
      in der ``custom.js`` eingestellt werden, z. B. für das **Laden/Speichern**-Werkzeug: 

      .. code:: javascript

        if(!webgis.hmac.userName()) {
          webgis.usability.toolProperties['webgis.tools.serialization.loadmap'] = { visibility: 'hidden' };
          webgis.usability.toolProperties['webgis.tools.serialization.savemap'] = { visibility: 'hidden' };
        }

      In diesem Fall wird das Werkzeug für anonyme Benutzer komplett ausgeblendet, während es für angemeldete Benutzer sichtbar bleibt.

Hier die Werkzeuge, für die eine eigene Konfiguration notwendig ist:

Werkzeug ``MapMarkup``
~~~~~~~~~~~~~~~~~~~~~~

Die Konfiguration für das **MapMarkup-Werkzeug** sieht folgendermaßen aus:

.. code:: xml

    <section name="tool-mapmarkup">
      <add key="allow-add-from-selection" value="true" />
      <add key="allow-add-from-selection-max-features" value="1000" />
      <add key="allow-add-from-selection-max-vertices" value="10000" />
      <add key="allow-download-from-selection" value="true" />
      <add key="default-download-epsg" value="4326" />
      <add key="save-name-maxlength" value="20" /> <!-- default: 40 -->
    </section>

.. important::

    Beim **MapMarkup (Zeichnen)** müssen alle Objekte direkt im **Client (Browser)** gerendert werden. Daher kann eine **sehr hohe Anzahl an Objekten** oder **Objekte mit vielen Vertices** (z. B. **katastergenaue Bezirksgrenzen**) zu **Leistungsproblemen** führen.  

    Es sollten daher, dem Anwendungsfall entsprechend, Einschränkungen bezüglich der Max-Werte vorgenommen werden. Besonders wichtig bei (freien) Internet Anwendungen.

Werkzeug ``Koordinaten (XY)``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code:: xml

    <section name="tool-coordinates">
      <add key="allow-upload-max-rows" value="200" />
    </section>

Das **XY-Werkzeug** ermöglicht das **Hochladen von Koordinatenlisten**. Es kann zur **Visualisierung** oder zur **Projektion** genutzt werden, wenn die Koordinaten nach der Verarbeitung wieder heruntergeladen werden.

Zusätzlich werden zu den Koordinaten **automatisch Höhenwerte ermittelt**:

1. Koordinaten werden hochgeladen.  
2. Abhängig von der Konfiguration im ``etc``-Verzeichnis (siehe unten) werden **Höhenwerte** berechnet und als Attribute hinzugefügt.  
3. Beim **Download** werden diese Höhenwerte ebenfalls mit ausgegeben.  

Die **Anzahl der hochladbaren Koordinaten** kann über den folgenden Parameter begrenzt werden:

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow-upload-max-rows``
     - Legt die maximale Anzahl an Zeilen fest, die über das **XY-Werkzeug** hochgeladen werden dürfen.

Werkzeug ``Drucken``
~~~~~~~~~~~~~~~~~~~~

Die Konfiguration ermöglicht die Festlegung verfügbarer **Druckqualitäten (DPI)**.

.. tip::

  Eine höhere DPI verbessert die **Lesbarkeit**, insbesondere von Texten, erhöht jedoch auch die **Dateigröße** der erzeugten PDFs und die **Serverlast**. In **öffentlichen Internetanwendungen** sollte eine **Druckauflösung über 150 DPI** vermieden werden, da sie bei großen Papierformaten die Server stark belasten kann.


Die Konfiguration in der ``api.config`` sieht folgendermaßen aus:

.. code-block:: xml

    <section name="tool-print">
        <add key="qualities-dpi" value="150:Hoch (150 dpi),120:Mittel (120 dpi),225:Sehr hoch (225 dpi)" />
        <add key="scales" value="1000000,500000,250000,100000,50000,25000,10000,5000,3000,2000,1000,500,250,100" />
        <add key="default-format" value="A4.Landscape" />
        <add key="scale-wysiwyg" value="false" />
    </section>

**Druckqualitäten und Maßstäbe**

Die einzelnen Werte werden durch **Kommas** getrennt. Jeder Eintrag besteht aus einer **DPI-Zahl (Integer)** und einer **Beschreibung**, getrennt durch einen Doppelpunkt ``:``. Im **Viewer** werden die DPI-Werte **sortiert** angezeigt (z. B. 120, 150, 225). Der erste Wert in der Liste dient als **Standardwert** und wird beim ersten Öffnen des Druckwerkzeugs vorausgewählt.

Optional können auch die Maßstäbe für den Druck festgelegt werden. Falls keine Werte angegeben sind, verwendet das System die verfügbaren **Kartenzoomstufen**.

Eine alternative Möglichkeit zur Definition von Druckmaßstäben besteht darin, diese direkt im **Drucklayout-File** festzulegen:

.. code-block:: xml

    <?xml version="1.0" encoding="iso-8859-1" ?>
    <layout scales="5000,2500,1000,500">
      ...
    </layout>

.. tip::

  Die Einstellungen im **Layout-File** haben Vorrang vor den Werten in der ``api.config`` und den Kartenmaßstäben. Es wird empfohlen, die Maßstäbe direkt im Layout-File zu definieren, da so für jedes Layout passende Maßstäbe vorgegeben werden, die der Benutzer nutzen muss.

Werkzeug ``Seriendruck``
~~~~~~~~~~~~~~~~~~~~~~~~

.. note::

   Ab Version 8.X
 
Die Konfiguration für das **Seriendruck-Werkzeug** sieht folgendermaßen aus:

.. code-block:: xml

   <section name="tool-map-series-print">
      <add key="qualities-dpi" value="150:Hoch (150 dpi),120:Mittel (120 dpi),225:Sehr hoch (225 dpi)" />
      <add key="scales" value="50000,25000,10000,5000,3000,2000,1000,500,250,100" />
      <add key="default-format" value="A4.Landscape" />
      <add key="max-pages" value="10"/>
      <add key="max-intersection-iterations" value="5000" />  <!-- default: max-pages * 50 -->
      <add key="overview-page-layout" value="" />  <!-- default: layout_map_services_overview.xml  -->
      <add key="overview-page-format" value="A4.Portrait" />  <!-- default: empty => use same format as series pages -->
   </section>

Die Einstellungen für **Druckqualitäten**, **Format** und **Maßstäbe** funktionieren genauso wie beim 
normalen **Druck-Werkzeug** (siehe oben).

Zusätzlich können folgende Parameter konfiguriert werden:

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``max-pages``
     - Legt die maximale Anzahl an Seiten fest, die im **Seriendruck** erzeugt werden dürfen.  
       Dies dient dazu, eine **übermäßige Serverlast** zu vermeiden, wenn sehr große Gebiete ausgewählt werden.
   * - ``max-intersection-iterations``
     - Legt die maximale Anzahl an Iterationen für die Berechnung der Schnittmengen fest.  
       Dies dient dazu, eine **übermäßige Serverlast** zu vermeiden, wenn sehr komplexe Geometrien verarbeitet werden.
       Der Wert wird derzeit beim der Creation Methode **Schnitt Raster** verwendet. Ist der default Wert von 50*[max-pages] zu niedrig, 
       kann er hier erhöht werden.  
   * - ``overview-page-layout``
     - Definiert das **Layout-File** für die **Übersichtsseite** im Seriendruck.  
       Wird kein Wert angegeben, wird das Standardlayout ``layout_map_services_overview.xml`` verwendet.
   * - ``overview-page-format``
     - Legt das **Papierformat** für die **Übersichtsseite** fest (z. B. ``A4.Portrait``).  
       Wird kein Wert angegeben, wird dasselbe Format wie für die Seriendruckseiten verwendet.

.. _api-config-toc-contextmenu:

Kontextmenü im Inhaltsverzeichnis (``toc-contextmenu``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: xml

   <section name="toc-contextmenu">
      <add key="allow-toc-visfilter" value="true" />
      <add key="allow-toc-userrenderer" value="true" />
      <add key="userrenderer-max-unique-value-classes" value="100" />
      <add key="allow-toc-userlabeling" value="true" />
      <add key="table-feature-limit" value="1000" />
   </section>

.. versionchanged:: 9.26.4104
   Die Section hieß bisher ``tool-visfilter``. Sie wurde in ``toc-contextmenu`` umbenannt, da sie jetzt alle Einträge des Kontextmenüs
   im Inhaltsverzeichnis steuert. Bestehende ``api.config`` Dateien müssen beim Update angepasst werden.

In dieser Section wird festgelegt, welche Funktionen im **Kontextmenü des Inhaltsverzeichnisses (TOC)** angeboten werden.
Alle ``allow-...`` Schlüssel sind standardmäßig ``false``.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow-toc-visfilter``
     - Muss auf ``true`` gesetzt sein, damit im **Inhaltsverzeichnis (TOC)** für Layer ein **Darstellungsfilter** (Query Builder) definiert werden kann.
   * - ``allow-toc-userrenderer``
     - Muss auf ``true`` gesetzt sein, damit Anwender die **Darstellung** von Layern im Inhaltsverzeichnis ändern können.
       Zusätzlich muss im CMS beim Dienst die Eigenschaft *Benutzerdefinierte Darstellung erlauben* gesetzt sein (siehe :ref:`cms-ags-user-renderer-labeling`).

       .. versionadded:: 9.26.4104
   * - ``userrenderer-max-unique-value-classes``
     - Maximale Anzahl an Werten (Klassen) einer benutzerdefinierten Darstellung mit *Eindeutigen Werten*. Standardwert: ``100``.

       .. versionadded:: 9.26.4104
   * - ``allow-toc-userlabeling``
     - Muss auf ``true`` gesetzt sein, damit Anwender die **Beschriftung** von Layern im Inhaltsverzeichnis ändern können.
       Zusätzlich muss im CMS beim Dienst die Eigenschaft *Benutzerdefinierte Beschriftung erlauben* gesetzt sein (siehe :ref:`cms-ags-user-renderer-labeling`).
       Ersetzt das frühere Werkzeug *Themen beschriften*.

       .. versionadded:: 9.26.4104
   * - ``table-feature-limit``
     - Maximale Anzahl an Objekten, die über den Menüpunkt **Tabelle** im Kontextmenü abgefragt werden
       (siehe `Tabelle im Anwenderhandbuch <https://docs.webgiscloud.com/de/webgis-manual/mapviewer/presentation/index.html#toc-table>`_).
       Ist beim Dienst bzw. bei der Abfrage eine maximale Anzahl festgelegt, wird diese verwendet. Standardwert: ``1000``.
       Der Menüpunkt selbst kann in der ``custom.js`` mit ``webgis.usability.allowTocTable = false`` ausgeblendet werden.

       .. versionadded:: 9.26.4104

**Darstellungsfilter** (``allow-toc-visfilter``):

Das Verhalten ist dann so, dass bei Themen Im **Inhaltsverzeichnis (TOC)** ein 
kleines **Filter-Symbol** angezeigt wird, dass einen **Query-Builder** öffnet, mit der Benutzer 
einen **Darstellungsfilter** im SQL Style definieren kann.
Welche Felder dabei anboten werden, kann im CMS beim Dienst unter **QueryBuilder** definiert werden.

.. versionadded:: 9.26.4104
   Nach Auswahl eines Feldes schlägt der Query Builder Werte vor (Autocomplete für Texte, Auswahlliste für Zahlen mit maximal 25 unterschiedlichen Werten,
   Kalender für Datumsfelder, siehe `Query Builder im Anwenderhandbuch <https://docs.webgiscloud.com/de/webgis-manual/mapviewer/presentation/index.html#toc-querybuilder>`_).
   Die Werte werden live aus dem Dienst abgefragt, derzeit nur für ArcGIS Dienste. Gesperrte Darstellungsfilter (*locked*) werden dabei immer berücksichtigt.

.. versionadded:: 9.26.4104
   Im Kontextmenü heißt der Eintrag **Darstellungsfilter (DefinitionQuery)**. Zusätzlich stehen die Operatoren ``not like``, ``not in``,
   ``is null`` und ``is not null`` zur Verfügung.

.. note::

  Diese Funktion sollte nur in **geschützten Umgebungen** (Intranet, niemals Internet) verwendet werden, 
  da Benutzer durch unsachgemäße Filterung **Leistungsprobleme** verursachen
  oder **Sicherheitslücken** ausnutzen können.

.. note::

  Da diese Funktion muss sich noch zusätzlich
  über die ``custom.js`` freigeschalten werden: ``webgis.usability.allowTocVisFilters=true;`` (default: ``false``).
  Damit kann diese Funktion auch nur für bestimmte Karten freigeschalten werden.

Werkzeug ``LiveShare``
~~~~~~~~~~~~~~~~~~~~~~

Damit **LiveShare** genutzt werden kann, muss die URL des **Hubs** in der ``api.config`` angegeben werden.

.. code-block:: xml

    <section name="tool-liveshare">
      <add key="simplify-session-ids" value="true" />

      <add key="hub" value="https://liveshare.webgiscloud.com" />
      <add key="clientId" value="gültige client Id" />
      <add key="clientSecret" value="gültiges client secret" />
    </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``simplify-session-ids``
     - Wandelt die **Session-IDs** in eine **vereinfachte 9-stellige Zahl** um.
   * - ``hub``
     - URL des **LiveShare-Hubs**, über den die Echtzeit-Sitzungen verwaltet werden.
   * - ``clientId``
     - Eindeutige **Client-ID**, erforderlich, wenn der Hub nicht öffentlich zugänglich ist.
   * - ``clientSecret``
     - Geheimes **Client-Token**, erforderlich, wenn der Hub nicht öffentlich zugänglich ist.

Falls der **Hub nicht öffentlich zugänglich** ist, müssen eine **Client-ID** und ein **Client-Secret** hinterlegt werden. Diese Zugangsdaten werden vom Betreiber des Hubs bereitgestellt.

Werkzeug ``3D-Messen``
~~~~~~~~~~~~~~~~~~~~~~

Damit **3D-Messungen** funktionieren, müssen folgende Werte in der ``api.config`` konfiguriert werden:

.. code-block:: xml

  <section name="tool-threed">
    <add key="min-resolution" value="5" />
    <add key="max-resolution" value="100" />
    <add key="max-model-size" value="1500" />
    <add key="max-scale" value="100000" />
    <add key="texture-ortho-service" value="geoland_bm_of@default:0" /><!-- serviceId:layerId -->
    <add key="texture-streets-overlay-service" value="geoland_bm_ov@default:0" /><!-- serviceId:layerId -->
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``min-resolution``
     - Minimale **Auflösung** des 3D-Modells in **Metern**.
   * - ``max-resolution``
     - Maximale **Auflösung** des 3D-Modells in **Metern**.
   * - ``max-model-size``
     - Maximale **Modellgröße** in **Pixeln** (z. B. ``1500 x 1500``).
   * - ``max-scale``
     - **Maximaler Maßstab**, über dem kein 3D-Modell mehr erstellt wird.
   * - ``texture-ortho-service``
     - Definiert den **Dienst für Luftbild-Texturen**, bestehend aus **Dienst-CMS-ID** und **Layer-ID** im Format ``Dienst-CMS-Id : Layer-Id``.
   * - ``texture-streets-overlay-service``
     - Definiert den **Dienst für Straßenkarten-Texturen**, bestehend aus **Dienst-CMS-ID** und **Layer-ID** im Format ``Dienst-CMS-Id : Layer-Id``.


Werkzeug ``Karte speichern``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Mit dem Werkzeug **Karte speichern** können Anwender die aktuelle Karte (Dienste, Sichtbarkeit, Map-Markup) als **Projekt** speichern. Dabei können folgende Einstellungen konfiguriert werden:

.. code-block:: xml

  <section name="tool-savemap">
    <add key="name-maxlength" value="40" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``name-maxlength``
     - Gibt an, wie viele Zeichen der **Projektname** maximal enthalten darf.  
       Das Projekt wird auf dem **Server im Dateisystem** gespeichert (inklusive Verschlüsselung).  
       Diese Einstellung verhindert, dass die **Dateinamen zu lang** werden.

Werkzeug ``Karte Laden``
~~~~~~~~~~~~~~~~~~~~~~~~

Mit dem Werkzeug **Karte Laden** können gespeicherte Karten vom Anwender erneut geöffnet werden.  

Wird eine gespeicherte Karte über die **Portalseite (Meine Projekte)** geöffnet, wird ein **Link** generiert, über den die Karte aufgerufen werden kann. Dieser Link wird in der **Adresszeile des Browsers** angezeigt und kann somit kopiert und weitergegeben werden.

Mit den folgenden Einstellungen kann festgelegt werden, wer gespeicherte Karten öffnen darf. Standardmäßig können Karten nur von dem Benutzer geöffnet werden, der sie gespeichert hat.

.. code-block:: xml

  <section name="tool-loadmap">
    <add key="allow-collaboration" value="false" />
    <add key="allow-anonymous-collaboration" value="false" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow-collaboration``
     - Standardmäßig können gespeicherte Karten **nur vom Ersteller** geöffnet werden.  
       Falls ein anderer Benutzer versucht, die Karte über einen Link zu öffnen, erhält er eine Fehlermeldung (*Collaboration of projects is not allowed*).  
       Um das **Teilen gespeicherter Karten** zu ermöglichen, muss diese Option auf ``true`` gesetzt werden.
   * - ``allow-anonymous-collaboration``
     - Falls ``allow-collaboration`` auf ``true`` gesetzt ist, können nur **angemeldete Benutzer** geteilte Links öffnen.  
       Sollten auch **anonyme Benutzer** Zugriff auf die Karten erhalten, muss diese Option ebenfalls auf ``true`` gesetzt werden.

.. danger:: 

  Aus Datenschutzgründen sollte das Weitergeben gespeicherter Links nicht erlaubt werden. Über einen Link kann jederzeit auf den aktuellen Stand der Karte, einschließlich **Map-Markup**, zugegriffen werden!

  Der empfohlene Weg zum Teilen einer Karte ist das Werkzeug **Karte teilen**. Dabei wird ein **Snapshot** der aktuellen Karte erstellt und weitergegeben. Spätere Änderungen, insbesondere am **Map-Markup**, sind in der geteilten Version nicht mehr sichtbar.

Werkzeug ``CMS Upload``
~~~~~~~~~~~~~~~~~~~~~~~

In der Konfiguration kann festgelegt werden, ob **CMS.xml**-Dateien von einer **WebGIS CMS**-Instanz hochgeladen werden dürfen.

.. code-block:: xml

  <section name="cms-upload-{cms-name}">
    <add key="allow" value="true" />
    <add key="client" value="cms-upload-client" />
    <add key="secret" value="my-super-secret-with-min-length-24" />
  </section>

``{cms-name}`` ist der **CMS-Name**, wie er in der ``api.config`` definiert ist. Beispiel:
  
.. code-block:: xml

  <!-- hier ist {cms-name} gleich my-cms -->
  <add key="cmspath_my-cms" value="{path-to-cms.xml}" />

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow``
     - Muss auf ``true`` gesetzt sein, damit ein **Upload** erlaubt ist.
   * - ``client``
     - Definiert einen beliebigen **Client-Namen**, der für den Upload autorisiert ist. Dieser Wert muss mit dem in der ``cms.config`` im Abschnitt ``deployment`` übereinstimmen.
   * - ``secret``
     - Sicheres **Passwort** mit mindestens **24 Zeichen** zur Authentifizierung des Uploads. Der Wert muss mit dem in der ``cms.config`` im Abschnitt ``deployment`` übereinstimmen.

Werkzeug ``Karte teilen``
~~~~~~~~~~~~~~~~~~~~~~~~~

Karten können über einen **Hyperlink** geteilt werden. Dabei wird die aktuelle Karte, einschließlich **Map-Markup** und **Layerschaltung**, auf dem **Server gespeichert**.

Um eine unnötige Speicherung von Karten im **WebGIS Storage** zu vermeiden, haben diese Links ein **Ablaufdatum**. Der Anwender kann festlegen, wie lange ein Link gültig sein soll.  

Standardwerte: **ein Tag, eine Woche oder ein Monat**.

.. image:: img/config-tools7.png 

Falls andere Werte zur Auswahl stehen sollen, kann dies über die ``api.config`` konfiguriert werden:

.. code-block:: xml

  <section name="tool-share">
    <add key="duration" value="1:1 Tag, 7:1 Woche, 31:1 Monat, 365: 1 Jahr, 36500:Für immer" />
  </section> 

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``duration``
     - Definiert die **Gültigkeitsdauer** für geteilte Karten. Der Wert besteht aus einer **Anzahl an Tagen** (Integer) und einer **Bezeichnung**, getrennt durch ``:``.  Mehrere Werte können durch **Kommas** getrennt angegeben werden.

       Die Syntax für ``duration`` lautet: ``[Anzahl der Tage (Integer)]:[Anzeigetext], [weitere Werte]…``

Werkzeug ``Identify``
~~~~~~~~~~~~~~~~~~~~~

Mit dem **Identify-Werkzeug** können **Geo-Objekte** abgefragt werden. Klickt der Anwender auf die Karte (**Punkt-Identify**), wird innerhalb einer bestimmten **Pixel-Toleranz** nach Objekten gesucht.  
Diese Toleranz legt fest, wie groß der Bereich um den Klickpunkt ist, in dem Objekte erfasst werden.  
Sie ist notwendig, da es schwierig sein kann, ein gewünschtes **punkt- oder linienförmiges** Objekt exakt zu treffen.

Standardmäßig wird mit einer **Toleranz von ±20 Pixeln** um den Mauszeiger gesucht.  
Für **flächenhafte Objekte** kann dies unerwünscht sein. Daher kann die **Toleranz pro Geometrietyp** in der ``api.config`` angepasst werden:

.. code-block:: xml

   <section name="tool-identify">
      <add key="tolerance" value="20" />
      <add key="tolerance-for-point-layers" value="10" />
      <add key="tolerance-for-line-layers" value="5" />
      <add key="tolerance-for-polygon-layers" value="0" />

      <add key="show-layer-visibility-checkboxes" value="true" />
      
      <add key="max-vertices-for-hover-highlighting" value="0" />

      <add key="result-date-format" value="dd.MM.yyyy" />  <!-- optional -->
      <add key="result-time-format" value="HH.mm" />
      <add key="result-date-time-culture" value="de-AT" />
   </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``tolerance``
     - Allgemeine **Toleranz** in **Pixeln**, innerhalb derer nach Objekten gesucht wird.
   * - ``tolerance-for-point-layers`` *(optional)*
     - Spezifische **Toleranz** für **punktförmige Objekte**.
   * - ``tolerance-for-line-layers`` *(optional)*
     - Spezifische **Toleranz** für **linienförmige Objekte**.
   * - ``tolerance-for-polygon-layers`` *(optional)*
     - Spezifische **Toleranz** für **flächenhafte Objekte**. 
     
       .. tip::

          Wird oft auf ``0`` gesetzt, um eine exakte Auswahl zu gewährleisten.

   * - ``show-layer-visibility-checkboxes`` *(optional)*
     - Gibt an, ob im in der Liste der gefunden Themen auch eine Checkbox angezeigt wird,
       mit dem man den betroffenen Layer in der Karte ein- oder ausblenden kann.
   * - ``max-vertices-for-hover-highlighting`` *(optional)*  
     - Legt die maximale Anzahl an **Vertices** fest, die für das **Hover-Highlighting** 
       von Objekten verwendet werden. Das **Hover-Highlighting** tritt in Kraft, wenn der 
       Anwender den Mauszeiger über die Zeile in der Ergebnistabelle bewegt.
       Da hier die Geometrie des Objekts bei der Abfrage an den Client geschickt wird, 
       sollte hier ein Maximalwert gesetzt werden, um die Performance nicht zu beeinträchtigen.
       Der Standardwert ist ``1000``. Ein Wert von ``0`` deaktiviert das **Hover-Highlighting**.
       
       .. tip::
       
         Hat mindestens ein Feature in einer Abfrage mehr als die angegebene Anzahl an Vertices,
         wird das Hover-Highlighting für alle Features dieser Abfrage deaktiviert, da es ansonsten
         für den Anwender verwirrend ist, warum nur bestimmte Features hervorgehoben werden. In diesen 
         Fall muss der Anwender auf eine Zeile in der Tabelle klicken um ein Feature hervorzuheben.

   * - ``result-date-format`` *(optional)*
     - Legt das **Datumsformat** für die Ergebnisse fest. Der Standardwert ist ``dd.MM.yyyy``.
       Dieser Wert wird für alle **Datum-Felder** in den Ergebnissen verwendet.

   * - ``result-time-format`` *(optional)*
     - Legt das **Zeitformat** für die Ergebnisse fest. Der Standardwert ist ``HH.mm:ss``.
       Dieser Wert wird für alle **Zeit-Felder** in den Ergebnissen verwendet.

   * - ``result-date-time-culture`` *(optional)*
     - Legt die **Kultur** für die Datums- und Zeitformate fest. 
       Der Standard wird ist die Culture unter der die Applikation betrieben wird (Server Betriebssytem).  
       Dieser Wert beeinflusst die Formatierung von Datums- und Zeitangaben in den Ergebnissen.

       .. tip::

         Die Werte für Datums-, Uhrzeitformat und **Kultur** entsprechenden der ``C#``/``dotnet`` 
         Nomenklatur (https://learn.microsoft.com/de-de/dotnet/standard/base-types/custom-date-and-time-format-strings).

**ArcGIS Server Spatial-Query Workaround**

.. note::

   Betrifft nur Kartendienste vom Typ **ArcGIS Server (REST)**.

Der **ArcGIS Server** kann bei räumlichen Abfragen (z. B. Identify per Fläche, Polygon-Selektion)
unter bestimmten Umständen **weniger Ergebnisse liefern, als tatsächlich vorhanden sind**, im
Extremfall sogar **keine Treffer**, obwohl passende Objekte existieren. Um dies zu umgehen, wird
intern ein mehrstufiger **Workaround** angewendet.

Eine ausführliche Erklärung des Problems und des Workarounds findet sich im Anhang:
:doc:`../../annex/ags-spatial-query`.

Das Verhalten des Workarounds kann über die *Section* ``tool-identify`` in der ``api.config`` parametriert werden:

.. code-block:: xml

    <section name="tool-identify">
      <!-- ArcGIS Server spatial-query bounding-box workaround (see AgsQuerySettings) -->
      <add key="ags-spatial-query-max-result-cap" value="2000" />
      <add key="ags-spatial-query-default-max-record-count-fallback" value="1000" />
      <add key="ags-spatial-query-max-parallel-batch-requests" value="4" />
      <add key="ags-spatial-query-ids-timeout-seconds" value="20" />
      <add key="ags-spatial-query-ids-paging-threshold" value="50000" />
    </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``ags-spatial-query-max-result-cap``
     - Obergrenze für die Anzahl an **Objekt-IDs**, die beim Ids-first-Workaround verwendet
       werden. Es werden zwar immer alle IDs vom **ArcGIS Server** abgeholt, aber client-seitig
       auf diesen Wert gekappt. Werden mehr Objekte gefunden, wird das Ergebnis als
       **unvollständig** markiert (``FeatureCollection.HasMore``). Standardwert: ``2000``.
   * - ``ags-spatial-query-default-max-record-count-fallback``
     - Blockgröße für **"Query by ObjectIds"**-Anfragen, mit denen die eigentlichen Features
       anhand ihrer Objekt-IDs nachgeladen werden, falls der **ArcGIS-Server-Dienst** keinen
       brauchbaren Wert für ``maxRecordCount`` liefert (z. B. bei älteren
       ArcGIS-Server-Versionen, deren Dienst-Info diesen Wert nicht enthält). Standardwert:
       ``1000``.
   * - ``ags-spatial-query-max-parallel-batch-requests``
     - Maximale Anzahl **gleichzeitiger** ``"Query by ObjectIds"``-Batch-Anfragen, die beim
       Auflösen einer einzelnen räumlichen Abfrage parallel an den **ArcGIS Server** gestellt
       werden. Standardwert: ``4``.
   * - ``ags-spatial-query-ids-timeout-seconds``
     - Zeitbudget in **Sekunden** für die vollständige Auflösung aller Objekt-IDs. Schützt vor
       **ArcGIS-Server-Instanzen**, die dauerhaft mit vielen fast leeren bzw. gekappten Seiten
       antworten – jede einzelne Anfrage ist für sich genommen günstig, in Summe kann das aber
       zu lange dauern. Wird das Zeitbudget überschritten, wird die Ermittlung der IDs
       abgebrochen und das Ergebnis als **unvollständig** markiert
       (``FeatureCollection.HasMore``). Standardwert: ``20``.
   * - ``ags-spatial-query-ids-paging-threshold``
     - Schwellwert für die Anzahl an **Kandidaten**, unterhalb dessen keine seitenweise
       (paging) Ermittlung der Objekt-IDs erfolgt, sondern eine einzige, unbegrenzte
       ``returnIdsOnly``-Abfrage genügt. Die Anzahl der Kandidaten wird vorab kostengünstig per
       ``returnCountOnly`` gegen die tatsächliche Abfragegeometrie ermittelt. Standardwert:
       ``50000``.

.. note::

   Zusätzlich zu diesen ``api.config``-Einstellungen gibt es im **CMS** auf dem jeweiligen
   **ArcServerService** die Eigenschaft **QueryStrategy** (``Default`` / ``BoundingBoxProblem``).
   Damit wird pro AGS-Dienst festgelegt, ob dieser Workaround überhaupt aktiv ist. Das Problem
   tritt nur auf, wenn die Daten des Dienstes in einem **SQL Server** oder einer **Oracle**-
   Datenbank liegen; bei **PostGIS** als Datenquelle ist bisher kein Auftreten bekannt. Details
   zur Entscheidungskaskade finden sich im Anhang: :doc:`../../annex/ags-spatial-query`.

.. _api-config-lookup:

Abschnitt ``Lookup``
~~~~~~~~~~~~~~~~~~~~

Betrifft die **Autocomplete- und Auswahllisten** der Vorgefilterten Abfragen (VisFilter), die ihre
Werte über einen *Lookup* (SQL-Abfrage, Layer oder Datalinq) ermitteln. Der eingegebene Suchbegriff
wird dabei nicht mehr ungeprüft in die SQL-Abfrage übernommen:

* Steht ``{0}`` in der SQL-Abfrage innerhalb von Anführungszeichen (z. B. ``'{0}'``, ``'{0}%'`` oder
  ``'%{0}%'``), wird der Suchbegriff als **Parameter** an die Datenbank übergeben.
* Steht ``{0}`` an anderer Stelle (z. B. bei Layer-Abfragen), werden Anführungszeichen im Suchbegriff
  maskiert (``'`` => ``''``).
* Suchbegriffe und Parameterwerte (``{parameter}``), die nicht der konfigurierten **Whitelist**
  entsprechen, liefern eine **leere Ergebnisliste**.

.. code-block:: xml

    <section name="lookup">
      <add key="term-whitelist" value="^[\p{L}\p{N} _.,%/#:()+&amp;@'\-]{0,120}$" />
    </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``term-whitelist`` *(optional)*
     - Regulärer Ausdruck, dem Suchbegriffe und Parameterwerte entsprechen müssen. Der Standardwert
       erlaubt Buchstaben, Ziffern, Leerzeichen und die Zeichen ``_ . , % / # : ( ) + & @ ' -``
       bis zu einer Länge von 120 Zeichen. Ist der Ausdruck ungültig, wird der Standardwert
       verwendet.

.. versionadded:: 8.26.4301

.. note::

   Sollen auch weitere Zeichen im Suchbegriff erlaubt sein (z. B. ``=`` oder ``*``), muss der
   Ausdruck angepasst werden. Anführungszeichen werden unabhängig von dieser Einstellung immer maskiert.

.. _api-config-dynamic-content:

Abschnitt ``Dynamic Content``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. seealso::

   Anhang :ref:`annex-security-dynamic-content`.

Betrifft den **Dynamischen Inhalt** der Karte (GeoRSS, GeoJSON, API-Abfragen), den der Viewer über den
``DynamicContentProxy`` der WebGIS API lädt. Die Absicherung besteht aus zwei Teilen:

* **Download absichern (SSRF-Schutz):** Es sind nur ``http`` und ``https`` ohne Benutzerinformation in
  der URL erlaubt. Der Server löst den Host auf und lehnt Ziele ab, die auf Loopback, private, Link-Local
  (z. B. Cloud-Metadaten ``169.254.169.254``) oder andere nicht öffentliche Adressen zeigen. Redirects
  werden bei jedem Schritt erneut geprüft. Zusätzlich gelten ein Timeout und eine maximale Größe der Antwort.
  Zertifikate werden dabei geprüft.
* **URLs signieren:** Die API signiert die URLs des Dynamischen Inhalts, wenn eine Karte geladen wird
  (gespeicherte Karten, Veröffentlichungen) oder ein Werkzeug Dynamischen Inhalt liefert. Der Proxy lädt nur
  signierte URLs. Karten mit nicht signierten URLs können nicht gespeichert oder geteilt werden
  (Fehlermeldung); die Karte muss dann neu geladen (wird dabei signiert) und erneut gespeichert werden.
  Beim Veröffentlichen (MapBuilder, vertrauenswürdige Kartenautoren) werden nicht signierte URLs dagegen signiert.
  Die Darstellungsvarianten im Inhaltsverzeichnis mit dem Darstellungsstil ``DynamicContentMarker`` sind davon
  nicht betroffen: Der Client übergibt nur ``serviceId@queryId``, der Server prüft die Abfrage und das Recht
  des Benutzers.

.. code-block:: xml

    <section name="dynamic-content">
      <add key="allow-hosts" value="" />
      <add key="timeout-seconds" value="20" />
      <add key="max-response-bytes" value="52428800" />
      <add key="max-redirects" value="5" />
      <add key="allow-unsigned" value="false" />
    </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow-hosts`` *(optional)*
     - Kommagetrennte Liste von Hostnamen (oder Mustern wie ``*.meine-domain.at``), die auch auf interne
       (nicht öffentliche) Adressen zeigen dürfen. Nur für interne GeoJSON-/GeoRSS-Quellen nötig. Standard:
       leer (nur öffentliche Ziele).
   * - ``timeout-seconds`` *(optional)*
     - Timeout für den Abruf in Sekunden. Standard: ``20``.
   * - ``max-response-bytes`` *(optional)*
     - Maximale Größe der Antwort in Bytes. Standard: ``52428800`` (50 MB).
   * - ``max-redirects`` *(optional)*
     - Maximale Anzahl an Redirects, die verfolgt werden. Jedes Ziel wird erneut geprüft. Standard: ``5``.
   * - ``allow-unsigned`` *(optional)*
     - ``true``: Der Proxy verarbeitet auch URLs ohne gültige Signatur. Das ist nur nötig, wenn Karten nicht
       über die API geladen werden, z. B. mit dem MapBuilder als statisches HTML erzeugte Karten oder
       Dynamischer Inhalt, der in der ``custom.js`` gesetzt wird. Standard: ``false`` (nur signierte URLs).

.. versionadded:: 8.26.4301

.. warning::

   **Änderung bestehendes Verhalten:** Interne Quellen müssen unter ``allow-hosts`` eingetragen werden,
   Zertifikate werden geprüft und ``UrlInputRedirections`` gelten für diese Abrufe nicht mehr. Karten mit
   nicht signiertem Dynamischem Inhalt (siehe ``allow-unsigned``) laden diesen standardmäßig nicht mehr.

.. versionchanged:: 8.26.4801

   Die URLs werden mit einer HMAC-Signatur signiert. Ältere Signaturen (z. B. in gespeicherten Karten oder
   MapBuilder-HTML) bleiben gültig und werden beim Laden einer Karte erneuert. Teilen sich mehrere Instanzen
   unterschiedlicher Versionen dieselbe Speicherung, laden ältere Versionen den Dynamischen Inhalt von Karten
   nicht, die mit dieser Version gespeichert wurden.

Abschnitt ``Secured Tiles``
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Kartenkacheln werden immer von Client abgeholt (WMTS Dienste). Sind die Dienste allerdings geschützt, hat das den Nachteil, dass der Client auch Information über die Credentials (User, Passwort oder Token) braucht. Diese Credentials sollte allerdings nie an den Client weitergereicht werden.

Ein Workaround ist die **Secured-Tiles-Redirect API**. Damit werden die Tiles über einen Aufruf auf die WebGIS API abholt. Die WebGIS API fungiert hier als Reverse Proxy zum geschützten WMTS Dienst. Die Credentials bleiben so am Server.

**Client** => TileRequest => **WebGIS API** => TileRequest+Credentials => **WMTS Server**  

Die **Secured-Tiles-Redirect API** Muss explizit über die ``api.config`` aktiviert werden:

.. code:: XML

  <section name="secured-tiles-redirect">
    <add key="use-with-ogc-wmts" value="true" />  <!-- default: false -->
    <add key="referers" value="www.server1.com,www.server2.com" />  <!-- optional -->
  </section>

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribut
     - Beschreibung
   * - ``use-with-ogc-wmts``
     - Erst wenn dieser Wert auf ``true`` gesetzt wird, wird bei geschützten WMTS Diensten die **Secured-Tiles-Redirect API** verwendet. Ohne diesen Eintrag funktionieren geschützte wMTS Dienst nicht.
   * - ``referers`` *(optional)*
     - Beschränkt den Zugriff auf die **Secured-Tiles-Redirect API** auf bestimmte **Referer**. Hier können die **Domains** der Server eingetragen werden, auf denen der *WebGIS Viewer* läuft. Wird kein Wert angegeben, kann **jeder Client** auf die API zugreifen.

Proxy Server
------------

Falls **Dienste aus dem Internet** eingebunden werden, kann ein **Proxy-Server** erforderlich sein.  
Die Konfiguration erfolgt in der optionalen *Section* ``proxy`` in der ``api.config``:

.. code-block:: xml

  <section name="proxy">
      <add key="use" value="true" />
      <add key="server" value="webproxy.mydomain.com" />
      <add key="port" value="8080" />
      <add key="user" value="" />
      <add key="pwd" value="" />
      <add key="domain" value="" />
      <add key="ignore" value="localhost;localhost:8080;.my-domain.com$;^8\.;" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``use``
     - Gibt an, ob der **Proxy-Server** verwendet werden soll.
   * - ``server``
     - Hostname oder IP-Adresse des **Proxy-Servers**.
   * - ``port``
     - Port, über den der **Proxy-Server** erreichbar ist.
   * - ``user`` *(optional)*
     - **Benutzername** für den Proxy-Server.
   * - ``pwd`` *(optional)*
     - **Passwort** für den Proxy-Server.
   * - ``domain`` *(optional)*
     - **Domänenname** für die Anmeldung am Proxy.
   * - ``ignore`` *(optional)*
     - Liste von **Regeln**, anhand derer bestimmte Server vom Proxy **ausgenommen** werden. Mehrere Regeln können mit ``;`` getrennt angegeben werden. Es sind auch **reguläre Ausdrücke** möglich.

.. _api-config-security:

Security
--------

.. seealso::

   Anhang :ref:`annex-security`: Überblick, Risikostufen und Empfehlungen für alle sicherheitsrelevanten Schlüssel.

.. code-block:: xml

  <section name="security">
      <add key="disable-anti-forgery" value="true" /> <!-- default: false. true is not recommended for production -->

      <!-- optional: credentials for secured endpoints, e.g. cache/clear -->
      <add key="secure-endpoint-url-password" value="****************************" />
      <add key="secure-endpoint-basicauth-username" value="admin" />
      <add key="secure-endpoint-basicauth-password" value="**************************************" />

      <!-- default: false. true disables the validation of TLS server certificates for outbound connections (not recommended) -->
      <add key="allow-untrusted-server-certificates" value="false" />

      <!-- optional: security report -->
      <add key="instance-profile" value="internet" />  <!-- internet | intranet -->
      <add key="report-instances" value="Staging API|https://staging.example.com/api, Staging Portal|https://staging.example.com/portal" />
  </section>

Für spezielle Szenarien, z. B. wenn die WebGIS API ausschließlich als **Backend für eine andere Anwendung**
dient oder ein Reverse Proxy die Überprüfung verhindert, kann es notwendig sein, die **Anti-Forgery-Token-Validierung** zu deaktivieren. 
Dies kann über die folgende Einstellung ``disable-anti-forgery`` in der ``api.config`` erfolgen.

Weiters können hier auch **Zugangsdaten** für geschützte Endpunkte (z. B. zum **Leeren des Caches**) hinterlegt werden.

* **``secure-endpoint-url-password``**: Ein **URL-Passwort**, das als **Query-Parameter ``pwd=***``** in der URL übergeben werden muss, um Zugriff auf den geschützten Endpunkt zu erhalten.
* **``secure-endpoint-basicauth-username``** und **``secure-endpoint-basicauth-password``**: Ein **Benutzername** und **Passwort** für die **HTTP Basic Authentication**, die für den Zugriff auf den geschützten Endpunkt erforderlich ist.

.. note::

  Da ``cache/clear`` elementar für die Wartung der WebGIS API ist, ist der Endpunkt standardmäßig auch ohne Authentifizierung erreichbar. 
  Es wird jedoch dringend empfohlen, diesen Endpunkt zu schützen, um Missbrauch zu verhindern. Sobald Zugangsdaten in der ``api.config`` hinterlegt sind, 
  ist der Endpunkt nur mehr mit gültigen Credentials erreichbar. 

  Ruft man ``cache/clear`` Beispielsweise nach einem CMS Deployment auf (siehe ``cms.config``), muss das *Url-Passwort* im Link mitübergeben werden:
  ``https://my-webgis-api/cache/clear?pwd=****************************``

  Für Instanzen, die öffentlich zugänglich sind, sollte die Authentifizierung für diesen Endpunkt unbedingt aktiviert werden, um Missbrauch zu verhindern.

  Veröffentlicht man das CMS über einen CMS Upload (siehe Abschnitt ``CMS Upload``), sind zusätzliche Sicherheitsmaßnahmen erforderlich (Client, Secret), um unbefugten Zugriff zu verhindern.
  Nach einem Upload erfolgt automatisch ein neu Laden des Caches, ein Aurfug von ``cache/clear`` ist in diesem Fall nicht notwendig. Trotzdem sollten der Endpunkt in öffentlich 
  zugänglichen Instanzen unbedingt geschützt werden, um Missbrauch zu verhindern.

Für den :ref:`Security-Bericht <annex-security-report>` gibt es folgende Schlüssel:

* **``instance-profile``**: ``internet`` oder ``intranet``. Gibt an, wie die Instanz betrieben wird. Der Security-Bericht und das
  Startup-Log zeigen dann nur die Bewertung für dieses Profil. Ohne Eintrag werden beide Bewertungen angezeigt.
* **``report-instances``**: weitere WebGIS-API- oder Portal-Instanzen, deren Bewertung im Security-Bericht dieser API angezeigt wird.
  Mehrere Einträge werden mit Komma getrennt, jeder Eintrag hat die Form ``Name|URL`` (der Name ist optional), z. B.
  ``Staging API|https://staging.example.com/api, Staging Portal|https://staging.example.com/portal, Produktion API|https://www.example.com/api``.
  Die Instanzen müssen dieselben Crypto-Keys verwenden und die Zugangsdaten für gesicherte Endpunkte gesetzt haben.

.. warning::

   Die API sendet an jede URL in ``report-instances`` ein kurzlebiges Admin-Token. Nur eigene, vertrauenswürdige Instanzen
   eintragen, möglichst mit ``https``.

.. versionadded:: 8.26.4901

   ``instance-profile`` und ``report-instances``.

.. _api-config-security-untrusted-certificates:

Ausgehende TLS-Verbindungen (Serverzertifikate)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. versionchanged:: 8.26.4301
   Die WebGIS API prüft die Serverzertifikate bei ausgehenden HTTPS-Verbindungen (Kartendienste, ArcGIS, WMS, ...) jetzt standardmäßig.
   Bisher wurde jedes Zertifikat akzeptiert.

Verwenden interne Dienste **selbstsignierte Zertifikate** oder Zertifikate einer **internen CA**, schlagen Verbindungen nach dem Update mit einem TLS-Fehler fehl.
Die empfohlene Lösung ist, die Zertifikate der internen CA im **Zertifikatsspeicher des Servers** (Vertrauenswürdige Stammzertifizierungsstellen) zu installieren.

Nur wenn das nicht möglich ist, kann die Prüfung mit dem Schlüssel ``allow-untrusted-server-certificates`` in der *Section* ``security`` abgeschaltet werden:

.. code-block:: xml

  <section name="security">
      <add key="allow-untrusted-server-certificates" value="true" /> <!-- default: false -->
  </section>

.. danger::

  Mit ``true`` werden **alle** Serverzertifikate akzeptiert. Ausgehende Verbindungen können dadurch abgehört oder manipuliert werden (Man-in-the-Middle).
  Diese Einstellung sollte nur für Legacy-Dienste in vertrauenswürdigen Netzen verwendet werden.

.. _api-config-security-subscriber-login:

Subscriber-Anmeldung
~~~~~~~~~~~~~~~~~~~~

.. versionadded:: 8.26.4502

.. seealso::

   Anhang :ref:`annex-security-subscriber-login` und :ref:`annex-security-keys`.

Über die Anmeldung ``/Subscribers/Login`` melden sich Kartenautoren und Administratoren (*Subscriber*) an der WebGIS API an.
Ist die API aus dem Internet erreichbar, schützen folgende Maßnahmen diese Anmeldung. Sie sind standardmäßig aktiv und können in der
*Section* ``security`` angepasst werden. Alle Schlüssel sind optional, die Werte im Beispiel entsprechen den Standardwerten:

.. code-block:: xml

  <section name="security">
      <!-- Anmelde-Cookie und Sitzung -->
      <add key="cookie-secure" value="auto" />
      <add key="session-max-lifetime-minutes" value="480" />
      <add key="session-idle-timeout-minutes" value="0" />

      <!-- Passwortregeln (nur für neue/geänderte Passwörter) -->
      <add key="password-min-length" value="12" />
      <add key="password-required-character-classes" value="0" />
      <add key="password-blocklist-file" value="" />

      <!-- Schutz vor Brute-Force-Angriffen -->
      <add key="login-captcha-after-failed-attempts" value="3" />
      <add key="login-lockout-after-failed-attempts" value="10" />
      <add key="login-lockout-minutes" value="1,5,15" />
      <add key="login-failed-attempts-reset-minutes" value="60" />
      <add key="login-ip-max-failed-attempts" value="30" />
      <add key="login-ip-window-minutes" value="15" />
      <add key="login-throttle-redis-connectionstring" value="" />
      <add key="captcha-lifetime-minutes" value="5" />
      <add key="password-verification-cache-seconds" value="300" />

      <!-- Zwei-Faktor-Authentifizierung -->
      <add key="mfa-required" value="none" />
      <add key="mfa-issuer" value="WebGIS" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``cookie-secure``
     - ``auto`` (Standard): Das Anmelde-Cookie erhält das *Secure*-Flag nur bei HTTPS-Aufrufen, lokale Installationen über ``http://localhost`` funktionieren weiterhin.
       ``always``: immer (nur mit HTTPS verwenden), ``never``: nie.
   * - ``session-max-lifetime-minutes``
     - Maximale Dauer einer Anmeldung unabhängig von der Aktivität. ``0`` = unbegrenzt (nicht empfohlen).
   * - ``session-idle-timeout-minutes``
     - Abmeldung nach dieser Zeit ohne Aktivität. ``0`` = deaktiviert.
   * - ``password-min-length``
     - Mindestlänge für neue bzw. geänderte Passwörter. Bestehende Passwörter bleiben gültig.
   * - ``password-required-character-classes``
     - Anzahl (``0`` - ``4``) der geforderten Zeichenklassen (Kleinbuchstabe, Großbuchstabe, Ziffer, Sonderzeichen).
       ``0`` = keine Vorgabe. Empfohlen ist eine ausreichende Länge in Kombination mit der Sperrliste.
   * - ``password-blocklist-file``
     - Optionale Textdatei mit gesperrten Passwörtern (ein Passwort pro Zeile), zusätzlich zur eingebauten Liste häufiger Passwörter.
       Relative Pfade beziehen sich auf das Anwendungsverzeichnis der API.
   * - ``login-captcha-after-failed-attempts``
     - Nach so vielen Fehlversuchen (pro Benutzername oder Client-IP) muss zusätzlich ein Captcha gelöst werden. ``0`` = immer Captcha.
   * - ``login-lockout-after-failed-attempts``
     - Nach so vielen Fehlversuchen wird der Benutzername vorübergehend gesperrt. ``0`` = keine Sperre.
   * - ``login-lockout-minutes``
     - Dauer der Sperre in Minuten, ansteigend für jeden weiteren Fehlversuch. Der letzte Wert wird wiederholt.
   * - ``login-failed-attempts-reset-minutes``
     - Fehlversuche eines Benutzernamens werden nach dieser Zeit ohne weitere Fehlversuche zurückgesetzt.
   * - ``login-ip-max-failed-attempts``
     - Fehlversuche pro Client-IP innerhalb von ``login-ip-window-minutes``, ab denen jede Anmeldung von dieser IP ein Captcha erfordert und verzögert wird
       (keine harte Sperre). ``0`` = deaktiviert.
   * - ``login-ip-window-minutes``
     - Zeitfenster für ``login-ip-max-failed-attempts``.
   * - ``login-throttle-redis-connectionstring``
     - Optional: Bei mehreren Instanzen (Load Balancing) können die Fehlversuche über **Redis** geteilt werden. Leer = im Speicher der jeweiligen Instanz.
   * - ``captcha-lifetime-minutes``
     - Gültigkeit eines Captchas. Jedes Captcha kann nur einmal verwendet werden.
   * - ``password-verification-cache-seconds``
     - Erfolgreiche Passwortprüfungen bei *Basic Authentication* bzw. *DataLinq* werden so lange zwischengespeichert, da das Hashen der Passwörter
       bewusst aufwendig ist. ``0`` = deaktiviert.
   * - ``mfa-required``
     - Wer die **Zwei-Faktor-Authentifizierung** verwenden muss: ``none`` (Standard, optional für alle), ``admins`` oder ``all``.
       Betroffene Subscriber werden bei der nächsten Anmeldung durch die Einrichtung geführt.
   * - ``mfa-issuer``
     - Name, unter dem der Eintrag in der Authenticator-App angezeigt wird.

.. _api-config-security-password-rules:

**Passwortregeln**

Neben der Mindestlänge werden neue Passwörter gegen eine Liste häufiger Passwörter (und optional ``password-blocklist-file``) geprüft.
Passwörter, die den Benutzernamen, Vornamen, Nachnamen oder die E-Mail-Adresse enthalten, und triviale Muster (z. B. ``aaaaaaaaaaaa`` oder ``123456789012``)
sind nicht erlaubt. Bestehende Passwörter bleiben gültig, die Regeln greifen nur beim Anlegen oder Ändern eines Passworts.

Das Standardpasswort ``webgisauthor`` der Erstinstallation kann nicht mehr als neues Passwort gesetzt werden. Meldet sich ein Subscriber damit an,
muss er das Passwort sofort ändern (siehe :ref:`hardening-default-passwords`).

.. _api-config-security-mfa:

**Zwei-Faktor-Authentifizierung (MFA)**

Subscriber können auf der Seite **Konto** (nach der Anmeldung) eine Zwei-Faktor-Authentifizierung mit einer Authenticator-App (TOTP, z. B. Microsoft oder Google Authenticator)
einrichten und erhalten dabei Wiederherstellungscodes. Auf derselben Seite kann jeder Subscriber auch sein eigenes Passwort ändern (Angabe des aktuellen Passworts erforderlich).
Administratoren können die Zwei-Faktor-Authentifizierung eines Subscribers zurücksetzen.

.. important::

  Bei einer **SQL-Datenbank** für die Subscriber muss nach dem Update einmal die **Setup**-Seite der API ausgeführt werden. Dabei wird die Tabelle
  ``webgis_api_subscriber_mfa`` angelegt. Solange die Tabelle fehlt, funktioniert die Anmeldung wie bisher, die Zwei-Faktor-Authentifizierung wird jedoch
  ausgegraut und mit einem entsprechenden Hinweis angezeigt. Bei einer dateibasierten Subscriber-Datenbank ist keine Migration notwendig.

.. note::

  * *Basic Authentication* und *DataLinq*-Zugriffe verwenden weiterhin nur Benutzername und Passwort (ohne zweiten Faktor).
  * Die MFA-Schlüssel werden mit dem Crypto-Key der API verschlüsselt. Wird dieser geändert, muss die Zwei-Faktor-Authentifizierung der Subscriber zurückgesetzt werden.
  * Nach dem Update auf diese Version müssen sich alle Subscriber einmal neu anmelden.

.. _api-config-security-hmac:

HMAC-Authentifizierung
~~~~~~~~~~~~~~~~~~~~~~

.. versionadded:: 8.26.4904

Viewer und API-Clients signieren Aufrufe an die API mit einem HMAC-Schlüssel. Die Prüfung dieser Aufrufe kann in der
*Section* ``security`` angepasst werden. Alle Schlüssel sind optional, die Werte im Beispiel entsprechen den Standardwerten:

.. code-block:: xml

  <section name="security">
      <add key="hmac-key-lifetime-minutes" value="0" />
      <add key="hmac-min-version" value="1" />
      <add key="hmac-max-clock-skew-seconds" value="60" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``hmac-key-lifetime-minutes``
     - Lebensdauer der HMAC-Schlüssel, die die API selbst für **API-Clients** (``requesthmac``, Client-Id/Secret) erzeugt. ``0`` = Standard des Caches (7 Tage).
       Die Schlüssel der im Portal angemeldeten Benutzer werden vom Portal erzeugt; deren Lebensdauer wird in der ``portal.config`` eingestellt
       (siehe :ref:`hmac-key-lifetime-minutes <portal-config-hmac-key-lifetime>`).
   * - ``hmac-min-version``
     - Aufrufe, die mit einer älteren HMAC-Schlüsselversion signiert sind, werden abgelehnt. ``1`` = alle Versionen erlaubt, ``2`` = nur die aktuelle Version.
       Gilt für alle Schlüssel, auch für die vom Portal erzeugten.
   * - ``hmac-max-clock-skew-seconds``
     - Maximale Abweichung des Zeitstempels eines Aufrufs von der Serverzeit, **in beide Richtungen**. Bisher wurden Zeitstempel in der Zukunft
       unbegrenzt akzeptiert. Gehen die Uhren von Clients vor, kann der Wert erhöht werden. Gilt für alle Schlüssel.

.. note::

  Der Vergleich der Signatur erfolgt ab dieser Version zeitkonstant.

.. _api-config-security-custom-services:

Benutzerdefinierte Dienste
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. versionadded:: 8.26.4801

.. seealso::

   Anhang :ref:`annex-security-custom-services`.

Mit ``webgis.usability.allowAddCustomServices`` (``custom.js``) können Benutzer im Viewer eigene WMS/ArcGIS-Dienste über eine URL
zur Karte hinzufügen. Die API ruft diese Dienste selbst ab. Damit das funktioniert, muss die API das zusätzlich erlauben:

.. code-block:: xml

  <section name="security">
      <add key="allow-custom-services" value="false" />
      <add key="custom-services-allow-hosts" value="" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``allow-custom-services``
     - ``false`` (Standard): Die API lehnt benutzerdefinierte Dienste ab, auch wenn die Option im Viewer aktiv ist.
       ``true``: Benutzerdefinierte Dienste sind erlaubt. Der Host der Dienst-URL muss dann auf **öffentliche** Adressen auflösen;
       ``localhost``, private, Loopback- und Link-Local-Adressen (z. B. ``10.*``, ``192.168.*``, ``169.254.*``) werden abgelehnt.
   * - ``custom-services-allow-hosts``
     - Hosts, die ohne diese Adressprüfung erlaubt sind, z. B. interne Kartenserver im Intranet. Getrennt durch ``;`` oder ``,``.
       Erlaubt sind exakte Hostnamen (``gis.intern.firma.local``) und Subdomain-Muster (``*.intern.firma.local``).
       ``*`` erlaubt alle Hosts (nicht empfohlen).

Die bestehende ``security-add-custom-services-host-blacklist`` (siehe :ref:`annex-security-custom-services`) gilt weiterhin
zusätzlich, um auch öffentliche Hosts zu sperren. ``forbidden`` schaltet benutzerdefinierte Dienste weiterhin ganz ab.

.. important::

  Bisher waren benutzerdefinierte Dienste ohne serverseitige Freischaltung möglich. Nach dem Update muss
  ``allow-custom-services`` auf ``true`` gesetzt werden, wenn die Funktion im Viewer genutzt wird. Interne Dienste
  müssen zusätzlich in ``custom-services-allow-hosts`` eingetragen werden.

.. _api-config-security-visfilter:

Darstellungsfilter (Visfilter)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. versionadded:: 8.26.4801

.. seealso::

   Anhang :ref:`annex-security-visfilter`.

Werte aus URL-Parametern (``[url-parameter:...]``) in Darstellungsfiltern werden serverseitig geprüft, bevor sie in die
SQL-WHERE-Klausel eingesetzt werden:

.. code-block:: xml

  <section name="security">
      <add key="visfilter-value-validation" value="strict" />
  </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``visfilter-value-validation``
     - ``strict`` (Standard): Werte innerhalb von ``'...'`` werden maskiert, Werte außerhalb von Anführungszeichen dürfen nur
       Buchstaben, Ziffern und ``_ . , : -`` enthalten. Die fertige Klausel darf kein ``;``, ``--`` oder keine Kommentare
       enthalten und muss ausgewogene Klammern/Anführungszeichen haben.
       ``legacy``: früheres, ungeprüftes Einsetzen (nur als Übergangslösung; der Security-Bericht bewertet das als Abweichung).

.. important::

  Parameterwerte ohne Anführungszeichen mit Leerzeichen, Klammern, ``=``, ``%`` oder ``/`` sowie Filter-Vorlagen mit
  Kommentaren oder ``;`` werden nach dem Update abgelehnt. Vorlage bzw. Wert anpassen oder übergangsweise ``legacy`` setzen.

.. _api-config-middleware:
Middleware
----------

In der **WebGIS API** können über die **Middleware** zusätzliche Funktionen implementiert werden, 
z. B. **Logging**, **Forwarding** oder **Sicherheitsprüfungen**.

.. code-block:: xml

  <section name="middleware">
      <!-- optional: Forwarded Headers Middleware, default: false -->
      <!-- can be helpfull when WebGIS API is behind a reverse proxy and the original client IP and protocol information is needed -->
      <add key="use-x-forwarded-headers" value="true" />
      <!-- optional: log forwarded headers, default: false, only for debugging purposes -->
      <!-- logs the original client IP and protocol information in the API logs (information level) -->
      <!-- should only be enabled if use-x-forwarded-headers is true and the API is behind a reverse proxy -->
      <add key="use-x-forwarded-headers-logging" value="true" />
      <!-- optional: trusted reverse proxies, default: loopback only -->
      <add key="x-forwarded-known-proxies" value="10.0.0.5,10.0.0.6" />
      <add key="x-forwarded-known-networks" value="10.0.0.0/8" />
  </section>

.. versionadded:: 8.26.4502
   ``x-forwarded-known-proxies`` und ``x-forwarded-known-networks``

Die *X-Forwarded*-Header werden nur von vertrauenswürdigen Proxies übernommen, standardmäßig nur von ``localhost``. Läuft der Reverse Proxy auf einem anderen Server,
müssen dessen IP-Adressen (``x-forwarded-known-proxies``, durch Beistrich getrennt) bzw. Netzwerke in CIDR-Schreibweise (``x-forwarded-known-networks``) angegeben werden.
Andernfalls sieht die API die IP-Adresse des Proxies statt jener des Clients, was u. a. den Schutz der :ref:`Subscriber-Anmeldung <api-config-security-subscriber-login>` vor
Brute-Force-Angriffen (Fehlversuche pro Client-IP) beeinträchtigt.

HttpClient
----------

.. code-block:: xml

  <section name="httpclient">
      <add key="default-timeout-seconds" value="300"/> <!-- default:0 = 100 secs --> 
  </section> 

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``default-timeout-seconds``
     - Gibt die maximale Wartezeit an, die ein Http Request (zB auf ein MapService wartet)
       Ist der Wert auf ``0`` oder nicht gesetzt, 
       wird der Standardwert **100 Sekunden** verwendet. 

       Der Wert, wie lange auf einen MapServer Dienst gewartet wird, wird eigentlich im CMS 
       für jeden Dienst extra konfiguriert. Werte die höher sind als der hier gesetzte Wert,
       werden ignoriert. Der hier angeführte Werte ist der **maximale Timeout** für alle Request.

       Ein Erhöhen oder setzen dieses Wertes macht nur Sinn, wenn es Kartendienste gibt, die beim
       Drucken mit großen Papierformaten und Auflösungen länger als 100 Sekunden brauchen.
       WebGIS wartet beim Drucken immer maximal 100 Sekunden auf einen Dienst, egal was im CMS
       konfiguriert ist. Ist im CMS ein höher Wert konfiguriert, muss dieser auch hier gesetzt werden.

.. _api-config-datalinq:

DataLinq 
---------

Über die *Section* kann angegeben werden, ob **DataLinq** von einer **WebGIS API Instanz** angeboten wird.

.. code-block:: xml

   <section name="datalinq">
      <add key="include" value="true" />
      <add key="allow-code-editing" value="true" />

      <!-- optional: Engine & Serverside Encryption -->     
      <add key="razor-engine" value="default" /> <!-- default, legacy -->
      <add key="api-encryption-level" value="DefaultStaticEncryption" /> <!-- DefaultStaticEncryption, None, RandomSaltedPasswordEncryption -->

      <!-- optional -->
      <add key="allowed-code-api-clients" value="https://my-server/cms" />
      <add key="initialize-sandbox-on-startup" value="false" />  <!-- default: false -->
      <add key="environment" value="production" /> <!-- default, production, development, test -->
      <add key="add-namespaces" value="" />
      <add key="add-razor-whitelist" value="DXImageTransform.Microsoft." />
      <add key="add-razor-blacklist" value="ForbiddenNamespace." />
      <add key="add-css" value="-/content/styles/my-company/default.css?{version}" />
      <add key="add-js" value="-/scripts/api/three_d.js?{version}" />

      <!-- optional: SelectEngines>
      <add key="SelectEngines:TextFileEngine:AllowedPaths:0" value="C:\datalinq\data\" />
      <add key="SelectEngines:TextFileEngine:AllowedPaths:1" value="C:\webgis\data\" />
      <add key="SelectEngines:TextFileEngine:AllowedExtensions:1" value=".txt" />
      <add key="SelectEngines:TextFileEngine:AllowedExtensions:0" value=".csv" />
    
      <add key="ImageRequestWhiteList:0" value="https://localhost/" />
      <add key="ImageRequestWhiteList:1" value="https://gisserver1.com/" />
      <add key="ImageRequestWhiteList:2" value="https://gisserver2.com/" />
      
      <!-- optional: experimentell -->
      <add key="use-cache-token-for-one-2-n-links" value="true" />  <!-- default: false -->
   </section>

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - **Attribut**
     - **Beschreibung**
   * - ``include``
     - Gibt an, ob **DataLinq** über diese Instanz angeboten wird.
   * - ``allow-code-editing``
     - Steuert, ob **DataLinq-Objekte** (Endpoints, Queries, Views) über eine **DataLinq.Code-Instanz** bearbeitet werden können.
       
       .. danger::

          Aus **Sicherheitsgründen** sollte dies grundsätzlich nur in der **Entwicklungsumgebung** aktiviert sein, im **Internet** nie. Auf **Produktivsystemen** sollte DataLinq nur als **Read-Only** verwendet werden (siehe :ref:`annex-security-datalinq`).
   * - ``razor-engine``
     - Gibt an, welche **Razor-Engine** verwendet wird. Standardmäßig ist dies die **DataLinqLanguageEngineRazor** (``default``).  
       Die **LegacyEngine** (``legacy``) ist eine ältere Version, die nicht mehr weiterentwickelt wird. 
       Diese sollte nur eingesetzt werden, wenn nach dem Umstieg von einer älteren WebGIS Version (6.x)
       Probleme beim rendern bestehender *Views* auftreten.
   * - ``api-encryption-level``
     - In den DataLinq Endpoints und Queries können teils sensible Daten wie Connection Strings und
       SQL Statements stehen. Der Wert hier gibt an mit welchen Verschlüsselungslevel 
       **serverseitig** gespeicherte *Connection Strings* und *Query Statements* verspeichert werden.
       
       - ``DefaultStaticEncryption`` (default): Daten werden im Storage mit einem fixen Password verschlüsselt
       - ``None``: Sensible Daten werden im Storage Unverschlüsselt abgelegt
       - ``RandomSaltedPasswordEncryption``: Daten werden mit einem hier zufällig für die Instanz
         generierten Password und einem zufällig generierten Salt verschlüsselt. 
       
       Die letzte Variante ist die sicherste, es kann jedoch passieren, dass unterschiedliche 
       Instanzen die DataLinq Objekte nicht mehr lesen können, da sie mit einem anderen Password
       verschlüsselt wurden. Empfohlen wird daher die Variante ``DefaultStaticEncryption``, hier sind 
       die Daten verschlüsselt, können aber von allen Instanzen gelesen werden.
       
       .. important::

          Bei der Verwendung von **DataLinq** ist es wichtig, dass die **Verschlüsselung** für alle Instanzen gleich ist.  
          Andernfalls können **DataLinq-Objekte** nicht mehr gelesen werden.  
          Dies gilt insbesondere für **WebGIS-Instanzen**, die auf verschiedene **Server verteilt** sind. 

   * - ``allowed-code-api-clients``
     - Falls **Code-Bearbeitung** erlaubt ist, können hier die **URLs** der **autorisierten DataLinq.Code-Instanzen** angegeben werden (mit Komma getrennt). In einer WebGIS-Umgebung ist dies meist die URL zum **WebGIS CMS**. Falls eine nicht autorisierte DataLinq.Code-Instanz versucht, Änderungen vorzunehmen, wird eine Fehlermeldung ausgegeben (*Invalid client*).

       .. versionchanged:: 8.26.4901

          Schema, Host und Port der Rücksprung-URL müssen exakt mit einem Eintrag übereinstimmen, der Pfad muss auf ganze Pfadsegmente passen (``https://my-server/cms`` erlaubt ``https://my-server/cms/...``, aber nicht ``https://my-server/cms-test``). Ist **kein Eintrag** angegeben, sind nur DataLinq.Code-Instanzen erlaubt, die unter **derselben Adresse (Schema, Host, Port)** wie die API laufen. Liegt das CMS auf einem anderen Host oder Port, muss dessen URL hier eingetragen werden. Laufen API und Client beide auf ``localhost`` (Entwicklung), wird der Port nicht verglichen.

          Anmelde-Tokens für DataLinq.Code laufen nach 24 Stunden ab. Nach dem Update ist eine einmalige Neuanmeldung notwendig.
   * - ``initialize-sandbox-on-startup``
     - Gibt an, ob die **DataLinq-Sandbox** beim **Start der API** initialisiert oder upgedated werden soll.  
       Da die Sandbox nur Hilfe für die Entwicklung ist sollte sie nur auf **Entwicklungs- oder Testsystemen** initialisiert werden.
       Auf Produktionssystemen sollte dieser Wert auf ``false`` gesetzt werden.
   * - ``environment``
     - Gibt an, welche **Umgebung** für die Instanz verwendet wird. Dies beeinflusst z. B., welcher **Connection-String** für Endpunkte verwendet wird.  
       **Mögliche Werte:** ``production``, ``development``, ``test``.
   * - ``add-namespaces``
     - Liste zusätzlicher **Namespaces**, die in **Views** genutzt werden dürfen (getrennt durch Komma).

       .. danger::

          Jeder zusätzliche Namespace kann ein **Sicherheitsrisiko** darstellen. Standardmäßig sind ``System``, ``System.Linq`` und ``System.Text`` eingebunden.
   * - ``add-razor-whitelist``
     - Liste von **Ausnahmen**, die bei der **Validierung von Razor Views** ignoriert werden. Dies kann verwendet werden, um bestimmte Werte aus der **Blacklist** explizit zuzulassen.

       Beispiel: Styles mit ``DXImageTransform.Microsoft...`` werden standardmäßig blockiert, da ``Microsoft.`` in der **Blacklist** enthalten ist.  

       Um **gezielte Ausnahmen** zuzulassen, sollte hier nur der **nötige spezifische Wert** eingetragen werden.
   * - ``add-razor-blacklist``
     - Liste zusätzlicher Begriffe, die in Razor Views **gesperrt** werden.  Standardmäßig enthält die **Blacklist** bereits: ``System.``, ``Microsoft.``.  Hier können weitere Begriffe hinzugefügt werden, um potenzielle **Sicherheitslücken** zu vermeiden.
   * - ``add-css``
     - Liste von **benutzerdefinierten CSS-Dateien**, die in **allen Report Views** geladen werden.  
       
       **Syntax:** Absolute Pfade (``https://...``) oder **relative Pfade** (``-/...``).  
       
       Der Platzhalter ``{version}`` sorgt dafür, dass nach einem API-Update keine veralteten CSS-Dateien aus dem **Cache** geladen werden.
   * - ``add-js``
     - Liste von **benutzerdefinierten JavaScript-Dateien**, die in **allen Report Views** eingebunden werden. Funktioniert analog zu ``add-css`` und ermöglicht das **Einbinden eigener Skripte**.

   * - ``SelectEngines``
     - Manche **SelectEngines** benötigen erweiterte Einstellungen 
     
       (siehe https://docs.webgiscloud.com/de/datalinq/configuration-api.html#datalinq-api)
       
       Einstellungen für die einzelnen **SelectEngines** können wie oben Beispiel angeben werden
       
       (``dotnet-config`` Konvention: ``:`` Unterteilt *Section*, Arrays mit Indexwerten, ...).
       
       Ein Beispiel ist die **TextFileEngine**, die es erlaubt Textfiles vom Server 
       auszugeben. Hier kann angeführt werden, auf welche Verzeichnisse und 
       Dateierweiterungen zugegriffen werden darf.

   * - ``ImageRequestWhiteList`` (optional)
     - Liste erlaubter URL-Präfixe, von denen externe Bilder geladen werden dürfen. 
       Wird der Abschnitt nicht angeführt, sind keine externen Bildquellen freigegeben.
       
       .. note::

          Wird beispielsweise von @SECURITY.GetAgsImage(...) genutzt zur Überprüfung,
          ob die angegebene URL in der Whitelist enthalten und daher erlaubt ist.

   * - ``use-cache-token-for-one-2-n-links``
     - **Experimentelles Feature!** Für 1:n links aus der Ergebnisliste werden an die *integrierte* DataLinq API (die, die in der 
       aktuellen WebGIS API integrierte ist) bei Reports nicht mehr die Parameter per ``HTTP-GET`` übergeben, sondern beim Klick vorab 
       gepostet. Beim Aufruf wird dann nur mehr ein ``datalinqCacheToken`` übergeben, der intern auf die die Parameter verweist.
       Dadurch kann das Problem gelöst werden, dass Url-Parameter zu lang werden.


**Überprüfung der DataLinq-Konfiguration**
Um zu prüfen, ob die **DataLinq-Einstellungen** korrekt gesetzt sind, kann die **API** mit folgendem Pfad aufgerufen werden:

.. image:: img/config-tools9.png