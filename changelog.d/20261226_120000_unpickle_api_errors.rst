Fixed
-----

- API errors, such as ``AuthAPIError``, can now be unpickled. Without this, an
  error in a worker of ``multiprocessing.Pool`` made the pool hang. (:pr:`NUMBER`)

- A copied or unpickled ``GlobusTimeoutError``, ``GlobusConnectionTimeoutError`` or
  ``GlobusConnectionError`` keeps its class. It became a plain ``NetworkError``.
  (:pr:`NUMBER`)
