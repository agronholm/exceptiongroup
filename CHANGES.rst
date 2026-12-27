Version history
===============

This library adheres to `Semantic Versioning 2.0 <http://semver.org/>`_.

**1.3.2**

- Fixed the ``repr()`` of exception groups being affected by mutation of the
  original exception sequence after construction
  (`#154 <https://github.com/agronholm/exceptiongroup/issues/154>`_)
- Fixed traceback limits being ignored for exceptions nested inside exception groups
- Fixed ``catch()`` overwriting earlier handlers when distinct mapping keys normalize
  to the same exception types
  (`#164 <https://github.com/agronholm/exceptiongroup/pull/164>`_)
- Fixed ``catch()`` flattening exception groups raised by handlers when they were
  not the original matched group. Such groups are now propagated as-is, like with
  native ``except*``, so code that previously received the bare exception(s) from
  such a group will now receive the exception group itself
  (`#157 <https://github.com/agronholm/exceptiongroup/issues/157>`_)
- Fixed ``catch()`` overwriting the ``__cause__`` and ``__context__`` of exceptions
  propagating out of it, to match native ``except*``. Exceptions raised by handlers
  now keep the chaining they were raised with (e.g. ``raise ... from None``) instead
  of inheriting the original group's ``__cause__``, and re-raised exceptions now keep
  the original group's ``__context__``
  (`#157 <https://github.com/agronholm/exceptiongroup/issues/157>`_)
- Fixed ``catch()`` dropping exceptions that no handler matched when a handler raises
  an exception. Such exceptions are now propagated along with the handler's
  exception, like with native ``except*``, so code that previously received only the
  handler's exception will now receive an exception group containing both
  (`#161 <https://github.com/agronholm/exceptiongroup/issues/161>`_)
- Fixed the ``subgroup()`` method returning the original group rather than a newly
  derived group when all the nested exceptions matched the condition
- Fixed ``catch()`` overwriting handler exception chaining when the original exception
  is not an exception group
  (`#167 <https://github.com/agronholm/exceptiongroup/pull/167>`_)
- Fixed ``subgroup()`` and ``split()`` taking any class as the condition, so
  ``subgroup(bool)`` matched every exception instead of raising ``TypeError`` the way
  native exception groups do
  (`#170 <https://github.com/agronholm/exceptiongroup/pull/170>`_)
- Fixed ``EXCEPTIONGROUP_NO_PATCH=1`` not preventing the monkey patching on
  Python < 3.11
  (`#171 <https://github.com/agronholm/exceptiongroup/pull/171>`_)
- Fixed ``subgroup()`` and ``split()`` not checking the return value of
  ``derive()``, so a subclass with a broken override made them raise
  ``AttributeError`` or return something that wasn't an exception group at all.
  They now raise ``TypeError``, like native exception groups do
  (`#169 <https://github.com/agronholm/exceptiongroup/pull/169>`_)
- Fixed ``format_exception()``, ``print_exception()`` and ``print_exc()``
  crashing with ``AttributeError`` when there was no exception to format
  (e.g. ``print_exc()`` outside an ``except`` block) instead of printing
  ``NoneType: None`` like the stdlib
  (`#175 <https://github.com/agronholm/exceptiongroup/pull/175>`_)

**1.3.1**

- Fixed ``AttributeError: 'TracebackException' object has no attribute 'exceptions'``
  when formatting unpickled TBEs from another Python process which did not apply the
  ``exceptiongroup`` patches
  (`#144 <https://github.com/agronholm/exceptiongroup/issues/144>`_)

**1.3.0**

- Added ``**kwargs`` to function and method signatures as appropriate to match the
  signatures in the standard library
- In line with the stdlib typings in typeshed, updated ``(Base)ExceptionGroup`` generic
  types to define defaults for their generic arguments (defaulting to
  ``BaseExceptionGroup[BaseException]`` and ``ExceptionGroup[Exception]``)
  (PR by @mikenerone)
- Changed ``BaseExceptionGroup.__init__()`` to directly call
  ``BaseException.__init__()`` instead of the superclass ``__init__()`` in order to
  emulate the CPython behavior (broken or not) (PR by @cfbolz)
- Changed the ``exceptions`` attribute to always return the same tuple of exceptions,
  created from the original exceptions sequence passed to ``BaseExceptionGroup`` to
  match CPython behavior
  (`#143 <https://github.com/agronholm/exceptiongroup/issues/143>`_)

**1.2.2**

- Removed an ``assert`` in ``exceptiongroup._formatting`` that caused compatibility
  issues with Sentry (`#123 <https://github.com/agronholm/exceptiongroup/issues/123>`_)

**1.2.1**

