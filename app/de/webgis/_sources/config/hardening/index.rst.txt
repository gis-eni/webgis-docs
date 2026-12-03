================================
Sicherheitsmaßnahmen (Hardening)
================================

Eine sichere Konfiguration des *WebGIS Portals* ist essenziell, um **Datenverluste, unbefugten Zugriff und Manipulationen** zu verhindern. Selbst wenn die Anwendung nur **im Intranet** genutzt wird, sind zusätzliche Schutzmaßnahmen notwendig, da **die gleichen sensiblen Daten übertragen und gespeichert werden wie bei einer öffentlich zugänglichen Anwendung**.  

.. caution::

    Web-Security ist ein komplexes Thema, das je nach Organisation unterschiedliche Anforderungen haben kann. Diese Beschreibung dient daher lediglich als Orientierungspunkt und stellt eine empfohlene Mindestkonfiguration dar. Es wird empfohlen, weitere Sicherheitsmaßnahmen individuell an die spezifischen Gegebenheiten der eigenen IT-Infrastruktur anzupassen.

Dieser Abschnitt beschreibt empfohlene Sicherheitsmaßnahmen, um das System bestmöglich zu schützen. Weitere generelle Informationen zur Sicherheit von Webapplikationen finden Sie im Anhang unter :doc:`Sicherheitsmaßnahmen für das WebGIS Portal </annex/index>`.


.. _hardening-default-passwords:

Standardpasswörter ändern
=========================

Bei der Erstinstallation enthält das System vordefinierte Benutzerkonten mit Standardpasswörtern, die allgemein bekannt sind. Diese Passwörter sollten **sofort nach der Installation** geändert werden, um unbefugten Zugriff zu verhindern.

Author-Account
--------------

Dieses Konto wird für das **Bearbeiten und Veröffentlichen von Inhalten** genutzt. Wenn das Standardpasswort nicht geändert wird, könnten sich andere Personen unbefugt einloggen und Karten oder andere Daten manipulieren.

.. versionchanged:: 8.26.4502
   Meldet sich ein Subscriber mit dem Standardpasswort ``webgisauthor`` an, muss er sofort ein neues Passwort vergeben.
   Das Standardpasswort kann nicht mehr als neues Passwort gesetzt werden.

Admin-Account in der API
------------------------

Der API-Administrator hat **erweiterte Rechte**, um wichtige Einstellungen der Anwendung zu ändern. Ein Angreifer mit Zugriff auf dieses Konto könnte die gesamte Anwendung kontrollieren oder sogar Daten löschen. Deshalb ist es entscheidend, das Standardpasswort zu ersetzen.

Um einen **Admin-Benutzer** für die API anzulegen, folgen Sie diesen Schritten:

1. **Öffnen der Registrierungsseite**

   Rufen Sie die folgende URL im Browser auf: `http://hostname:5001/Subscribers/Login`. Der Hostname und das Port müssen an die jeweilige Konfiguration angepasst werden.

   .. image:: img/create_admin_1.png

2. **Registrierung starten**

   Klicken Sie auf **"Register as new subscriber"**.

3. **Formular ausfüllen**

   Geben Sie die erforderlichen Informationen im Registrierungsformular ein.  

   .. image:: img/create_admin_2.png  

   - Das Passwort muss mindestens **12 Zeichen** lang sein (``password-min-length``, siehe :ref:`api-config-security-subscriber-login`).

   .. danger::

     **Achten Sie auf ein starkes Passwort!** Die Mindestlänge ist eine technische Vorgabe, aber basierend auf den vorherigen Sicherheitshinweisen sollten Sie ein möglichst sicheres Passwort wählen.  

   .. important::

     Der Benutzername **muss** mit den Standard-Einstellungen zwingend ``admin`` sein. Die *WebGIS API* verwendet intern diesen **festgelegten Namen**, um den Benutzer der **Admin-Rolle** zuzuweisen. Ohne diesen Namen erhält der Benutzer keine Administratorrechte.

     Welche Benutzername die Administratorenrolle zugeordnet bekommen, wird in der Konfigurationsdatei der Api ``_config/api.config`` festgelegt
     
     .. code:: xml

        <?xml version="1.0" encoding="utf-8" ?>
        <configuration>
          <appSettings>
            ...
            <add key="subscriber-admins" value="admin" />
            ...
          </appSettings>
        <configuration>

Selbstregistrierung für Subscriber deaktivieren
===============================================

Sobald alle notwendigen Benutzerkonten angelegt wurden, sollte die **Selbstregistrierung für Subscriber** deaktiviert werden. Andernfalls könnten sich beliebige Nutzer eigenständig einen Account erstellen, was in den meisten Fällen nicht erwünscht ist.  

Nach der Deaktivierung können neue Benutzerkonten nur noch manuell über das **Admin-Konto** angelegt werden.

Die Selbstregistrierung wird deaktiviert, indem in der Konfigurationsdatei der API (``_config/api.config``) der Wert für ``allow-register-new-subscribers`` auf ``false`` gesetzt wird:

