=====================
Portal Configuration
=====================

File ``_config/portal.config``
===============================

The installation of the portal is optional. If WebGIS is used only as an API for HTML/JavaScript clients, it can be omitted.
In that case, map applications can still be created, but without additional tools.
Without the portal installation, there is also no **MapBuilder** available.

This file is created with ``default values`` when the API starts for the first time if it does not already exist.
This section explains how to adapt the file to your own requirements for productive use.

The file is, like ``api.config``, an XML file that contains various ``key-value pairs``.

.. code-block:: xml

   <?xml version="1.0" encoding="utf-8"?>
   <configuration>
     <appSettings>
       <!-- Shared Crypto Keys -->
       <add key="shared-crypto-keys-path" value="C:\apps\webgis/test/webgis-repository/security/keys" />

       <!-- General -->
       <add key="company" value="my-company" />
       <add key="portal-name" value="webGIS Portal" />
       <add key="portal-name-url" value="http://www.e-steiermark.com" />

       <!-- Security -->
       <!-- windows, token, clientid, forms, anonym (url) -->
       <add key="security" value="anonym" />
       <!-- allowed methods separated by commas, no spaces !! -->
       <add key="security_allowed_methods" value="anonym" />

       <!-- For generating selection lists (when Windows Auth is used) -->
       <add key="portal-windows-authentication-ldap-directory" value="LDAP://my-domain" />
       <add key="portal-windows-authentication-ldap-format" value="my-domain\{0}" />

       <add key="use-local-url-scheme" value="true" />
       <add key="allow-subscriber-user-access-page-settings" value="true" />

       <!-- Advanced Security -->
       <!-- default: true; if false, login is no longer possible (security: no configuration in internet) -->
       <add key="allow-subscriber-login" value="true" />
       <!-- Allowed origins (CORS) for the HMAC endpoint, comma separated -->
       <add key="add-cors-origins-for-hmac" value="https://localhost,https://example.com" />

       <!-- URL to the portal as seen by the user -->
       <add key="api" value="http://localhost:5001" />
       <!-- URL to the portal as seen from the server -->
       <add key="api-internal-url" value="http://localhost:5001" />
       <add key="portal-url" value="http://localhost:5002" />

       <add key="portal-custom-content-rootpath"
         value="C:\apps\webgis/test/webgis-repository/portal-page-content" />
       <!-- EPSG code primarily used and used for distance calculations -->
       <add key="map-calc-crs" value="3857" />
       <!-- Progressive Web App true/false, currently not used -->
       <add key="register-serviceworker" value="false" />

       <!-- Cache -->
       <add key="cache-provider" value="fs" />
       <!-- Same connection string as in api.config -->
       <add key="cache-connectionstring" value="C:\apps\webgis/test/webgis-repository/db/cache" />

       <!-- Cache Aside -->
       <!-- optional: empty, redis, inapp -->
       <add key="cache-aside-provider" value="inapp" />
       <!-- 3600 seconds caching -->
       <add key="cache-aside-connectionstring" value="3600" />

       <!-- Subscriber Database -->
       <!-- same connection string as in api.config -->
       <add key="subscriber-db-connectionstring"
         value="fs:C:\apps\webgis/test/webgis-repository/db/subscriber" />

       <!-- Allow custom layouts -->
       <add key="query-custom-map-layout" value="true" />
     </appSettings>
   </configuration>

Section ``General``
===================

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``company``
     - Unique identifier for the portal operator's company (for example ``e``, ``kagis``, ``sagis``). It is used for styling. Style sheet files that are not overwritten during updates can be stored in a subdirectory with this prefix.
   * - ``portal-name``
     - Text shown in the title bar of all portal pages (default: *WebGIS Portal*).
   * - ``portal-name-url``
     - URL of the portal operator's website. Opened when the user clicks the title bar text.

.. _portal-config-security:

Section ``Security``
====================

