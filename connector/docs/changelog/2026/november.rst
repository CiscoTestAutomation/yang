November 2026
=============

November 24 - Yang v26.11
-------------------------



.. csv-table:: New Module Versions
    :header: "Modules", "Version"

    ``yang.connector``, v26.11
    ``yang.ncdiff``, v26.11




Changelogs
^^^^^^^^^^

yang.connector
""""""""""""""
--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* yang.connector
    * Modified Netconf
        * Use runtime connection ports for SSH tunnel targets and connect through the returned local endpoint.
        * Release connector-created tunnels on failure, disconnect, and exit while preserving tunnels owned by other callers.
