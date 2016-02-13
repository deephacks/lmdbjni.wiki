* Java application SIGSEGV

The Java API maps pretty well to the native LMDB C API. So it's necessary to understand the native API in order to troubleshoot the cause of a SIGSEGV (happens in some corner case violations) that otherwise may seem like bug. The official [docs](http://symas.com/mdb/doc/group__internal.html) are excellent and very precise. Read it. Many times. Applicable to lmdbjni in every sense. 

* Sporadic exceptions "MDB_BAD_RSLOT: Invalid reuse of reader locktable slot"

Set `Constants.NOTLS` option on `Env.open()`.