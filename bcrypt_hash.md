* bcrypt_hash(password[], dest[], size = sizeof dest, cost = 12)
  * password - The player's entered password.
  * dest - Where the hashed value will be stored.
  * size - How many characters dest can store.
  * cost - The cost of hashing the password (lower for better performance, or just keep it default and actually get better hardware).

* Example:
  * ```pawn
    new retval, dest[100];
    retval = bcrypt_hash("NathanStinks", BCRYPT_COST, dest);

    printf("[BCRYPT] Password: NathanStinks | Hash: %s | Retval: %d", dest, retval);
    retval = bcrypt_verify("NathanStinks", dest);
    printf("[BCRYPT VERIFY] Password: NathanStinks | Hash: %s | Retval: %d", dest, retval);