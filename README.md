File Layout

_salt/
--_modules/
-----nsx.py
--_states/
-----nsx.py

Place these under your Salt fileserver (e.g., a GitFS environment) and saltutil.sync_all on target minions.

