* Java application SIGSEGV

The API is likely used incorrectly. The official [docs](http://symas.com/mdb/doc/group__internal.html) are excellent and very precise. Read it. Many times. Applicable to lmdbjni in every sense. 

* Sporadic exceptions "MDB_BAD_RSLOT: Invalid reuse of reader locktable slot"

Set `Constants.NOTLS` option on `Env.open()`.