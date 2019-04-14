## scrypt_hash

* scrypt_hash(password[], dest[], size = sizeof dest, n, r, p)
  * password - The password to be hashed. (Must be 1 char at minimum)
  * dest - Where the hashed password is stored.
  * size - How many characters dest can store.
  * N - The CPU & RAM cost (you should only ever need to modify this value at most)
  * R - RAM cost
  * P - CPU cost

* Example:
  * ```pawn
    new retval, dest[100];

    retval = scrypt_hash("BobUrUncle", dest);

    printf("[SCRYPT] Password: BobUrUncle | Hash: %s | Retval: %d", dest, retval);
    retval = scrypt_verify("BobUrUncle", dest);
    printf("[SCRYPT VERIFY] Password: BobUrUncle | Hash: %s | Retval: %d", dest, retval);```