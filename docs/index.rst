tiptop_ipy
==========

A Python wrapper for the `TIPTOP <https://astro-tiptop-services.github.io/astro-tiptop-services/>`_
adaptive optics PSF simulation service — designed for IPython and Jupyter
workflows.

``tiptop_ipy`` lets you configure AO system parameters, send them to the
TIPTOP server, and work with the resulting PSFs, all from a notebook or script.

.. code-block:: python

   from tiptop_ipy import TipTop

   tt = TipTop("MICADO_SCAO")
   tt["atmosphere", "Seeing"] = 0.6
   result = tt.generate_psf()
   result.writeto("my_psf.fits", overwrite=True)
   result.plot()

.. toctree::
   :maxdepth: 2
   :caption: Contents

   installation
   quickstart
   user_guide
   instruments
   api

.. toctree::
   :maxdepth: 1
   :caption: Development

   changelog
