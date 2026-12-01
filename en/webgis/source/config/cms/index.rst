=====================================
Configuration of the CMS application
=====================================

File ``_config/cms.config``
============================

The CMS application is configured via the file ``webgis-cms/_config/cms.config``.

This is a JSON file (**JavaScript Object Notation**), a structured data format that is independent of JavaScript. When editing the file, make sure that it remains valid JSON. In particular, no comments may be inserted, and keys must be written as strings in quotation marks.

.. note:: Note on JSON syntax

    - Attributes and values are separated by ``:``, e.g.: ``"force-https": false``
    - Objects (with multiple attributes) are placed in curly braces: ``{ … }``
    - Arrays are marked with square brackets: ``[ … ]``. The individual values are separated by commas.
    - An array can list objects (e.g. ``cms-items``): ``[ { "object1": ... }, { "object2": ... } ]``
    - An array can list individual values (strings, numbers) (e.g. ``http-get``): ``[ "url1", "url2" ]``
    - A backslash ``\`` is a special character in a string in JSON. To actually specify a backslash, a double ``\\`` must be used (e.g. in paths). Otherwise the configuration file is no longer valid JSON!

The template has the following format:

.. code-block:: json

    {
      "shared-crypto-keys-path": "C:\\apps\\webgis/local/webgis-repository/security/keys",
      "company": "",
      "force-https": false,
      "services-default-url-scheme": "http://",
      "webgis-portal-instance": "http://localhost:5002",
      "cms-display-url": "https://myserver.com/cms",
      "cms-items": [
        {
          "id": "webgis-release-default",
          "name": "WebGIS Release Default",
          "path": "C:\\apps\\webgis/local/webgis-repository/cms/param/webgis-release-default",
          "scheme": "webgis",
          "deployments": [
            {
              "name": "default",
              "target": "C:\\apps\\webgis/local/webgis-repository/cms/publish/cms-default.xml",
              "replacement-file": "",
              "postEvents": {
                "commands": [],
                "http-get": ["http://localhost:5001/cache/clear"]
              }
            }
          ]
        },
        {
          "id": "webgis-custom",
          "name": "WebGIS Custom",
          "path": "C:\\apps\\webgis/local/webgis-repository/cms/param/webgis-custom",
          "scheme": "webgis",
          "deployments": [
            {
              "name": "default",
              "target": "C:\\apps\\webgis/local/webgis-repository/cms/publish/cms-custom.xml",
              "replacement-file": "",
              "postEvents": {
                "commands": [],
                "http-get": ["http://localhost:5001/cache/clear"]
              }
            }
          ]
        }
      ]
    }

Below is an overview of the most important configuration parameters.

Section ``Root Element``
--------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``webgis-portal-instance``
     - The internal URL to the **WebGIS Portal**. This parameter is required when CMS nodes should be authorized. Via this URL, the CMS application retrieves the available **users and groups** (e.g. **AD users/groups**). Since this query happens directly server-to-server, an **internal URL** can also be used here. If both applications are on the same server, ``http://localhost/webgis-portal`` can, for example, also be used.
   * - ``cms-display-url`` *(optional)*
     - This optional parameter is helpful if the CMS is operated behind a **reverse proxy server** and the application cannot automatically determine which URL is visible to the user. In this case, the desired **external URL** can be specified here.
   * - ``git-workspace-root`` *(optional)*
     - Default directory for the workspaces of all CMS that are versioned with Git (see :ref:`cms-config-git`). Can be overridden per CMS with ``git.workspace-root``.

       .. versionadded:: 9.26.4102
   * - ``mcp`` *(optional)*
     - Settings for the MCP endpoint for AI agents (see :ref:`cms-config-mcp`).

       .. versionadded:: 9.26.4104
   * - ``elasticsearch-endpoint`` *(obsolete)*
     - No longer used and can be removed from existing configurations. The node search in the CMS always filters locally in the loaded tree.

       .. deprecated:: 9.26.4104

