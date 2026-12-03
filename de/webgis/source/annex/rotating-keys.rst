.. _annex-rotating-keys:

Sicherheitsschlüssel rotieren (Schritt für Schritt)
===================================================

.. versionadded:: 8.26.4904

Diese Anleitung beschreibt, wie rotierende Sicherheitsschlüssel (``keys.rotation.config``) eingeführt und regelmäßig
ausgetauscht werden. Sie richtet sich an WebGIS-Betreiber ohne tiefes IT-Wissen. Die technischen Hintergründe sind unter
:ref:`hardening-rotation-keys` beschrieben.

.. contents:: Inhalt dieser Seite
   :local:
   :depth: 2

Worum geht es?
--------------

WebGIS verschlüsselt z. B. Anmelde-Cookies mit einem Schlüssel. Bisher ist das immer der Standardschlüssel aus der ``keys.config``,
der sich nie ändert. Mit rotierenden Schlüsseln kann dieser Schlüssel für kurzlebige Werte regelmäßig ausgetauscht werden.
Wird ein Schlüssel bekannt, kann er sofort ersetzt werden.

Zwei Begriffe reichen zum Verständnis:

- **aktiver Schlüssel** (``active``): Damit werden neue Cookies und Tokens verschlüsselt. Es gibt immer höchstens einen.
- **akzeptierter Schlüssel** (``accepted``): Damit verschlüsselte Cookies und Tokens werden noch angenommen, es werden aber keine neuen
  damit erstellt.

Ein Schlüssel durchläuft also immer dieselben Stationen: **neu (akzeptiert)** → **aktiv** → **akzeptiert** → **entfernt**.

.. note::

   Die ``keys.config`` wird dabei **nie** verändert. Sie wird weiterhin für dauerhaft gespeicherte Werte (z. B. gespeicherte Karten)
   benötigt und muss wie bisher geschützt werden.

Bevor Sie beginnen
------------------

Halten Sie folgende Dinge bereit:

#. **Das webgis.deploy-Verzeichnis**, z. B. ``C:\deploy\webgis`` (siehe :doc:`../installation/webgis_deploy`).
   Alle Befehle auf dieser Seite werden dort in einer Eingabeaufforderung (``cmd`` oder PowerShell) ausgeführt.
   Die Schlüsseldatei wird von webgis.deploy unter ``_deploy_repository\keys.rotation.config`` verwaltet.

#. **Eine Liste aller Instanzen**, die zusammengehören: API, Portal, CMS und weitere Instanzen Ihrer Organisation,
   die Daten austauschen (z. B. Ziel-Instanzen eines CMS-Uploads). Notieren Sie für jede Instanz:

   - die Adresse (z. B. ``https://my-webgis-api``),
   - das **Schlüssel-Verzeichnis**. Das ist das Verzeichnis, in dem die ``keys.config`` liegt, meist
     ``webgis-repository\security\keys`` bzw. der Pfad aus ``shared-crypto-keys-path``.

   Verwenden mehrere Instanzen dasselbe (gemeinsame) Schlüssel-Verzeichnis, muss die Datei nur einmal dorthin kopiert werden.

#. **Das Passwort für gesicherte Endpunkte** (``secure-endpoint-url-password`` in der Section ``security`` der ``api.config`` und
   ``portal.config``, siehe :ref:`annex-security-endpoints`). Es wird zum Neuladen der Schlüssel ohne Neustart benötigt.
   Ist kein Passwort konfiguriert, müssen die Anwendungen stattdessen neu gestartet werden.

#. **Eine Sicherungskopie** des Schlüssel-Verzeichnisses jeder Instanz.

.. important::

   Bearbeiten Sie die Datei ``keys.rotation.config`` nie von Hand. Eine beschädigte Datei verhindert den Start der Anwendung.
   Verwenden Sie immer die ``webgis.deploy``-Befehle auf dieser Seite.

Wiederkehrende Handgriffe
-------------------------

Die folgenden zwei Handgriffe kommen in jedem Ablauf mehrmals vor.

.. _annex-rotating-keys-distribute:

Datei verteilen
^^^^^^^^^^^^^^^

Die Datei ``_deploy_repository\keys.rotation.config`` muss in das Schlüssel-Verzeichnis **jeder** Instanz kopiert werden.
Dafür gibt es zwei Möglichkeiten:

