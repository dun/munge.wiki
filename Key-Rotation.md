**PROPOSED DRAFT**

This draft proposes a mechanism to rotate to a new key within an administrative realm/domain spanning multiple hosts. The underlying key rotation on individual hosts may occur at different times within a given time interval (arbitrarily chosen as 1 day in the example below). The `munged` daemon does not need to be restarted for key rotation to occur. The old key will be automatically disabled afterwards. See [#19](../issues/19).

Rotate from the current key **k0** to a new key **k1** on host **h0**:
1. Set the expiration time of key **k0** such that _k0:valid-end_ = current time **t** + 1 day. This specifies the time interval where both the old and new keys are valid.
1. Create key **k1** such that _k1:valid-start_ < _k0:valid-end_. _k1:valid-start_ is presumed to be the current time, but it could also be a future time when the key would become valid; this would allow the time interval where both keys are valid to be very short.
1. Signal `munged` via `mungekey` to begin the key rotation.
1. Upon receipt of the signal, `munged` reloads its keyring.
1. `munged` identifies **k0** and **k1** as being valid at the current time **t**.
1. `munged` sets a timer to expire **k0** at _k0:valid-end_, at which point **k0** will be disabled.
1. `munged` sets a timer to expire **k1** at _k1:valid-end_, at which point **k1** will be disabled.
1. `munged` encodes new credentials during this time interval with both **k0** and **k1**.
1. At time _k0:valid-end_, `munged` will disable **k0**; new credentials will then be encoded with only **k1**.

Transfer the entire keyring from host **h0** to host **h1**:
1. Copy the keyring to host **h1**.  
   `rsync /etc/munge/munge.keyring h1:/etc/munge/munge.keyring`
1. Signal `munged` on **h1** to reload its keyring.  
   `ssh h1 mungekey --reload`

Transfer **k0** (with the updated expiration time) and **k1** from host **h0** to host **h1**:
1. Obtain the list of keys and their corresponding key IDs (kid).  
   `mungekey --list`
1. Export the old key **k0** with its updated expiration time.  
   `mungekey --export --id <k0:kid> --output munge.keyring.new`
1. Export the new key **k1**.  
   `mungekey --export --id <k1:kid> --output munge.keyring.new --append`
1. Copy the new keys to host **h1**.  
   `rsync munge.keyring.new h1:/etc/munge/munge.keyring.new`
1. Import the new keys.  
   `ssh h1 mungekey --import /etc/munge/munge.keyring.new`
1. Signal `munged` on **h1** to reload its keyring.  
   `ssh h1 mungekey --reload`

Decode a new credential having multiple _data-encryption-key_ packets:
1. If the host has not updated its keyring, it will only have key **k0**. When decoding a new credential, the _k0:data-encryption-key_ packet with **k0** will successfully decode the credential. The _k1:data-encryption-key_ packet is not needed. However, all _data-encryption-key_ packets within the credential should be processed to mitigate potential timing attacks.
1. If the host has updated its keyring, it will have both **k0** and **k1**. When decoding a new credential, the _k0:data-encryption-key_ packet with **k0** will successfully decode the credential. The _k1:data-encryption-key_ packet is not needed. However, all _data-encryption-key_ packets within the credential should be processed to mitigate potential timing attacks.
1. After _k0:valid-end_, **k0** will be disabled. When decoding a new credential, the _k0:data-encryption-key_ packet will fail to decode the credential, but the _k1:data-encryption-key_ packet with **k1** will succeed.

Changes to the key format:
- Addition of _valid-start_ and _valid-end_ 64b timestamps.

Changes to the credential format:
- Addition of the _data-encryption-key_ packet type which may be repeated.
- Change in how the _data-encryption-key_ is computed.

Changes to the client/server protocol:
- Possible addition of the `RELOAD_KEYRING` command to allow `mungekey` to notify `munged` to reload its keyring.

Notes:
1. The overall size of the credential will increase since _data-encryption-key_ can no longer be implicitly derived from the _message-authentication-code_.
1. During the key rotation time interval where multiple keys are valid, the creation of an additional _data-encryption-key_ packet will incur a small overhead in terms of encoding time, credential size, and decoding time. Consequently, the length of this interval should be kept as short as possible (but no shorter!) based on the time required to propagate the new key throughout the administrative domain.
1. The mechanism for `mungekey` to signal `munged` is to be determined. The simplest would be to send a `SIGHUP` to the appropriate `munged` process. The pid could be determined from the advisory lock on the appropriate socket.  But if `SIGHUP` is already being used for something conventional like re-opening the logfile, a separate signaling mechanism may be required. This could be accomplished with the addition of a `RELOAD_KEYRING` command to the client/server protocol.
1. The addition of a protocol command would necessitate changes to `libmunge` to support having `mungekey` signal `munged`.
1. `munged` needs to handle the case where no keys on its keyring are currently valid. The simplest action to take would be to exit, but it should instead remain running so it can be signaled by `mungekey` again to reload its keyring, etc. During this time, requests to encode or decode a credential would return an error to the client.