With a **Web CMS**, multiple trees can be managed. An object is created in the ``cms-items`` array for each tree. The value of ``cms-items`` must be an **array** that contains individual ``cms-item`` objects.

A ``cms-item`` object has various attributes. The two highlighted values (``path``, ``target``), for example, specify:

- ``path``: where the root of the CMS tree is located.
- ``target``: where a CMS is published to.

Section ``cms-item``
----------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``id``
     - A unique ID for the CMS. It should consist only of lowercase letters and numbers (no umlauts).
   * - ``name``
     - A descriptive name for the CMS.
   * - ``path``
     - Path to the root directory of the CMS tree.
   * - ``scheme``
     - Must always be set to ``webgis``.
   * - ``secrets-password`` *(optional)*
     - If secrets are to be accessed in this CMS, a password dialog appears. The password required for access can be set here. This value can also be omitted or left empty — the dialog then still appears in the CMS, but must be confirmed without any input.
   * - ``deployments``
     - An array of deployment objects. Multiple deployments (1:n) can be created per tree. The result of a deployment is a ``cms.xml`` file that can be integrated into WebGIS.

       **Example of deployments:**

       .. code-block:: json

           [
               {
                   "deployment": "Deployment 1"
               },
               {
                   "deployment": "Deployment 2"
               }
           ]

       Multiple deployments can be helpful for generating different XML files for test, failover, training, and production systems.
   * - ``git`` *(optional)*
     - Enables versioning of this CMS with Git (see :ref:`cms-config-git`). If this section is missing, the CMS works as before.
   * - ``mcp`` *(optional)*
     - Overrides ``mcp.enabled`` of the root element for this CMS and sets ``discovery-deployment`` (see :ref:`cms-config-mcp`).

       .. versionadded:: 9.26.4104

.. _cms-config-git:

Section ``git``
---------------

.. versionadded:: 9.26.4102

The optional section ``git`` in a ``cms-item`` versions the CMS tree with Git. Working with it in the CMS is described in :ref:`cms-git`.

.. code-block:: json

    {
      "git-workspace-root": "C:\\apps\\webgis/local/webgis-repository/cms/git-workspaces",
      "cms-items": [
        {
          "id": "webgis-custom",
          "name": "WebGIS Custom",
          "path": "C:\\apps\\webgis/local/webgis-repository/cms/param/webgis-custom",
          "scheme": "webgis",
          "git": {
            "remote-url": "https://git.mycompany.com/gis/webgis-custom-cms.git",
            "username": "webgis-cms",
            "token": "%WEBGIS_CMS_GIT_TOKEN%",
            "default-branch": "main",
            "committer-name": "WebGIS CMS",
            "committer-email": "webgis-cms@mycompany.com"
          },
          "deployments": []
        }
      ]
    }

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``remote-url``
     - URL of the Git repository (HTTPS), e.g. on GitLab, Gitea, Azure DevOps or GitHub. The repository must already exist but can be empty. If it is empty, it is filled with the CMS tree from ``path`` when the first workspace is created. After that, ``path`` is no longer used.
   * - ``username``
     - User of a technical account on the Git server.
   * - ``token``
     - Access token (e.g. *personal access token*) of the technical account with read and write permissions on the repository. Environment variables in the form ``%NAME%`` are replaced, so the token does not have to be stored in plain text in the ``cms.config``.
   * - ``default-branch`` *(optional)*
     - Main branch that is published by the normal deployment and into which working branches are merged. Default: ``main``.
   * - ``workspace-root`` *(optional)*
     - Directory on the CMS server for the workspaces of the editors, the deploy clone and the snapshots for the fast deploy. Default: ``git-workspace-root`` from the root element. Below it, a folder ``{cms-id}`` is created per CMS.
   * - ``author-email-domain`` *(optional)*
     - The logged-in CMS user is recorded as the author of a commit. If the login does not provide an e-mail address, ``{user}@{author-email-domain}`` is used. Default: ``cms.local``.
   * - ``committer-name``, ``committer-email`` *(optional)*
     - Committer of all commits, e.g. the technical account. Default: the author.