- Beim nächsten Deployment mit webgis.deploy wird die Datei automatisch mitkopiert (wie die ``keys.config``).
- Ohne Deployment kopiert man sie mit ``--keys-rotation-copy`` in ein Schlüssel-Verzeichnis. Den Befehl für jedes
  Schlüssel-Verzeichnis wiederholen:

  .. code-block:: text

     webgis.deploy.exe --keys-rotation-copy --target \\server1\webgis-repository\security\keys
     webgis.deploy.exe --keys-rotation-copy --target \\server2\webgis-repository\security\keys

  Jeder andere ``--keys-rotation-*``-Befehl kann ebenfalls mit ``--target`` aufgerufen werden. Dann wird die geänderte Datei gleich in
  dieses Verzeichnis kopiert.

.. _annex-rotating-keys-reload:

Schlüssel neu laden
^^^^^^^^^^^^^^^^^^^

Die Anwendungen lesen die Datei nur beim Start. Nach dem Verteilen muss jede Instanz die Schlüssel neu laden.
Dafür im Browser folgende Adressen aufrufen (``IHR-PASSWORT`` durch das Passwort für gesicherte Endpunkte ersetzen):

- Portal und zugehörige API gemeinsam: ``https://my-webgis-portal/cache/reloadkeys?reloadApi=true&pwd=IHR-PASSWORT``
- weitere API-Instanzen: ``https://my-webgis-api/cache/reloadkeys?pwd=IHR-PASSWORT``
- CMS: am CMS anmelden und ``https://my-webgis-cms/admin/reloadkeys`` aufrufen

Die Antwort sollte ``"success":true`` enthalten. Der Wert ``rk_hash`` ist ein Fingerabdruck der geladenen Schlüssel und muss
**bei allen Instanzen gleich sein**. Werden mehrere Instanzen über eine Message Queue betrieben, laden die anderen Instanzen automatisch mit.

Alternativ können alle Anwendungen neu gestartet werden (z. B. Application Pools im IIS recyceln).

