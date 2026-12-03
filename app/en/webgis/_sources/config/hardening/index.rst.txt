================================
Security measures (hardening)
================================

A secure configuration of the *WebGIS Portal* is essential to prevent **data loss, unauthorized access, and manipulation**. Even if the application is used only **inside an intranet**, additional protection is still required because **the same sensitive data is transmitted and stored as in a publicly accessible installation**.

.. caution::

    Web security is a complex topic that can have different requirements depending on the organization. This description is therefore only a starting point and represents a recommended minimum configuration. It is recommended to adapt further security measures individually to the specific characteristics of your own IT infrastructure.

This section describes recommended security measures to protect the system as well as possible. Further general information on the security of web applications can be found in the appendix under :doc:`Security measures for the WebGIS Portal </annex/index>`.


.. _hardening-default-passwords:

Change default passwords
=========================

During the initial installation, the system contains predefined user accounts with default passwords that are generally known. These passwords should be changed **immediately after installation** to prevent unauthorized access.

Author account
--------------

This account is used for **editing and publishing content**. If the default password is not changed, other people could log in without authorization and manipulate maps or other data.

.. versionchanged:: 8.26.4502
   A subscriber logging in with the default password ``webgisauthor`` must set a new password immediately.
   The default password can no longer be set as a new password.

Admin account in the API
-------------------------

The API administrator has **extended permissions** to change important application settings. An attacker with access to this account could control the entire application or even delete data. It is therefore essential to replace the default password.

To create an **admin user** for the API, follow these steps:

1. **Open the registration page**

   Open the following URL in the browser: ``http://hostname:5001/Subscribers/Login``. The host name and port must be adapted to the respective configuration.

   .. image:: img/create_admin_1.png

2. **Start the registration**

   Click **"Register as new subscriber"**.

3. **Fill in the form**

   Enter the required information in the registration form.

   .. image:: img/create_admin_2.png

   - The password must be at least **12 characters** long (``password-min-length``, see :ref:`api-config-security-subscriber-login`).

   .. danger::

     **Make sure to use a strong password!** The minimum length is a technical requirement, but based on the security notes above, you should choose a password that is as strong as possible.

   .. important::

     The user name **must** be ``admin`` when using the default settings. The *WebGIS API* internally uses this **fixed name** to assign the user to the **admin role**. Without this name, the user will not receive administrator rights.

     Which user name is assigned the administrator role is defined in the API configuration file ``_config/api.config``

     .. code:: xml

        <?xml version="1.0" encoding="utf-8" ?>
        <configuration>
          <appSettings>
            ...
            <add key="subscriber-admins" value="admin" />
            ...
          </appSettings>
        </configuration>

Disable self-registration for subscribers
===========================================

Once all necessary user accounts have been created, **self-registration for subscribers** should be disabled. Otherwise, any user could create an account on their own, which is undesirable in most cases.

After disabling it, new user accounts can only be created manually via the **admin account**.

Self-registration is disabled by setting ``allow-register-new-subscribers`` to ``false`` in the API configuration file (``_config/api.config``):

.. code-block:: xml

   <?xml version="1.0" encoding="utf-8" ?>
   <configuration>
      <appSettings>
         ...
         <add key="allow-register-new-subscribers" value="false" />
         ...
      </appSettings>
   </configuration>

Once this setting has been made, **self-registration for subscribers is disabled**.

.. _hardening-subscriber-mfa:

Two-factor authentication for subscribers
=========================================

.. versionadded:: 8.26.4502

If the subscriber login (``/Subscribers/Login``) is reachable from the internet, at least the administrators should use **two-factor authentication**.
Every subscriber can set it up with an authenticator app on the **Account** page after logging in.

It is made mandatory with the key ``mfa-required`` in the ``security`` *section* of the ``api.config`` (``admins`` or ``all``):

.. code-block:: xml

   <section name="security">
      <add key="mfa-required" value="admins" />
   </section>

If the subscribers are stored in a SQL database, run the **Setup** page of the API first.
For details and further settings (password rules, brute force protection) see :ref:`api-config-security-subscriber-login`.

.. tip::

   For installations on the internet, logging in via an identity provider (OpenID Connect) is still the recommended option.

Disable login options in publicly accessible instances
==========================================================

To prevent users from logging in to a **public installation** of WebGIS, the login must be disabled in both the **Portal** and the **API**.

.. tip::

  This setting is particularly useful when a configuration from an **internal installation** is transferred to a **publicly accessible instance**, as it must be ensured that **no external users can log in**.

The login is disabled by setting ``allow-subscriber-login`` to ``false`` in the configuration files of the API (``_config/api.config``) and the Portal (``_config/portal.config``):