Git is only active if ``remote-url`` and a directory for the workspaces (``workspace-root`` or ``git-workspace-root``) are specified. Invalid settings are logged when the CMS starts. The CMS then runs without Git.

.. danger::

    The **entire** CMS tree is versioned, including permissions and encrypted secrets. The repository must be **private** and hosted on a **trusted** Git server.

.. note::

    Git is only supported for CMS trees in the file system (``cms-items`` with ``path``).

.. _cms-config-mcp:

Section ``mcp``
---------------

.. versionadded:: 9.26.4104

The optional section ``mcp`` enables the MCP endpoint for AI agents. Its usage is described in :ref:`cms-mcp`. The section can be specified in the root element (applies to all CMS) and in individual ``cms-items`` (``enabled``, ``discovery-deployment``).

In addition, MCP must be enabled for the CMS in the file ``_config/mcp.config`` (see :ref:`cms-config-mcp-config`). It also defines which tools (read, write, deploy) are offered.

.. code-block:: json

    {
      "mcp": {
        "enabled": false,
        "token-store-path": "C:\\apps\\webgis/local/webgis-repository/cms/mcp"
      },
      "cms-items": [
        {
          "id": "webgis-custom",
          "mcp": {
            "enabled": true,
            "discovery-deployment": "Test"
          }
        }
      ]
    }

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``enabled``
     - Enables the MCP endpoint ``/{cms-id}/mcp`` and the management of access tokens. In the root element the value applies to all CMS; in a ``cms-item`` it overrides it for that CMS. Default: ``false``.
   * - ``token-store-path`` *(optional, root element only)*
     - Directory on the CMS server where the access tokens of all CMS of this installation are stored (see :ref:`cms-config-mcp-token-store`). Default: ``{git-workspace-root}/_mcp``; if no ``git-workspace-root`` is specified, ``_mcp`` in the directory of the CMS application.
   * - ``discovery-deployment`` *(optional, cms-item only)*
     - Name of the deployment whose environment is used when the CMS queries services for the agent (see :ref:`cms-config-mcp-discovery-deployment`). Default: the first deployment of the CMS.

.. note::

    The MCP endpoint only works if access to the CMS is secured (``_config/application-security.config``). Without a login, the endpoint responds with ``403``.

.. _cms-config-mcp-token-store:

