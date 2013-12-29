LibROSA generally follows [PEP-8](http://www.python.org/dev/peps/pep-0008/) and [Google's python style guidelines](http://google-styleguide.googlecode.com/svn/trunk/pyguide.html).

* Capital letters (``X``, ``S``) are used to denote matrix-valued variables (``numpy.ndarray``) and not constants; this follows the usual mathematical convention.  Lower-case variables may be either vectors (arrays) or scalars.  Usually the use-case is clear from context.
* Code is evaluated using [pylint](http://www.pylint.org/) with this [pylintrc](https://gist.github.com/bmcfee/8176022).  Certain messages are suppressed using inline comment directives, such as the ``invalid-name`` suppression for ``librosa.core.A_weighting()``.  This should be used sparingly.
* Several functions are ported from previous implementations in another language, often matlab. Whenever possible, these functions also include a numerical compatibility test using the [nosetests](http://nose.readthedocs.org/en/latest/) framework.
* All public-facing functions must include a full doc-string with use-case examples.  Documentation for the latest stable release can be found [here](http://bmcfee.github.io/librosa/).

