.. _css-portal-examples:

``portal.css`` – Beispiele für die Portalseite
===============================================

.. versionadded:: 8.26.4901

Die Portalseite (z. B. ``https://.../portal/<portal-id>``) wird oft als Landing Page für die
Kartenanwendungen verwendet. Über die ``portal.css`` der jeweiligen Portalseite (siehe :doc:`portal-css`)
kann ihr Aussehen angepasst werden, ohne die Seite selbst zu verändern.

Damit diese Anpassungen auch nach Updates funktionieren, stellt die Portalseite **stabile CSS-Hooks**
zur Verfügung. Eigene Snippets sollten ausschließlich diese Hooks verwenden.

.. note::

    Die ``portal.css`` einer Portalseite wird auch im MapBuilder, AppBuilder und im Kartenviewer
    geladen. Alle Snippets sollten deshalb immer mit ``body.webportal-view-home`` beginnen, damit
    sie nur auf der Portalseite greifen.

.. _css-portal-hooks:

Stabile CSS-Hooks
-----------------

**Klassen am** ``<body>`` **Element:**

.. list-table::
   :widths: 35 65
   :header-rows: 1

   * - Klasse
     - Bedeutung
   * - ``webportal-view-home``
     - Gesetzt, wenn die Portalseite (Kartenübersicht) angezeigt wird.
   * - ``webportal-user-anonymous``
     - Der Benutzer ist nicht angemeldet.
   * - ``webportal-user-map-author``
     - Der Benutzer ist Karten-Autor (sieht MapBuilder/AppBuilder in der Sidebar).
   * - ``webportal-user-content-author``
     - Der Benutzer ist Inhalts-Autor.
   * - ``webportal-user-owner``
     - Der Benutzer ist Besitzer der Portalseite.

**CSS-Variablen:**

.. list-table::
   :widths: 35 15 50
   :header-rows: 1

   * - Variable
     - Standard
     - Bedeutung
   * - ``--webportal-header-height``
     - ``57px`` (mobil ``50px``)
     - Höhe der Kopfzeile (Topbar). Sidebar und Inhalt werden automatisch darunter positioniert.
   * - ``--webportal-footer-height``
     - ``37px``
     - Höhe der Fußzeile.
   * - ``--webportal-sidebar-width``
     - ``250px``
     - Breite der aufgeklappten Sidebar.
   * - ``--webportal-sidebar-collapsed-width``
     - ``42px``
     - Breite der zugeklappten Sidebar.
   * - ``--webportal-banner-image``
     - (nicht gesetzt)
     - ``url(...)`` des Banner-Bildes, wenn für die Portalseite ein Banner hochgeladen wurde
       (siehe :ref:`css-portal-example-banner`).

**Weitere Selektoren:**

* ``.webportal-layout-header`` – Kopfzeile (Topbar)
* ``.webportal-layout-header .navbar-brand`` – Titel der Portalseite in der Kopfzeile
* ``.webportal-layout-sidebar`` – Sidebar
* ``.page-content-frame .heading`` – Überschriftenbereich über der Kartenliste
* ``.webportal-heading-text`` – Text der Überschrift (Standard: *Karten*)

Sidebar ausblenden
------------------

Die Sidebar wird für alle Benutzer ausgeblendet, die keine Karten-Autoren sind. Karten-Autoren
behalten die Links zu MapBuilder und AppBuilder.

.. code-block:: css

    body.webportal-view-home:not(.webportal-user-map-author) {
        --webportal-sidebar-width: 0px;
        --webportal-sidebar-collapsed-width: 0px;
    }

    body.webportal-view-home:not(.webportal-user-map-author) .webportal-layout-sidebar {
        display: none;
    }

.. note::

    In der Sidebar befinden sich auch *Meine Projekte* und *Abmelden*. Diese sind dann für die
    betroffenen Benutzer nicht mehr erreichbar. Die Kartenkategorien bleiben im Hauptbereich
    verfügbar.

Kopfzeile (Topbar) ausblenden
-----------------------------

.. code-block:: css

    body.webportal-view-home {
        --webportal-header-height: 0px;
    }

    body.webportal-view-home .webportal-layout-header {
        display: none;
    }

Soll die Kopfzeile für Karten-Autoren (z. B. wegen der Branch-Auswahl) sichtbar bleiben, kann
``body.webportal-view-home`` wie im Sidebar-Beispiel durch
``body.webportal-view-home:not(.webportal-user-map-author)`` ersetzt werden.

.. _css-portal-example-banner:

Banner statt Kopfzeile
----------------------

Zuerst wird für die Portalseite ein Banner-Bild hochgeladen: in der Subscriber-Verwaltung der
WebGIS API unter *Portal Pages* die Portalseite bearbeiten und unter *Banner-Image* ein Bild
(``jpg``/``jfif``, ``png``, ``gif`` oder ``webp``, max. 2 MB) auswählen. Über die Option
*Remove current banner* kann das Bild wieder entfernt werden.

Das hochgeladene Bild steht danach als Variable ``--webportal-banner-image`` zur Verfügung und kann
als Hintergrund der Kopfzeile verwendet werden:

.. code-block:: css

    body.webportal-view-home {
        --webportal-header-height: 120px;
    }

    body.webportal-view-home .webportal-layout-header {
        background-image: var(--webportal-banner-image);
        background-size: cover;
        background-position: center;
        background-repeat: no-repeat;
    }

    @media (max-width: 768px) {
        body.webportal-view-home {
            --webportal-header-height: 80px;
        }
    }

Optional kann zusätzlich der Titel der Portalseite in der Kopfzeile ausgeblendet werden:

.. code-block:: css

    body.webportal-view-home .webportal-layout-header .navbar-brand {
        visibility: hidden;
    }

Überschrift „Karten“ ausblenden oder ändern
-------------------------------------------

Ausblenden:

.. code-block:: css

    body.webportal-view-home .page-content-frame .heading {
        display: none;
    }

Der Text der Überschrift wird nicht über CSS geändert, sondern in der Subscriber-Verwaltung der
WebGIS API unter *Portal Pages* über das Feld *Heading* der Portalseite. Bleibt das Feld leer, wird
*Karten* angezeigt.