Zur Kontrolle zeigt die Info-Seite des Portals (``https://my-webgis-portal/instance/info``) den Text
**Rotation keys match API Instance** in grün an, wenn Portal und API dieselben Schlüssel verwenden.

.. _annex-rotating-keys-introduce:

Erstmaliges Einführen
---------------------

Dieser Ablauf ist nur einmal notwendig. Die Einführung erfolgt in zwei Durchgängen, damit es zu keiner Unterbrechung kommt.

**Schritt 1 – Neuen Schlüssel erzeugen**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-create

Die Ausgabe enthält die **Id** des neuen Schlüssels, z. B.:

.. code-block:: text

   Created C:\deploy\webgis\_deploy_repository\keys.rotation.config with key 20261203-121951-2778 (accepted)

Der Schlüssel ist zunächst nur *akzeptiert*. Es ändert sich für Benutzer noch nichts.

**Schritt 2 – Verteilen und neu laden**

Datei auf alle Instanzen :ref:`verteilen <annex-rotating-keys-distribute>` und :ref:`neu laden <annex-rotating-keys-reload>`.
Prüfen, dass ``rk_hash`` bei allen Instanzen gleich ist.

**Schritt 3 – Schlüssel aktivieren**

Erst wenn **alle** Instanzen den Schlüssel kennen, die Id aus Schritt 1 aktivieren:

.. code-block:: text

   webgis.deploy.exe --keys-rotation-activate 20261203-121951-2778

**Schritt 4 – Erneut verteilen und neu laden**

Wie in Schritt 2. Ab jetzt wird der Standardschlüssel für Cookies und Tokens nicht mehr angenommen.

.. warning::

   Nach Schritt 4 müssen sich **alle Benutzer einmal neu anmelden**, weil ihre bisherigen Cookies noch mit dem Standardschlüssel
   verschlüsselt sind. Führen Sie Schritt 3 und 4 daher am besten zu einer ruhigen Zeit durch und informieren Sie die Benutzer.

.. _annex-rotating-keys-rotate:

Regelmäßig rotieren
-------------------

Empfohlen wird ein fester Rhythmus, z. B. alle drei bis sechs Monate. Wie oft rotiert wird, entscheiden die Betreiber.

**Schritt 1 – Neuen Schlüssel hinzufügen**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-add

Die Ausgabe enthält die Id des neuen Schlüssels, z. B. ``Added key 20270301-080000-a1b2 (accepted)``.

**Schritt 2 – Verteilen und neu laden**

Datei auf alle Instanzen :ref:`verteilen <annex-rotating-keys-distribute>` und :ref:`neu laden <annex-rotating-keys-reload>`.

**Schritt 3 – Neuen Schlüssel aktivieren**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-activate 20270301-080000-a1b2

Der bisher aktive Schlüssel wird dabei automatisch *akzeptiert*. Angemeldete Benutzer bleiben angemeldet.

**Schritt 4 – Verteilen und neu laden**

Wie in Schritt 2.

**Schritt 5 – Übergangszeit abwarten**

Warten Sie eine Übergangszeit ab, z. B. eine Woche. Benutzer, die sich in dieser Zeit anmelden, erhalten bereits ein Cookie mit dem
neuen Schlüssel.

**Schritt 6 – Alten Schlüssel entfernen**

Die Ids und der Status aller Schlüssel werden so angezeigt:

.. code-block:: text

   webgis.deploy.exe --keys-rotation-list

.. code-block:: text

   20261203-121951-2778  accepted  created 2026-12-03 12:19 UTC
   20270301-080000-a1b2  active    created 2027-03-01 08:00 UTC

Den alten (``accepted``) Schlüssel entfernen:

.. code-block:: text

   webgis.deploy.exe --keys-rotation-remove 20261203-121951-2778

**Schritt 7 – Verteilen und neu laden**

Wie in Schritt 2. Benutzer, deren Cookie noch mit dem alten Schlüssel verschlüsselt ist, müssen sich neu anmelden.

.. note::

   Der aktive Schlüssel kann nicht entfernt werden. Dazu muss zuerst ein anderer Schlüssel aktiviert werden.

.. _annex-rotating-keys-emergency:

Notfall: Ein Schlüssel ist bekannt geworden
-------------------------------------------

Besteht der Verdacht, dass ein Schlüssel in falsche Hände geraten ist, werden alle Schlüssel sofort ersetzt:

**Schritt 1 – Alle Schlüssel durch einen neuen, aktiven Schlüssel ersetzen**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-create --active --force

**Schritt 2 – Sofort verteilen und neu laden**

Alle Benutzer müssen sich neu anmelden. Das ist in diesem Fall gewollt.

.. important::

   Ist die ``keys.config`` (der Standardschlüssel) selbst betroffen, reicht das Rotieren nicht aus, weil damit auch dauerhaft gespeicherte
   Werte geschützt sind. Wenden Sie sich in diesem Fall an Ihren WebGIS-Support.

Probleme und Lösungen
---------------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Problem
     - Lösung
   * - Benutzer werden ständig abgemeldet oder Karten im Portal laden nicht.
     - Die Instanzen verwenden unterschiedliche Schlüssel. ``rk_hash`` aller Instanzen vergleichen, die Datei erneut
       :ref:`verteilen <annex-rotating-keys-distribute>` und :ref:`neu laden <annex-rotating-keys-reload>`.
   * - Die Info-Seite des Portals zeigt **Warning - Rotation keys differ from API Instance**.
     - Portal und API haben unterschiedliche Schlüssel geladen. Beim Portal ``cache/reloadkeys?reloadApi=true`` aufrufen.
   * - ``reloadkeys`` liefert ``"success":false``.
     - Die Datei im Schlüssel-Verzeichnis ist beschädigt. Die bisherigen Schlüssel bleiben aktiv. Die Datei aus
       ``_deploy_repository`` erneut verteilen.
   * - ``reloadkeys`` liefert den Statuscode 401.
     - Das Passwort fehlt, ist falsch oder es ist kein ``secure-endpoint-url-password`` konfiguriert. Alternativ die Anwendung
       neu starten.
   * - Die Anwendung startet nicht mehr. Im Log steht ein Fehler mit ``keys.rotation.config``.
     - Die Datei ist beschädigt. Die Datei aus ``_deploy_repository`` erneut verteilen oder die Sicherungskopie zurückspielen.
   * - Ein CMS-Upload auf eine andere Instanz schlägt fehl.
     - Die Ziel-Instanz hat andere Schlüssel. Die Datei auch dorthin verteilen und neu laden.
   * - Rotierende Schlüssel sollen wieder deaktiviert werden.
     - Die Datei ``keys.rotation.config`` aus allen Schlüssel-Verzeichnissen löschen und alle Instanzen neu starten. Danach
       gilt wieder der Standardschlüssel. Alle Benutzer müssen sich neu anmelden.
