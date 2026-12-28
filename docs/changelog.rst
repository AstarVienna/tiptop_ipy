Changelog
=========

v0.2.0 (unreleased)
--------------------

Major refactoring release.

**New features:**

- ``TipTop`` class (renamed from ``TipTopConnection``) with tuple indexing:
  ``tt["atmosphere", "Seeing"] = 0.6``
- ``TipTopResult`` class wrapping FITS results with ``.psf``, ``.x``, ``.y``
  properties, ``.plot()``, ``.nearest_psf()``, and Jupyter display
- ``TipTopResult.get_strehl()`` and ``.get_fwhm()`` — Strehl ratio and FWHM for
  any wavelength
- ``diff()`` — see what changed from the template
- ``reset()`` — restore original template values
- ``save()`` / ``load()`` — save and load ``.ini`` files
- ``validate()`` — check config for errors before sending to server
- ``ping()`` — check if the TIPTOP server is reachable
- Case-insensitive instrument template lookup
- Rich Jupyter display (``_repr_html_``) for both ``TipTop`` and ``TipTopResult``
- New instrument templates: HARMONI_SCAO, HarmoniLTAO_2/3, METIS, MUSE_LTAO, SOUL
- ``check_ini_updates.py`` utility for syncing templates with upstream

**Bug fixes:**

- Fixed leading space in TIPTOP server URL
- Fixed INI parser handling of ``=`` in values, ``#`` comments, ``None`` replacement
- Fixed numpy arrays and scalars in the config being written as invalid values
- Fixed ``list_instruments()`` to return sorted names without ``.ini`` extension

- Fixed ``TipTopResult.x``, ``.y`` and ``.nearest_psf()`` for results from the
  University of Vienna server, which returns the positions in a ``LAYER_MAP`` table

**Breaking changes:**

- Python 3.12 or later is now required
- ``TipTopConnection`` still works as an alias but ``TipTop`` is the new name
- ``query_server()`` renamed to ``generate_psf()`` (returns ``TipTopResult`` instead of storing on instance)
- ``make_yaml_from_ini()`` / ``make_ini_from_yaml()`` removed from ``utils``
  (replaced by ``ini_parser.parse_ini()`` / ``ini_parser.write_ini()``)

v0.1.0
------

Initial release.
