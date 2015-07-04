The cart code lives in `saleor.cart`.

There are two implementations of the cart object:


`SessionCart`
=============

This is the version that gets serialized into the user's session. It contains just enough information to display cart contents on every page without executing any database queries. At times it may be inaccurate if prices or item availability change but it should not matter as checkout depends on the full representation of the cart.


`Cart`
======

This is the full cart API. It can be reconstructed from a `SessionCart` but doing so may be costly as the database is involved.