API configuration file (``_config/api.config``)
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

Portal configuration file (``_config/portal.config``)
--------------------------------------------------------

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

Once this setting has been made in both configuration files, **login for users in the public instance is disabled**.

.. _hardening-rotation-keys:

Rotating security keys
======================

.. versionadded:: 8.26.4904

WebGIS encrypts and signs values that are also visible on the client (e.g. cookies, tokens) with the default key from the
file ``keys.config`` in the directory ``webgis-repository/security/keys`` (or ``shared-crypto-keys-path``).
This key is not changed, because it is also used to create **persistently stored** values (e.g. signatures in saved maps).

Optionally, a file ``keys.rotation.config`` can be placed in the same directory. It contains keys that can be replaced
regularly. They are used for all **short-lived** values, e.g. login cookies, access tokens (JWT) and
encrypted parameters. Persistently stored values (service connections, images in portal content, signatures of
visibility filters and dynamic content) keep using the default key.

Each key in ``keys.rotation.config`` has one of two states:

- ``accepted``: Values encrypted with this key are accepted. New values are not encrypted with it.
- ``active``: New values are encrypted with this key. There is at most one active key.

The behavior depends on the content of the file:

- **No file:** Everything works as before with the default key.
- **Only keys with status** ``accepted``: Encryption still uses the default key. Values encrypted with the keys
  from the file are accepted in addition. This state is used to distribute new keys without interruption.
- **One key with status** ``active``: Short-lived values are only encrypted and validated with the keys from the file.
  The default key is **no longer** accepted for them. Existing login cookies become invalid, users have to log in again.

.. important::

   All instances that exchange data (API, portal, CMS and other instances of the same organization, e.g. for a CMS upload)
   must use the same ``keys.rotation.config``. If the file is invalid, the application does not start.

.. note::

   The rotating keys protect short-lived values. If the default key from ``keys.config`` becomes known, persistently stored
   values are still affected. Therefore ``keys.config`` must still be protected.

Managing keys with webgis.deploy
--------------------------------

The file is created and edited with ``webgis.deploy`` in the directory ``_deploy_repository``. It is not meant to be edited manually.
With every deployment it is copied (like ``keys.config``) into the ``security/keys`` directory of the profile.

.. code-block:: text

   --keys-rotation-create [--active] [--force]  Create a new file with one key (accepted or active)
                                                --force replaces all existing keys (emergency)
   --keys-rotation-add                          Add a new accepted key
   --keys-rotation-activate <id>                Make the key active (all others become accepted)
   --keys-rotation-remove <id>                  Remove a key (not possible for the active key)
   --keys-rotation-list                         List key ids, status and creation date
   --keys-rotation-copy                         Copy the file to --target
   --target <path>                              Also copy the file to this keys directory

Example:

.. code-block:: text

   webgis.deploy --keys-rotation-add --target \\server\webgis-repository\security\keys

Reloading keys without restart
------------------------------

The keys are read when the application starts. They can be reloaded without a restart via the following endpoints:

- API: ``https://my-webgis-api/cache/reloadkeys``
- Portal: ``https://my-webgis-portal/cache/reloadkeys`` (with ``?reloadApi=true`` the keys of the API are reloaded first)
- CMS: ``https://my-webgis-cms/admin/reloadkeys`` (CMS login required)

The endpoints of API and portal are only accessible with the credentials from the ``security`` section
(``secure-endpoint-url-password`` or Basic Authentication, see :ref:`annex-security-endpoints`). If no credentials are configured,
the endpoint is blocked. If several instances are operated via a message queue, the other instances reload the keys as well.

The response contains a hash of the loaded keys (``rk_hash``). It is also shown under ``/instance/info``.
The info page of the portal shows whether portal and API use the same keys.

Procedure
---------

A detailed step-by-step guide is available in :ref:`annex-rotating-keys`.

**Introduction:**

1. ``--keys-rotation-create`` (key with status ``accepted``), distribute to all instances, then reload or restart.
2. ``--keys-rotation-activate <id>``, distribute again and reload.

**Regular rotation** (responsibility of the administrators):

1. ``--keys-rotation-add``, distribute and reload.
2. ``--keys-rotation-activate <id>`` with the new key, distribute and reload.
3. After a transition period (e.g. one week) remove the old key with ``--keys-rotation-remove <id>``, distribute and reload.
   Users whose cookies are still encrypted with the old key have to log in again.

**Emergency** (a key has become known):

1. ``--keys-rotation-create --active --force`` replaces all keys with a new, active key.
2. Distribute to all instances immediately and reload. All users have to log in again.