.. seealso::

   Annex :ref:`annex-security`: overview, risk levels and recommendations for all security-relevant keys.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``security``
     - Defines the authentication method for portal sign-in. Possible values are ``windows`` and ``anonym``. In customer-specific installations, ``pvp``, ``pvp2``, and ``token`` are also available.
   * - ``security_allowed_methods``
     - Allows login with a different method than the one defined in ``security``. The desired login mode can be passed as a URL parameter (for example ``&security=anonym``). The methods listed here must be separated by commas. If only one method is allowed, it must match the value in ``security``.
   * - ``allow-subscriber-user-access-page-settings``
     - Determines whether authorized subscribers may edit content on portal pages. In closed systems, this can be set to ``false``.
   * - ``use-local-url-scheme``
     - ``true`` / ``false``

       In local or offline environments, this value can be set to ``true``. In that case, key exchange takes place over an unencrypted HTTP connection **without SSL**. For a public portal, this value should be ``false`` so that an encrypted **HTTPS** connection is ensured.

       .. danger::

          This value should only be set to ``true`` in local or offline environments, for example for test purposes. Even for intranet applications, encrypted SSL connections are recommended today.

   * - ``auth-cookie-generation``
     - Default: empty. Any text that is written into every login cookie of the portal. If the value is changed (e.g. ``2``), all existing logins become invalid and all users have to sign in again (e.g. after a security incident). With several portal instances, the value must be the same everywhere. See :ref:`annex-security-sessions`.

       .. versionadded:: 8.26.5001
   * - ``cookie-secure``
     - ``auto`` (default): The login cookie of the portal gets the *Secure* flag only for HTTPS requests; installations over ``http://localhost`` or without TLS keep working. ``always``: always (use only with HTTPS), ``never``: never. The cookie is always set with *HttpOnly* and *SameSite=Lax*. Behind a TLS-terminating reverse proxy the ``X-Forwarded-*`` headers must be forwarded correctly so that ``auto`` detects HTTPS.

       .. versionadded:: 8.26.4601
   * - ``allowed-redirect-hosts``
     - Comma-separated list of hosts a redirect after login (``/hmac?redirect=...``, e.g. for DataLinq pages when OpenID Connect or Azure AD is used) may point to. Example: ``reports.example.com,*.example.com``

       The host of the portal url and the api url are always allowed. Only ``http`` and ``https`` targets are permitted. Targets that are not allowed are not signed and the redirect is discarded. A leading ``*.`` also allows all subdomains. Only **your own** hosts should be entered. See :ref:`annex-security-redirects`.

       .. versionadded:: 8.26.4601
   * - `encode-app-template-query-parameters`
     - Default: `true`. Values passed to a portal app via `?parameters=key=value|...` are encoded for JavaScript strings. Placeholders used outside of a string in the template (e.g. `{{title}}`) and values starting with `javascript:`, `vbscript:` or `data:` are not replaced. With `false` the values are inserted unchanged as before (unsafe, cross-site scripting). Parameters stored with the app are not affected.

       .. versionadded:: 8.26.4904
   * - ``instance-profile``
     - ``internet`` or ``intranet``. States how the portal is operated. The :ref:`security report <annex-security-report>` of the API then only shows the rating for this profile for the portal. Without an entry both ratings are shown.

       .. versionadded:: 8.26.4901
   * - ``hmac-key-lifetime-minutes``
     - .. _portal-config-hmac-key-lifetime:

       Lifetime (minutes) of the HMAC keys the portal creates for logged-in users. ``0`` (default) = cache default (7 days).
       For anonymous users the key remains valid indefinitely. The other HMAC settings (minimum version, time window) are set in the
       ``api.config``, see :ref:`api-config-security-hmac`.

       .. versionadded:: 8.26.4904

In addition, optional credentials for secured endpoints can be defined here, for example for clearing the (user) cache.
These endpoints should be protected with a password to prevent unauthorized access.
The following keys enable the configuration of these credentials:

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
   Server certificates of outbound HTTPS connections are now validated by default. For internal services with self-signed certificates,
   the internal CA should be installed in the certificate store of the server. Only if this is not possible, the validation can be turned off by
   setting ``allow-untrusted-server-certificates`` to ``true`` (security risk: man-in-the-middle). For details see :ref:`api-config-security-untrusted-certificates`.

Section ``Selection lists``
===========================

When Windows Authentication is used, configuration values for the **LDAP directory** can be defined here.
These values are used, for example, when assigning subscriber permissions to a portal page.
The possible options are then provided in **selection lists**.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Attribute
     - Description
   * - ``portal-windows-authentication-ldap-directory``
     - Specifies the **LDAP directory** used for authentication.
       Example: ``LDAP://domain.at``
   * - ``portal-windows-authentication-ldap-format``
     - Defines the **login format** in the LDAP directory.
       Example: ``domain\{0}``

.. _portal-config-cache:

Section ``Cache database``
==========================

This database stores the **sessions**. It must contain the ``webgis_cache`` table (see above).
If the **Portal application** is used as well, both the **API** and the **Portal** must use the same session cache.

The values must match those in ``api.config``:

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Attribute
     - Description
   * - ``cache-provider``
     - Defines the cache location.

       Possible values:

       - ``db``: for a database
       - ``fs``: for the file system

       The logins (sessions) of the portal are stored in the cache as well. Without ``cache-provider``, signing in to the portal is not possible (warning in the log file at startup).

       .. versionchanged:: 8.26.5001
          Portal sessions are stored in the cache.
   * - ``cache-connectionstring``
     - Connection string for the database or path in the file system.

