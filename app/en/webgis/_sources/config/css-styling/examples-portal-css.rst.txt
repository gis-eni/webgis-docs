.. _css-portal-examples:

``portal.css`` – Examples for the Portal Page
==============================================

.. versionadded:: 8.26.4901

The portal page (e.g. ``https://.../portal/<portal-id>``) is often used as the landing page for the
map applications. Its appearance can be customized via the ``portal.css`` of the respective portal
page (see :doc:`portal-css`) without changing the page itself.

To keep these customizations working after updates, the portal page provides **stable CSS hooks**.
Custom snippets should only use these hooks.

.. note::

    The ``portal.css`` of a portal page is also loaded in the MapBuilder, AppBuilder and the map
    viewer. All snippets should therefore always start with ``body.webportal-view-home`` so that
    they only apply to the portal page.

.. _css-portal-hooks:

Stable CSS Hooks
----------------

**Classes on the** ``<body>`` **element:**

.. list-table::
   :widths: 35 65
   :header-rows: 1

   * - Class
     - Meaning
   * - ``webportal-view-home``
     - Set when the portal page (map overview) is displayed.
   * - ``webportal-user-anonymous``
     - The user is not logged in.
   * - ``webportal-user-map-author``
     - The user is a map author (sees MapBuilder/AppBuilder in the sidebar).
   * - ``webportal-user-content-author``
     - The user is a content author.
   * - ``webportal-user-owner``
     - The user is the owner of the portal page.

**CSS variables:**

.. list-table::
   :widths: 35 15 50
   :header-rows: 1

   * - Variable
     - Default
     - Meaning
   * - ``--webportal-header-height``
     - ``57px`` (mobile ``50px``)
     - Height of the header (top bar). Sidebar and content are positioned below it automatically.
   * - ``--webportal-footer-height``
     - ``37px``
     - Height of the footer.
   * - ``--webportal-sidebar-width``
     - ``250px``
     - Width of the expanded sidebar.
   * - ``--webportal-sidebar-collapsed-width``
     - ``42px``
     - Width of the collapsed sidebar.
   * - ``--webportal-banner-image``
     - (not set)
     - ``url(...)`` of the banner image, if a banner was uploaded for the portal page
       (see :ref:`css-portal-example-banner`).

**Further selectors:**

* ``.webportal-layout-header`` – header (top bar)
* ``.webportal-layout-header .navbar-brand`` – title of the portal page in the header
* ``.webportal-layout-sidebar`` – sidebar
* ``.page-content-frame .heading`` – heading area above the map list
* ``.webportal-heading-text`` – text of the heading (default: *Karten*)

Hide the Sidebar
----------------

The sidebar is hidden for all users who are not map authors. Map authors keep the links to
MapBuilder and AppBuilder.

.. code-block:: css

    body.webportal-view-home:not(.webportal-user-map-author) {
        --webportal-sidebar-width: 0px;
        --webportal-sidebar-collapsed-width: 0px;
    }

    body.webportal-view-home:not(.webportal-user-map-author) .webportal-layout-sidebar {
        display: none;
    }

.. note::

    The sidebar also contains *Meine Projekte* (my projects) and *Abmelden* (log out). These are
    then no longer accessible for the affected users. The map categories remain available in the
    main area.

Hide the Header (Top Bar)
-------------------------

.. code-block:: css

    body.webportal-view-home {
        --webportal-header-height: 0px;
    }

    body.webportal-view-home .webportal-layout-header {
        display: none;
    }

If the header should remain visible for map authors (e.g. because of the branch selection),
replace ``body.webportal-view-home`` with ``body.webportal-view-home:not(.webportal-user-map-author)``
as in the sidebar example.

.. _css-portal-example-banner:

Banner Instead of Header
------------------------

First, upload a banner image for the portal page: in the subscriber administration of the
WebGIS API, edit the portal page under *Portal Pages* and select an image under *Banner-Image*
(``jpg``/``jfif``, ``png``, ``gif`` or ``webp``, max. 2 MB). The image can be removed again with the
option *Remove current banner*.

The uploaded image is then available as the variable ``--webportal-banner-image`` and can be used
as the background of the header:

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

Optionally, the title of the portal page in the header can also be hidden:

.. code-block:: css

    body.webportal-view-home .webportal-layout-header .navbar-brand {
        visibility: hidden;
    }

Hide or Change the Heading "Karten"
-----------------------------------

Hide:

.. code-block:: css

    body.webportal-view-home .page-content-frame .heading {
        display: none;
    }

The text of the heading is not changed via CSS but in the subscriber administration of the
WebGIS API under *Portal Pages* via the *Heading* field of the portal page. If the field is left
empty, *Karten* is displayed.
