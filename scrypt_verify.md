* scrypt_verify(password[], hashed_value[])
  * password - The player's entered password.
  * hashed_value - What was hashed by scrypt_hash.

* Example:
  * ```pawn
    new retval, dest[100];

    retval = scrypt_hash("BobUrUncle", dest);

    printf("[SCRYPT] Password: BobUrUncle | Hash: %s | Retval: %d", dest, retval);
    retval = scrypt_verify("BobUrUncle", dest);
    printf("[SCRYPT VERIFY] Password: BobUrUncle | Hash: %s | Retval: %d", dest, retval);```