Section ``Cache Aside`` (optional)
==================================

The values entered here must match those in ``api.config``.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``cache-aside-provider``
     - Determines the **cache mechanism** used for the **cache-aside** approach.

       Possible values: ``redis``, ``inapp``, or empty (no cache aside).
   * - ``cache-aside-connectionstring``
     - Defines the connection settings for the cache provider.

       Example: ``localhost:6379`` for Redis or a time value in seconds for in-app caching (for example ``3600``)

.. _portal-config-subscriber-db:

Section ``Subscriber database``
===============================

The values entered here must match those in ``api.config``.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``subscriber-db-connectionstring``
     - Connection string to the previously configured database or path to the corresponding directory in the file system.

Section ``Urls``
================

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``api``
     - URL of the API as visible to the user.
   * - ``api-internal-url``
     - Internal URL used by the portal to communicate with the API, for example for accessing the storage. If both applications are installed on the same server, a local address can be used, for example ``http://localhost/webgis-api``. By default, this can be the same value as ``api``.
   * - ``portal-url``
     - URL of the portal, as visible to the user. This is used, for example, to generate links for sharing maps.

.. _portal-config-advanced-security:

Section ``Advanced Security``
=============================

.. seealso::

   Annex :ref:`annex-security-cors` and :ref:`annex-cors` as well as :ref:`annex-security-keys`.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``allow-subscriber-login``
     - Controls whether subscribers can log in to this instance. A detailed description of this key is available in ``api.config`` under the ``Subscriber Registration`` section.

       Since version 8.26.5001: With ``false``, the administrator login (``/auth/loginAsAdmin``) is blocked as well. The login cookie of the portal is only used if an authentication method needs it (:ref:`Details <annex-security-cookies-required>`).
   * - ``query-custom-map-layout``
     - Allows the use of custom layouts in the map viewer depending on screen size. This key defines whether custom layouts are allowed (``true``) or prohibited (``false``).
   * - ``add-cors-origins-for-hmac``
     - Comma-separated list of origins (servers) from which the portal's ``hmac`` endpoint (``https://webgisserver.com/portal/hmac``) may be called by a browser (CORS policy). Example: ``https://localhost,https://example.com``

       This endpoint is used to fetch credentials (keys) for accessing the API on behalf of the currently logged-in user. This must not be possible from arbitrary pages: a malicious page could otherwise call the ``hmac`` request in the background and retrieve keys for the visitor. Therefore, all third-party sites that embed a WebGIS API application must be listed here. Specify scheme and, if necessary, port, without a path (e.g. ``https://example.com``). Pages hosted on the same server as the portal are not affected.

       The value ``~`` is a wildcard and allows **all** sites.

       A detailed explanation with an example can be found in the appendix: :ref:`annex-cors`.

       .. danger::
          The wildcard ``~`` should only be used in exceptional cases for testing and never in a production environment, since it allows any website to request credentials for logged-in users.

   * - ``add-cors-origins-for-default``
     - Comma-separated list of additional origins (servers) that may call the portal (all pages except ``hmac``) from the browser **with login (cookies)**. Example: ``https://example.com``

       The portal url and the API url are always allowed and do not have to be listed. Calls from origins that are not listed are blocked by the browser. Normally no entry is necessary here. Specify scheme and, if necessary, port, without a path (e.g. ``https://example.com``). The ``hmac`` endpoint is controlled by ``add-cors-origins-for-hmac``.

       The value ``~`` is a wildcard and allows **all** sites. In this case a warning is written to the log file when the application starts.

       Previously, every requesting origin (including login) was allowed for these calls. Sites on foreign servers must now be listed here.

       .. danger::
          The wildcard ``~`` should only be used in exceptional cases for testing and never in a production environment.
   * - ``cors-default-allow-any-origin-without-credentials``
     - Default: ``false``. If ``true``, origins not listed in ``add-cors-origins-for-default`` may also read responses of the portal, but **without** login (cookies). Only necessary if foreign sites retrieve public portal pages without login.

Section ``Logging``
===================

.. code-block:: xml

   <!-- only for debugging, never in production -->
   <add key="trace" value="true" />
   <add key="tracePath" value="C:\apps\webgis\local\webgis-repository\logs" />

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Attribute
     - Description
   * - ``trace``
     - Enables logging for debugging purposes. When enabled, a ``trace.log`` file is created in the specified directory. The log can contain information about a user's login parameters, for example.

       .. danger::

          This function should only be used for debugging and never activated in a production environment.

   * - ``tracePath``
     - Defines the directory where the ``trace.log`` file is stored.