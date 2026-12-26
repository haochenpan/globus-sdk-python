Fixed
-----

- API errors, such as ``AuthAPIError``, can now be unpickled. Without this, an
  error in a worker of ``multiprocessing.Pool`` made the pool hang. (:pr:`NUMBER`)