.. code-block:: xml

   <?xml version="1.0" encoding="utf-8" ?>
   <configuration>
      <appSettings>
         ...
         <add key="allow-register-new-subscribers" value="false" /> 
         ...
      </appSettings>
   </configuration>

Sobald diese Einstellung vorgenommen wurde, ist die **Selbstregistrierung für Subscriber deaktiviert**.

.. _hardening-subscriber-mfa:

Zwei-Faktor-Authentifizierung für Subscriber
============================================

.. versionadded:: 8.26.4502

Ist die Subscriber-Anmeldung (``/Subscribers/Login``) aus dem Internet erreichbar, sollten zumindest die Administratoren eine **Zwei-Faktor-Authentifizierung** verwenden.
Jeder Subscriber kann diese nach der Anmeldung auf der Seite **Konto** mit einer Authenticator-App einrichten.

Verpflichtend wird sie über den Schlüssel ``mfa-required`` in der *Section* ``security`` der ``api.config`` (``admins`` oder ``all``):

.. code-block:: xml

   <section name="security">
      <add key="mfa-required" value="admins" />
   </section>

Bei einer SQL-Datenbank für die Subscriber muss vorher die **Setup**-Seite der API ausgeführt werden.
Details und weitere Einstellungen (Passwortregeln, Schutz vor Brute-Force-Angriffen) siehe :ref:`api-config-security-subscriber-login`.

.. tip::

   Für Installationen im Internet ist eine Anmeldung über einen Identity Provider (OpenID Connect) weiterhin die empfohlene Variante.

Anmeldemöglichkeiten in öffentlich zugänglichen Instanzen deaktivieren
======================================================================

Um zu verhindern, dass sich Benutzer in einer **öffentlichen Installation** von WebGIS anmelden können, muss die Anmeldung sowohl im **Portal** als auch in der **API** deaktiviert werden.

.. tip::

  Diese Einstellung ist besonders dann sinnvoll, wenn eine Konfiguration von **internen Installationen** auf eine **öffentlich zugängliche Instanz** übertragen wird, da sichergestellt werden muss, dass sich **keine externen Benutzer anmelden können**.

Die Anmeldung wird deaktiviert, indem in den Konfigurationsdateien der API (``_config/api.config``) und des Portals (``_config/portal.config``) der Wert für ``allow-subscriber-login`` auf ``false`` gesetzt wird:

API-Konfigurationsdatei (``_config/api.config``)
------------------------------------------------

.. image:: img/disable_api_login.png

.. code-block:: xml

   <?xml version="1.0" encoding="utf-8" ?>
   <configuration>
      <appSettings>
         ...
         <add key="allow-subscriber-login" value="false" />
         ...
      </appSettings>
   </configuration>

Portal-Konfigurationsdatei (``_config/portal.config``)
------------------------------------------------------

.. image:: img/disable_portal_login.png

.. code-block:: xml

   <?xml version="1.0" encoding="utf-8" ?>
   <configuration>
      <appSettings>
         ...
         <add key="allow-subscriber-login" value="false" />
         ...
      </appSettings>
   </configuration>

Sobald diese Einstellung in beiden Konfigurationsdateien vorgenommen wurde, ist die **Anmeldung für Benutzer in der öffentlichen Instanz deaktiviert**.

.. _hardening-rotation-keys:

Rotierende Sicherheitsschlüssel
===============================

.. versionadded:: 8.26.4904

WebGIS verschlüsselt und signiert Werte, die auch am Client sichtbar sind (z. B. Cookies, Tokens), mit dem Standardschlüssel aus der
Datei ``keys.config`` im Verzeichnis ``webgis-repository/security/keys`` (bzw. ``shared-crypto-keys-path``).
Dieser Schlüssel wird nicht geändert, weil damit auch **dauerhaft gespeicherte** Werte erstellt werden (z. B. Signaturen in gespeicherten Karten).

Optional kann im selben Verzeichnis eine Datei ``keys.rotation.config`` abgelegt werden. Diese enthält Schlüssel, die regelmäßig
ausgetauscht werden können. Sie werden für alle **kurzlebigen** Werte verwendet, z. B. Anmelde-Cookies, Access-Tokens (JWT) und
verschlüsselte Parameter. Dauerhaft gespeicherte Werte (Service-Verbindungen, Bilder in Portal-Inhalten, Signaturen von
Darstellungsfiltern und dynamischen Inhalten) verwenden weiterhin den Standardschlüssel.

Jeder Schlüssel in ``keys.rotation.config`` hat einen von zwei Zuständen:

- ``accepted``: Werte, die mit diesem Schlüssel verschlüsselt wurden, werden akzeptiert. Neue Werte werden damit nicht verschlüsselt.
- ``active``: Neue Werte werden mit diesem Schlüssel verschlüsselt. Es gibt höchstens einen aktiven Schlüssel.

Das Verhalten hängt vom Inhalt der Datei ab:

