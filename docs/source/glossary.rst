Glossary
========

Generic types
*************

.. glossary::

   Generic class
      A class defined with one or more type parameters. For example,
      ``dict`` has two parameters, one for keys and one for values.

   Type parameter
      A placeholder in a generic definition. In ``class Box(Generic[T])``,
      the type variable ``T`` is the type parameter of ``Box``.

   Type argument
      A type supplied for a parameter. In ``Box[int]``, the argument
      for ``T`` is ``int``.

   Specialization
      Supplying type arguments to a generic type. Both ``Box[int]`` and
      ``Box[T]`` are parameterized. The former fixes the item type, while
      the latter still depends on ``T``. Writing just ``Box`` leaves the
      argument unspecified.

   Bounded type variable
      A type variable with an upper bound. For example,
      ``TypeVar("T", bound=str)`` allows ``str`` and its subclasses.
      A function returning ``T`` can preserve the specific subclass of
      its argument. See :ref:`type-variable-upper-bound`.

   Constrained type variable
      A type variable restricted to one of a set of choices. For example,
      ``TypeVar("S", str, bytes)`` resolves to either ``str`` or ``bytes``.
      A subclass of ``str`` is promoted to ``str`` when solving for ``S``.
      See :ref:`value-constrained-type-variables`.
