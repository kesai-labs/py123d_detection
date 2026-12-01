API reference
=============

Public names are re-exported from the package each branch lives in, which is how you normally
import them:

.. code-block:: python

   from py123d_detection import Source, Taxonomy                                # needs py123d
   from py123d_detection.mmcv.export import ExportConfig, export_to_mmdet3d     # conversion environment
   from py123d_detection.mmcv.plugin import Py123DNuScenesDataset               # training environment
   from py123d_detection.torch.models import PETR, BEVFormer                    # modern stack
   from py123d_detection.torch.data import Py123DDetectionDataset               # modern stack

Each name is documented once, on the page of the module that defines it.

.. autosummary::
   :toctree: generated
   :recursive:

   py123d_detection