Token store (``token-store-path``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The access tokens that users create in the CMS under **AI Agents (MCP)** (see :ref:`cms-mcp`) are stored in the file ``tokens.json`` in this directory. One file contains the tokens of all CMS of the installation.

- For each token, the id, CMS id, user, label, permission, creation and expiry date, last use and a **SHA-256 hash** of the token are stored. The token itself is **not** stored in plain text and cannot be recovered from the file.
- The directory must **not** be inside a CMS tree or a Git repository, so the file is never deployed or committed. Only the user the CMS runs as needs write access.
- The path must be **unique per CMS installation**. The CMS keeps the tokens in memory; if several CMS installations (e.g. behind a load balancer) share the same path, they do not notice new or revoked tokens of the other installation.
- If the file is lost, all tokens become invalid and users have to create new ones. A backup of the file is therefore not strictly necessary.

.. _cms-config-mcp-discovery-deployment:

Deployment for service queries (``discovery-deployment``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some tools query the service itself for the agent, e.g. ``get_layer_fields``, which reads the fields of a layer directly from ArcGIS Server or WFS. In the CMS, however, the service URL and credentials are often not stored in plain text but as **secret placeholders**, e.g.:

- ``{{secret-ags-server}}/rest/services/Kataster/MapServer`` as service URL, so each deployment (test, staging, production) points to the matching ArcGIS Server,
- ``{{secret-ags-user}}`` and ``{{secret-ags-password}}`` as credentials.

Secrets can have different values per deployment (environment) (see :doc:`../../apps/cms/secrets/index`). For a service query, the CMS therefore needs to know with the values of **which deployment** the placeholders are replaced. This is set by ``discovery-deployment``:

- The placeholders are replaced **on the CMS server**, as during deploy. The replaced values (server addresses, passwords, ...) are **never** passed to the agent, not even in error messages.
- If ``discovery-deployment`` is not set or unknown, the first deployment of the CMS is used.
- The agent can specify another deployment per call (parameter ``deployment``), e.g. with the prompt *"Read the fields from the production deployment"*.

**Recommendation:** specify a **test or staging deployment**. Queries of the agent then do not put load on the production services. Usually the fields are the same in all environments; differences show up at the latest when testing via a branch deploy.

Section ``deployments``
-------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``name``
     - A descriptive name for the deployment (e.g. *localhost*, *Development*, *Training*, *Test*, *Production*).
   * - ``target``
     - The path for the CMS file. The CMS creates an ``_archive`` directory in the same folder, in which existing XML files are backed up before being overwritten. If these backups are no longer needed, the folder can be deleted manually. A URL to the API can also be specified here, e.g.: ``https://localhost/api/cache/upload/{cms-name}``. ``{cms-name}`` corresponds to the CMS name as defined in ``api.config``, e.g.:

       .. code-block:: xml

           <add key="cmspath_my-cms" value="{path-to-cms.xml}" />

       Results in the URL: ``https://{webgis-api-url}/cache/upload/my-cms``

       Uploading CMS XML files has the advantage that **WebGIS CMS** does not need direct access to the file system of the **WebGIS API** application.

       .. danger::

           In this case, however, a **client** and a **secret** must be defined to ensure that the upload is only performed by an authorized CMS instance.

   * - ``client`` and ``secret`` *(required if ``target`` is an API URL)*
     - An arbitrary *client* and an arbitrary *secret* can be defined here. The *secret* should be a secure password with at least **32 characters**. For the **WebGIS API** to accept the upload, a section ``<section name='cms-upload-{cms-name}'>`` must be present in ``api.config``, in which the same *client* and the same *secret* are stored.
   * - ``replacement-file`` *(optional)*
     - Path to a **replacement file** (*replacement file* from an old CMS) that should be used for this deployment.
   * - ``ignoreAuthentification`` *(optional)*
     - If this value is set to ``true``, permissions in the CMS are ignored. This can be useful for **training or test systems**, where all users should have unrestricted access.
   * - ``postEvents`` *(optional)*
     - An array of events that should be executed after a successful build.
   * - ``environment`` *(optional)*
     - Specifies the environment for the deployment. This is relevant, for example, for ``Secrets``, since a separate value can be stored for each environment (e.g. different *connection strings* for test and production systems). **Possible values:** ``Default``, ``Test``, ``Staging``, ``Production``.
   * - ``services`` *(optional)*
     - An **allow-list** (array of strings) that can be used to restrict which services (**ArcGIS Server**, **ImageServer**, **WMS**, **WMTS**, …) are actually included in the exported target XML.

       Services are matched by their **url-name** (folder name). Only in the rare case that the same folder name occurs multiple times across different service types must the full **relative path** be specified instead.

       Services not listed are skipped during export.

       If the list is left empty or unset, the previous behavior is retained: **all services** continue to be exported.
   * - ``allowBranchDeploy`` *(optional)*
     - Only if the CMS is versioned with Git: if this value is ``true``, editors can additionally deploy their workspace as a branch for this deployment (see :ref:`cms-deploy-branch`). Branch deploys are stored in the folder ``branches/{branch}/`` next to the target file or transferred via upload. The WebGIS API must allow branches (``allow-branches`` in the ``api.config``). Default: ``false``.

       Branch deploys are intended for development and test systems and should not be enabled for production systems.

       .. versionadded:: 9.26.4102

Section ``postEvents``
------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``commands`` *(optional, array of strings)*
     - A list of command-line commands that are executed after the CMS is built. This can be useful if the generated CMS file should be copied to another storage location.

       **Use case:**
       If multiple WebGIS instances are operated behind a load balancer, the XML file can be automatically distributed to all instances this way.
   * - ``http-get`` *(optional)*
     - A list of **HTTP GET requests** that are executed after the CMS is built. This can be used, for example, to trigger a ``cache/clear`` on a WebGIS instance after a deployment. This ensures that the new XML file is loaded directly into the cache.

       .. note::

          If the **CMS.xml** is transferred to the **WebGIS API** via upload, a manual ``cache/clear`` call can be skipped, since this is performed automatically by the WebGIS API.

The placeholder ``{branch}`` can be used in ``commands`` and ``http-get``. For a branch deploy, it is replaced by the (encoded) name of the branch; for the deployment of the published state, it is empty. This way, for example, a branch deploy can reload only the branch of a CMS (``id`` = CMS name from the ``api.config``, e.g. ``custom`` for ``cmspath_custom``):

.. code-block:: json

    "http-get": ["http://localhost:5001/cache/clear?id=custom&branch={branch}"]

.. versionadded:: 9.26.4102


Additional attributes
-----------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``company``
     - An abbreviation for the company. Optionally, a ``wwwroot/css/{company}/site.css`` file can later be created to override CSS styles for the CMS. This allows colors and other design elements to be customized.
   * - ``force-https``
     - Should always be set to ``false`` for **customer installations**.
   * - ``service-default-url-scheme``
     - Specifies which **protocol** (``http://`` or ``https://``) is used when map services are integrated. In the creation dialog, often only the **server name** is entered. This attribute controls whether the full URL to the map service is generated with
       ``http://`` or ``https://``.
   * - ``webgis-portal-instance`` *(optional)*
     - If **permissions** are configured in the CMS, the CMS must query a WebGIS Portal instance in the background to determine available **login options and users**.

       This query can also be performed directly in the Web CMS by specifying the instance manually. If the value is predefined here, this increases **usability**, since the information does not need to be entered again each time.


File ``_config/datalinq.config``
=================================

The CMS application also contains **DataLinq.Code** for editing **DataLinq endpoints**, **queries** and **views**. The actual **DataLinq engine** runs inside a **WebGIS API instance**.

Which instances are shown for editing via the CMS start page can be controlled via the file ``_config/datalinq.config``:

.. code-block:: json

   {
      "instances": [
         {
            "name": "Local WebGIS API",
            "description": "My local WebGIS test and development API",
            "url": "https://my-server/webgis-api"
         }
      ],
      "useAppPrefixFilters": true,
      "autoLogin": "author"
   }

Overview of the most important configuration parameters
---------------------------------------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``instances``
     - An **array** in which multiple **DataLinq API instances** can be defined. If one of these instances is called via the **CMS start page**, a login window appears. There you must log in with a **subscriber** for the respective API instance.

       .. note::

          The respective **API instance** can specify in its configuration (``api.config``) under ``datalinq => allowed-code-api-clients`` **from which URLs DataLinq.Code editing is allowed**. If the corresponding **CMS instance** is not entered there, an error message appears (*Invalid Client*). If no URL is entered there, login only works if the CMS and the API run under the same address (scheme, host, port).
   * - ``useAppPrefixFilters``
     - If this option is set to ``true``, the individual **endpoints** can be filtered when the **DataLinq.Code** application starts.

       **Naming convention for endpoints:**

       The endpoints are organized according to the following scheme:

       .. code-block::

          {APPLICATION}-{db/lov/...}-{etc...}

       Before the first ``-`` is the **name of the application**. Optional additional descriptions to distinguish **endpoints** follow after that.

       **Typical endpoint structure:**

       An application usually has several endpoints, including:

       - **one** endpoint for **read database access**
       - **one** endpoint for **write database access**
       - **PlainText endpoints** for selection lists

       If one or more applications are selected when the application starts, only their endpoints are shown in the tree. This improves performance and clarity, especially when many applications exist. The filter can be reset at any time by clicking on the **"DataLinq.Code" heading above the tree**.


File ``_config/settings.config``
=================================

General settings for the WebGIS CMS application can be stored in this optional file. One use case is the configuration of a **logging file** or the setup of a **proxy server**.

If external services are integrated, a **proxy server** may be required for access. With the following settings, a proxy server that is used for all internet access can be defined via this file:

.. code-block:: json

   {
      "logging_connection_string": "C:\\cms\\cms-logging.csv",
      "proxy": {
         "use": true,
         "server": "webproxy.mydomain.com",
         "port": 8080,
         "user": "",            // optional
         "password": "",        // optional
         "domain": "",          // optional
         "ignore":"localhost;my-intranet.com;.my-domain.com$;"
      }
   }

.. _cms-config-settings-security:

Overview of the most important configuration parameters
---------------------------------------------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``logging_connection_string``
     - Path to the **logging file**.
       This allows you to track which users made changes in the CMS, and when and by whom a CMS was last published.

       If the file has the extension ``.csv``, a **CSV file** with ``;`` as the delimiter is created. Otherwise, the logs are stored as a **text file**, with each line representing one entry.

       .. note::

          The file can be read via **DataLinq** (endpoint with connection type *TextFile*) to make the logs available in the browser.

   * - ``proxy``
     - Allows the configuration of a **proxy server** for internet access.

       - ``user``, ``password`` and ``domain`` are optional.
       - In the ``ignore`` field, multiple rules can be specified separated by ``;``. If the called server starts with one of these strings, the proxy is ignored.
       - **Regular expressions** can also be used here.

   * - ``allow_untrusted_server_certificates``
     - ``true`` / ``false`` (default: ``false``)

       .. versionadded:: 8.26.4301

       Server certificates of outbound HTTPS connections are validated by default. For internal services with self-signed certificates,
       the internal CA should be installed in the certificate store of the server. Only if this is not possible, the validation can be turned off with ``true``.

       .. danger::

          With ``true``, **all** server certificates are accepted. Connections can then be intercepted or manipulated (man-in-the-middle).

       See also annex :ref:`annex-security-tls`.

.. _cms-config-mcp-config:

File ``_config/mcp.config``
===========================

.. versionadded:: 9.26.4104

This optional file defines for the whole CMS installation whether and for which application an MCP endpoint for AI agents is offered, and which tools the agent may use. For which CMS the endpoint is enabled is additionally defined in the ``cms.config`` (see :ref:`cms-config-mcp`). Its usage is described in :ref:`cms-mcp`.

.. code-block:: json

   {
      "cms": {
         "enabled": true,
         "tools": [ "read", "write", "deploy" ]
      },
      "datalinq": {
         "enabled": false
      }
   }

If the file does **not** exist or a section is missing, MCP is **disabled** for the respective application.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - **Attribute**
     - **Description**
   * - ``cms.enabled``
     - Offers the MCP endpoint ``/{cms-id}/mcp`` and the access token management. If the value is ``false``, MCP is not included in the CMS application at all, even if it is enabled in the ``cms.config`` (a warning is logged at startup). Default: ``false``.
   * - ``cms.tools``
     - Tool groups offered to the agent. Default (empty or not specified): ``[ "read" ]``.

       - ``read``: reading tools, including the reading Git tools. Always included.
       - ``write``: tools for changing the CMS and writing Git tools (see :ref:`cms-mcp-write`). Only effective for CMS with Git versioning. Without ``write``, the permission **Read & write** cannot be selected in the token management; existing tokens with this permission then only allow read access.
       - ``deploy``: tools for the branch deploy (fast deploy). Requires ``write``; without ``write``, ``deploy`` is ignored (a warning is logged at startup).
   * - ``datalinq``
     - Reserved for an MCP endpoint of DataLinq.Code (not available yet).

.. note::

    The file is only read when the CMS application starts. After changes, the application must be restarted.


File ``_config/application-security.config``
=============================================

By default, the Web CMS is accessible to all users who know the URL. To restrict access with a **user name and password**, this file can be used.

If the file does **not** exist, the CMS is **freely accessible**.

.. danger::
   **Security risk when used on the internet!**

   This mechanism only offers **simple protection** via user name and password. It is **not suitable for use on the internet**, since it can be bypassed using malicious methods.

   If the Web CMS must be installed on a **public server**, it should **not be integrated directly into IIS and not exposed via the internet**.

   **Recommended security measures:**

   - The CMS should be operated **only on the intranet**, since simple protection is usually sufficient here.
   - If **remote access is required**, the CMS should **not** run as a classic web application in IIS. Instead, it should be run as a **local desktop application** on a **jump host**.
   - For **secure authentication**, **Windows authentication** or **OpenID Connect** should be used. These methods are described below.

Secured user access
--------------------------

Setting up password-protected access to the CMS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To protect access to the CMS with a **user name/password protection**,
proceed as follows:

1. Open the CMS in the browser with the URL ``/admin/CreateLogin``.

   .. image:: img/config-security1.png

   .. note::

      This URL can only be called if **no** ``application-security.config`` file exists yet. If the file already exists, you must log in to access this page.

2. Enter a user name and password into the form and click ``Create``.

.. image:: img/config-security2.png

3. Copy the generated code snippet and insert it into the file ``_config/application-security.config``:

   .. code-block:: json

    {
        "users": [
          {
          "name": "admin",
          "password": "tcwXYZ55..."
          }
        ]
    }

   .. note::

      The ``users`` field is an **array**. Multiple users can be created
      and added separated by commas:

        .. code-block:: json

            {
              "users": [
                {
                  "name": "admin",
                  "password": "tcwXYZ55..."
                },
                {
                  "name": "admin2",
                  "password": "dA8NR..."
                }
              ]
            }


At the next call of the Web CMS, a login with user name and password is required.

.. tip::

  If access remains unprotected, it may be necessary to restart the **application pool** in IIS.

In addition to the classic login via a login form, the CMS can also be secured via **Windows authentication** or **OpenID Connect**.

Windows authentication
~~~~~~~~~~~~~~~~~~~~~~~~~

For a **Windows-based login**, ``application-security.config`` can be configured as follows:

   .. code-block:: json

      {
         "identityType": "windows",
         "users": [
           {
            "name": "domain\\user1"
           },
           {
            "name": "domain\\user2"
           },
           {
            "name": "domain\\admin123"
           }
         ]
      }

This configuration allows three **Windows domain users** to access the CMS.

.. tip::

    For this method to work, the web application in **IIS** must be configured so that **Windows authentication is enabled** and **anonymous login is disabled**.

Login via OpenID Connect
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you want to use **OpenID Connect-compliant authentication**, ``application-security.config`` can look as follows:

   .. code-block:: json

      {
         "identityType": "oidc",
         "oidc": {
            "authority": "https://server.com/identity",
            "clientId": "cms-local-oidc",
            "clientSecret": "secret123",
            "requiredRole": "gis-admin-webgis-cms"
         }
      }

With this configuration, **only users with the role** ``gis-admin-webgis-cms`` are allowed to access the CMS.

.. tip::

    For this method to work, the following prerequisites must be met:

    - The **client ID** and the **client secret** must be registered on the **OpenID server**.
    - At least ``openid``, ``profile`` and ``role`` must be enabled as **scopes**.