- **Keine Datei:** Alles funktioniert wie bisher mit dem Standardschlüssel.
- **Nur Schlüssel mit Status** ``accepted``: Verschlüsselt wird weiterhin mit dem Standardschlüssel. Werte, die mit den Schlüsseln
  aus der Datei verschlüsselt wurden, werden zusätzlich akzeptiert. Dieser Zustand dient zum Verteilen neuer Schlüssel ohne Unterbrechung.
- **Ein Schlüssel mit Status** ``active``: Kurzlebige Werte werden nur mehr mit den Schlüsseln aus der Datei verschlüsselt und geprüft.
  Der Standardschlüssel wird dafür **nicht** mehr akzeptiert. Bestehende Anmelde-Cookies werden ungültig, Benutzer müssen sich neu anmelden.

.. important::

   Alle Instanzen, die Daten austauschen (API, Portal, CMS und weitere Instanzen derselben Organisation, z. B. für einen CMS-Upload),
   müssen dieselbe ``keys.rotation.config`` verwenden. Ist die Datei ungültig, startet die Anwendung nicht.

.. note::

   Die rotierenden Schlüssel schützen kurzlebige Werte. Wird der Standardschlüssel aus ``keys.config`` bekannt, sind dauerhaft gespeicherte
   Werte weiterhin betroffen. Die ``keys.config`` muss daher weiterhin geschützt werden.

Schlüssel mit webgis.deploy verwalten
-------------------------------------

Die Datei wird mit ``webgis.deploy`` im Verzeichnis ``_deploy_repository`` erzeugt und bearbeitet. Sie ist nicht für das manuelle Bearbeiten gedacht.
Bei jedem Deployment wird sie (wie die ``keys.config``) in das Verzeichnis ``security/keys`` des Profils kopiert.

.. code-block:: text

   --keys-rotation-create [--active] [--force]  Neue Datei mit einem Schlüssel (accepted oder active) anlegen
                                                --force ersetzt alle bestehenden Schlüssel (Notfall)
   --keys-rotation-add                          Neuen Schlüssel mit Status accepted hinzufügen
   --keys-rotation-activate <id>                Schlüssel aktiv setzen (alle anderen werden accepted)
   --keys-rotation-remove <id>                  Schlüssel entfernen (nicht möglich für den aktiven Schlüssel)
   --keys-rotation-list                         Ids, Status und Erstellungsdatum der Schlüssel anzeigen
   --keys-rotation-copy                         Datei nach --target kopieren
   --target <path>                              Datei zusätzlich in dieses Schlüssel-Verzeichnis kopieren

Beispiel:

.. code-block:: text

   webgis.deploy --keys-rotation-add --target \\server\webgis-repository\security\keys

Schlüssel ohne Neustart neu laden
---------------------------------

Die Schlüssel werden beim Start der Anwendung gelesen. Ohne Neustart können sie über folgende Endpunkte neu geladen werden:

- API: ``https://my-webgis-api/cache/reloadkeys``
- Portal: ``https://my-webgis-portal/cache/reloadkeys`` (mit ``?reloadApi=true`` werden zuerst die Schlüssel der API neu geladen)
- CMS: ``https://my-webgis-cms/admin/reloadkeys`` (Anmeldung am CMS erforderlich)

Die Endpunkte von API und Portal sind nur mit den Zugangsdaten aus der Section ``security`` erreichbar
(``secure-endpoint-url-password`` bzw. Basic Authentication, siehe :ref:`annex-security-endpoints`). Sind keine Zugangsdaten konfiguriert,
ist der Endpunkt gesperrt. Werden mehrere Instanzen über eine Message Queue betrieben, laden auch die anderen Instanzen die Schlüssel neu.

Die Antwort enthält einen Hash der geladenen Schlüssel (``rk_hash``). Dieser wird auch unter ``/instance/info`` angezeigt.
Die Info-Seite des Portals zeigt an, ob Portal und API dieselben Schlüssel verwenden.

Ablauf
------

Eine ausführliche Schritt-für-Schritt-Anleitung gibt es unter :ref:`annex-rotating-keys`.

**Einführen:**

1. ``--keys-rotation-create`` (Schlüssel mit Status ``accepted``) und auf alle Instanzen verteilen, dann neu laden oder neu starten.
2. ``--keys-rotation-activate <id>``, wieder verteilen und neu laden.

**Regelmäßig rotieren** (in der Verantwortung der Administratoren):

1. ``--keys-rotation-add``, verteilen und neu laden.
2. ``--keys-rotation-activate <id>`` mit dem neuen Schlüssel, verteilen und neu laden.
3. Nach einer Übergangszeit (z. B. einer Woche) den alten Schlüssel mit ``--keys-rotation-remove <id>`` entfernen, verteilen und neu laden.
   Benutzer, deren Cookies noch mit dem alten Schlüssel verschlüsselt sind, müssen sich neu anmelden.

**Notfall** (ein Schlüssel ist bekannt geworden):

1. ``--keys-rotation-create --active --force`` ersetzt alle Schlüssel durch einen neuen, aktiven Schlüssel.
2. Sofort auf alle Instanzen verteilen und neu laden. Alle Benutzer müssen sich neu anmelden.
