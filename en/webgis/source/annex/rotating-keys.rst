.. _annex-rotating-keys:

Rotating security keys (step by step)
=====================================

.. versionadded:: 8.26.4904

This guide describes how to introduce rotating security keys (``keys.rotation.config``) and how to replace them regularly.
It is intended for WebGIS operators without in-depth IT knowledge. The technical background is described in
:ref:`hardening-rotation-keys`.

.. contents:: Contents of this page
   :local:
   :depth: 2

What is it about?
-----------------

WebGIS encrypts values such as login cookies with a key. So far this is always the default key from ``keys.config``,
which never changes. With rotating keys, the key for short-lived values can be replaced regularly.
If a key becomes known, it can be replaced immediately.

Two terms are enough to understand it:

- **active key** (``active``): New cookies and tokens are encrypted with it. There is never more than one.
- **accepted key** (``accepted``): Cookies and tokens encrypted with it are still accepted, but no new ones are
  created with it.

So a key always goes through the same stages: **new (accepted)** → **active** → **accepted** → **removed**.

.. note::

   ``keys.config`` is **never** changed in the process. It is still needed for permanently stored values (e.g. saved maps)
   and must be protected as before.

Before you start
----------------

Have the following ready:

#. **The webgis.deploy directory**, e.g. ``C:\deploy\webgis`` (see :doc:`../installation/webgis_deploy`).
   All commands on this page are run there in a command prompt (``cmd`` or PowerShell).
   webgis.deploy manages the key file as ``_deploy_repository\keys.rotation.config``.

#. **A list of all instances** that belong together: API, Portal, CMS and further instances of your organization
   that exchange data (e.g. target instances of a CMS upload). Note for each instance:

   - the address (e.g. ``https://my-webgis-api``),
   - the **keys directory**. This is the directory containing ``keys.config``, usually
     ``webgis-repository\security\keys`` or the path from ``shared-crypto-keys-path``.

   If several instances use the same (shared) keys directory, the file only has to be copied there once.

#. **The password for secured endpoints** (``secure-endpoint-url-password`` in the ``security`` section of ``api.config`` and
   ``portal.config``, see :ref:`annex-security-endpoints`). It is needed to reload the keys without a restart.
   If no password is configured, the applications must be restarted instead.

#. **A backup** of the keys directory of every instance.

.. important::

   Never edit the file ``keys.rotation.config`` by hand. A corrupt file prevents the application from starting.
   Always use the ``webgis.deploy`` commands on this page.

Recurring tasks
---------------

The following two tasks occur several times in every procedure.

.. _annex-rotating-keys-distribute:

Distributing the file
^^^^^^^^^^^^^^^^^^^^^

The file ``_deploy_repository\keys.rotation.config`` must be copied to the keys directory of **every** instance.
There are two ways to do this:

- The next deployment with webgis.deploy copies the file automatically (like ``keys.config``).
- Without a deployment, copy it to a keys directory with ``--keys-rotation-copy``. Repeat the command for every
  keys directory:

  .. code-block:: text

     webgis.deploy.exe --keys-rotation-copy --target \\server1\webgis-repository\security\keys
     webgis.deploy.exe --keys-rotation-copy --target \\server2\webgis-repository\security\keys

  Every other ``--keys-rotation-*`` command can also be called with ``--target``. The changed file is then copied to
  this directory right away.

.. _annex-rotating-keys-reload:

Reloading the keys
^^^^^^^^^^^^^^^^^^

The applications only read the file at startup. After distributing it, every instance must reload the keys.
To do so, open the following addresses in a browser (replace ``YOUR-PASSWORD`` with the password for secured endpoints):

- Portal and its API together: ``https://my-webgis-portal/cache/reloadkeys?reloadApi=true&pwd=YOUR-PASSWORD``
- further API instances: ``https://my-webgis-api/cache/reloadkeys?pwd=YOUR-PASSWORD``
- CMS: log in to the CMS and open ``https://my-webgis-cms/admin/reloadkeys``

The response should contain ``"success":true``. The value ``rk_hash`` is a fingerprint of the loaded keys and must be
**the same on all instances**. If several instances are operated via a message queue, the other instances reload automatically.

Alternatively, all applications can be restarted (e.g. recycle the application pools in IIS).

