Selection List from a Database
------------------------------

.. image:: img/editing20.png

To create a **selection list from a database**, a **connection string** to the database must first be defined.
The prefix ``SQL:`` indicates that this is an **SQL Server** database.

The following parameters are then set:

- **Table (or view):** The data source from which the values for the selection list come.
- **Db field:** The column that contains the **value** of a list entry.
  - When a selection is made, this value is stored in the **geodatabase**.
- **Db display field:** The column that shows the user the **display name** (*label*).
  - This column can be identical to *Db field*.
  - If the stored values are not descriptive, an alternative, more understandable column can be specified here.

Additionally, the following **optional settings** can be made:
✅ **Where condition:** Restricting the values via an SQL filter.
✅ **Sort column:** Defining the sort order of the values.

==================

Dynamic Dependencies Between Selection Lists
------------------------------------------------

Normally, selection lists are filled by the **map viewer** when the **input form** is created.
However, there are use cases where the content is only defined later – for example, when a
list is **dependent on another selection list**.

**Example:**
- Only once the user makes a selection in **list A** should **list B** be filtered accordingly.

To enable such dependencies, **placeholders** can be used in the **where condition**:

.. image:: img/editing21.png

In this example, ``SYSTEM`` is an input field with a **selection list**.
If the selection there changes, the dependent selection list is also **automatically updated**.
The dependency arises from the placeholder:

``WHERE ... = '{{SYSTEM}}'``

.. _cms-editing-domains-db-security:

.. warning::
    Lookup lists directly from a database are considered **legacy**. A lookup list via the service
    or via **DataLinq** (with parameters) is recommended.

    Placeholders in the where condition must **always be enclosed in single quotes** (``'{{SYSTEM}}'``),
    otherwise input can alter the condition (SQL injection).

    .. versionchanged:: 8.26.4903
        Values for placeholders may only contain letters, digits, spaces and the characters ``_ . , % / # -``,
        the character sequence ``--`` is not allowed. Stored values with other characters
        (e.g. brackets, ``:``, ``;``, ``@``) cause an error when the dependent list is filled.

==================

Further Placeholder Options
---------------------------------

Additionally, **role parameters** can also be used to further restrict lists.
An example of this is:

``{{role-parameter:gemnr,GEM_NR like '{0}'}}``

Here, a user's **role parameter "gemnr"** would be used to **dynamically filter the selection list**.
The possibilities offered by **role parameters** are explained in more detail in the **whitepaper "Extended Role Parameters"**.