- Updated the copying of ``__notes__`` to match CPython behavior (PR by CF Bolz-Tereick)
- Corrected the type annotation of the exception handler callback to accept a
  ``BaseExceptionGroup`` instead of ``BaseException``
- Fixed type errors on Python < 3.10 and the type annotation of ``suppress()``
  (PR by John Litborn)

**1.2.0**

- Added special monkeypatching if `Apport <https://github.com/canonical/apport>`_ has
  overridden ``sys.excepthook`` so it will format exception groups correctly
  (PR by John Litborn)
- Added a backport of ``contextlib.suppress()`` from Python 3.12.1 which also handles
  suppressing exceptions inside exception groups
- Fixed bare ``raise`` in a handler reraising the original naked exception rather than
  an exception group which is what is raised when you do a ``raise`` in an ``except*``
  handler

**1.1.3**

- ``catch()`` now raises a ``TypeError`` if passed an async exception handler instead of
  just giving a ``RuntimeWarning`` about the coroutine never being awaited. (#66, PR by
  John Litborn)
- Fixed plain ``raise`` statement in an exception handler callback to work like a
  ``raise`` in an ``except*`` block
- Fixed new exception group not being chained to the original exception when raising an
  exception group from exceptions raised in handler callbacks
- Fixed type annotations of the ``derive()``, ``subgroup()`` and ``split()`` methods to
  match the ones in typeshed

**1.1.2**

- Changed handling of exceptions in exception group handler callbacks to not wrap a
  single exception in an exception group, as per
  `CPython issue 103590 <https://github.com/python/cpython/issues/103590>`_

**1.1.1**

- Worked around
  `CPython issue #98778 <https://github.com/python/cpython/issues/98778>`_,
  ``urllib.error.HTTPError(..., fp=None)`` raises ``KeyError`` on unknown attribute
  access, on affected Python versions. (PR by Zac Hatfield-Dodds)

**1.1.0**

- Backported upstream fix for gh-99553 (custom subclasses of ``BaseExceptionGroup`` that
  also inherit from ``Exception`` should not be able to wrap base exceptions)
- Moved all initialization code to ``__new__()`` (thus matching Python 3.11 behavior)

**1.0.4**

- Fixed regression introduced in v1.0.3 where the code computing the suggestions would
  assume that both the ``obj`` attribute of ``AttributeError`` is always available, even
  though this is only true from Python 3.10 onwards
  (#43; PR by Carl Friedrich Bolz-Tereick)

**1.0.3**

- Fixed monkey patching breaking suggestions (on a ``NameError`` or ``AttributeError``)
  on Python 3.10 (#41; PR by Carl Friedrich Bolz-Tereick)

**1.0.2**

- Updated type annotations to match the ones in ``typeshed``

**1.0.1**

- Fixed formatted traceback missing exceptions beyond 2 nesting levels of
  ``__context__`` or ``__cause__``

**1.0.0**

- Fixed
  ``AttributeError: 'PatchedTracebackException' object has no attribute '__cause__'``
  on Python 3.10 (only) when a traceback is printed from an exception where an exception
  group is set as the cause (#33)
- Fixed a loop in exception groups being rendered incorrectly (#35)
- Fixed the patched formatting functions (``format_exception()``etc.) not passing the
  ``compact=True`` flag on Python 3.10 like the original functions do

**1.0.0rc9**

- Added custom versions of several ``traceback``  functions that work with exception
  groups even if monkey patching was disabled or blocked

**1.0.0rc8**

- Don't monkey patch anything if ``sys.excepthook`` has been altered
- Fixed formatting of ``SyntaxError`` in the monkey patched
  ``TracebackException.format_exception_only()`` method

**1.0.0rc7**

- **BACKWARDS INCOMPATIBLE** Changed ``catch()`` to not wrap an exception in an
  exception group if only one exception arrived at ``catch()`` and it was not matched
  with any handlers. This was to match the behavior of ``except*``.

**1.0.0rc6**

- **BACKWARDS INCOMPATIBLE** Changed ``catch()`` to match the behavior of ``except*``:
  each handler will be called only once per key in the ``handlers`` dictionary, and with
  an exception group as the argument. Handlers now also catch subclasses of the given
  exception types, just like ``except*``.

**1.0.0rc5**

- Patch for ``traceback.TracebackException.format_exception_only()`` (PR by Zac Hatfield-Dodds)

**1.0.0rc4**

- Update `PEP 678`_ support to use ``.add_note()`` and ``__notes__`` (PR by Zac Hatfield-Dodds)

**1.0.0rc3**

- Added message about the number of sub-exceptions

**1.0.0rc2**

- Display and copy ``__note__`` (draft `PEP 678`_) if available (PR by Zac Hatfield-Dodds)

.. _PEP 678: https://www.python.org/dev/peps/pep-0678/

**1.0.0rc1**

- Initial release