As a check, the portal info page (``https://my-webgis-portal/instance/info``) shows the text
**Rotation keys match API Instance** in green if portal and API use the same keys.

.. _annex-rotating-keys-introduce:

Introducing rotating keys
-------------------------

This procedure is only needed once. The introduction is done in two passes so that there is no interruption.

**Step 1 – Create a new key**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-create

The output contains the **id** of the new key, e.g.:

.. code-block:: text

   Created C:\deploy\webgis\_deploy_repository\keys.rotation.config with key 20261203-121951-2778 (accepted)

The key is only *accepted* at first. Nothing changes for users yet.

**Step 2 – Distribute and reload**

:ref:`Distribute <annex-rotating-keys-distribute>` the file to all instances and :ref:`reload <annex-rotating-keys-reload>`.
Check that ``rk_hash`` is the same on all instances.

**Step 3 – Activate the key**

Only when **all** instances know the key, activate the id from step 1:

.. code-block:: text

   webgis.deploy.exe --keys-rotation-activate 20261203-121951-2778

**Step 4 – Distribute and reload again**

As in step 2. From now on, the default key is no longer accepted for cookies and tokens.

.. warning::

   After step 4, **all users must log in again once**, because their previous cookies are still encrypted with the default key.
   It is best to carry out steps 3 and 4 at a quiet time and to inform the users.

.. _annex-rotating-keys-rotate:

Rotating regularly
------------------

A fixed schedule is recommended, e.g. every three to six months. The operators decide how often to rotate.

**Step 1 – Add a new key**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-add

The output contains the id of the new key, e.g. ``Added key 20270301-080000-a1b2 (accepted)``.

**Step 2 – Distribute and reload**

:ref:`Distribute <annex-rotating-keys-distribute>` the file to all instances and :ref:`reload <annex-rotating-keys-reload>`.

**Step 3 – Activate the new key**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-activate 20270301-080000-a1b2

The previously active key automatically becomes *accepted*. Logged-in users stay logged in.

**Step 4 – Distribute and reload**

As in step 2.

**Step 5 – Wait for a transition period**

Wait for a transition period, e.g. one week. Users who log in during this time already receive a cookie with the
new key.

**Step 6 – Remove the old key**

The ids and the status of all keys are shown with:

.. code-block:: text

   webgis.deploy.exe --keys-rotation-list

.. code-block:: text

   20261203-121951-2778  accepted  created 2026-12-03 12:19 UTC
   20270301-080000-a1b2  active    created 2027-03-01 08:00 UTC

Remove the old (``accepted``) key:

.. code-block:: text

   webgis.deploy.exe --keys-rotation-remove 20261203-121951-2778

**Step 7 – Distribute and reload**

As in step 2. Users whose cookie is still encrypted with the old key must log in again.

.. note::

   The active key cannot be removed. Another key must be activated first.

.. _annex-rotating-keys-emergency:

Emergency: a key has become known
---------------------------------

If there is a suspicion that a key has fallen into the wrong hands, all keys are replaced immediately:

**Step 1 – Replace all keys with a new, active key**

.. code-block:: text

   webgis.deploy.exe --keys-rotation-create --active --force

**Step 2 – Distribute and reload immediately**

All users must log in again. In this case this is intended.

.. important::

   If ``keys.config`` (the default key) itself is affected, rotating is not sufficient, because it also protects permanently
   stored values. In this case, contact your WebGIS support.

Problems and solutions
----------------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Problem
     - Solution
   * - Users are logged out repeatedly or maps in the portal do not load.
     - The instances use different keys. Compare ``rk_hash`` of all instances, :ref:`distribute <annex-rotating-keys-distribute>`
       the file again and :ref:`reload <annex-rotating-keys-reload>`.
   * - The portal info page shows **Warning - Rotation keys differ from API Instance**.
     - Portal and API have loaded different keys. Call ``cache/reloadkeys?reloadApi=true`` on the portal.
   * - ``reloadkeys`` returns ``"success":false``.
     - The file in the keys directory is corrupt. The previous keys stay active. Distribute the file from
       ``_deploy_repository`` again.
   * - ``reloadkeys`` returns status code 401.
     - The password is missing or wrong, or no ``secure-endpoint-url-password`` is configured. Alternatively, restart the
       application.
   * - The application no longer starts. The log contains an error mentioning ``keys.rotation.config``.
     - The file is corrupt. Distribute the file from ``_deploy_repository`` again or restore the backup.
   * - A CMS upload to another instance fails.
     - The target instance has different keys. Distribute the file there as well and reload.
   * - Rotating keys should be disabled again.
     - Delete the file ``keys.rotation.config`` from all keys directories and restart all instances. After that,
       the default key applies again. All users must log in again.
