# Phonon card commands

<table>
    <thead>
        <tr>
            <th>Lifecycle</th>
            <th>Function</th>
            <th>Command / Message</th>
            <th>Authentication</th>
            <th>Comment</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Generic / always</td>
            <td>Applet state and info</td>
            <td>info()</td>
            <td>NONE</td>
            <td>Returns public key or certificate and state</td>
        </tr>
        <tr>
            <td rowspan=3>Manufacturing</td>
            <td rowspan=3>Initialization</td>
            <td>install()</td>
            <td>GlobalPlatform</td>
            <td>Applet installation</td>
        </tr>
        <tr>
            <td>certify()</td>
            <td>GlobalPlatform</td>
            <td>loads certificate</td>
        </tr>
        <tr>
            <td>anchor()</td>
            <td>GlobalPlatform</td>
            <td>Loads trust root (CA public key for phonon receive)</td>
        </tr>
        <tr>
            <td rowspan=10>Usage</td>
            <td>Secure session</td>
            <td>session()</td>
            <td>NONE</td>
            <td>Opens secure session</td>
        </tr>
        <tr>
            <td>Cardholder verification</td>
            <td>auth()</td>
            <td>NONE/SecureChannel</td>
            <td>PIN verification and authentication token</td>
        </tr>
        <tr>
            <td rowspan=8>Phonon management</td>
            <td>list()</td>
            <td>SecureChannel+PIN</td>
            <td>Lists phonons</td>
        </tr>
        <tr>
            <td>create()</td>
            <td>SecureChannel+PIN</td>
            <td>Generate a new phonon (keypair) (state: SENDABLE)</td>
        </tr>
        <tr>
            <td>metadata()</td>
            <td>SecureChannel+PIN</td>
            <td>Store phonon metadata (state: SENDABLE)</td>
        </tr>
        <tr>
            <td>open()</td>
            <td>SecureChannel+PIN</td>
            <td>Reveal a phonon private key (state: OPENED)</td>
        </tr>
        <tr>
            <td>prove()</td>
            <td>SecureChannel+PIN</td>
            <td>Prove ownership of phonon (state: SENDABLE)</td>
        </tr>
        <tr>
            <td>send()</td>
            <td>SecureChannel+PIN</td>
            <td>Send phonon (state: SENT)</td>
        </tr>
        <tr>
            <td>recv()</td>
            <td>SecureChannel<sup>*</sup>+PIN<sup>*</sup></td>
            <td>Receive phonon. See <a href="https://github.com/PhononDAO/phonon-card/issues/6">https://github.com/PhononDAO/phonon-card/issues/6</a> (state: SENDABLE)</td>
        </tr>
        <tr>
            <td>delete()</td>
            <td>SecureChannel+PIN</td>
            <td>Permanently delete SENT or OPENED phonon</td>
        </tr>
    </tbody>
</table>

# Phonon card assurances
Besides the "traditional" confidentiality and integrity assurances of a secure element, the Phonon card application provides (and Phonon protocol depends upon) two assurances:
- Sender (Alice) will atomically convert a phonon into a phonon transfer package, before revealing the transfer package. The state of the phonon transitions from SENDABLE to SENT before the transfer package is returned. This means that the availability of a transfer package assures that the sender no longer has access to the mentioned phonon. **Phonon become unavailable for sender before transfer package is revealed**
- Receiver (Bob) will atomically store the decrypted phonon transfer package together with storing the counter included in the package. A stored phonon transits to SENDABLE state together with setting the new counter value. As the stored counter value MUST be smaller than the counter in any receivable transfer package, this assures that a transfer package can only be ingested once. **Counter is always stored together with phonon becoming SENDABLE**

These two "ratchets", together with the key derivation scheme scoped for a single phonon transfer between Alice and Bob, provide the assurances needed for _sole ownership_ of a phonon.

# Phonon transfer package key derivation
Confidentiality of the private key is assured by deriving a unique key for a specific transaction. To transfer phonon X (X_pub, X_priv) from Alice (Alice_cert(Alice_pub), Alice_priv) to Bob (Bob_cert(Bob_pub), Bob_priv, card counter C), a key is derived as follows:
- Alice derives a shared secret Z between Alice_priv and Bob_pub: Z = ECDH(Alice_priv, Bob_pub)
- Alice derives a phonon encryption key from Z and transaction details with HKDF: K_aes = HKDF_SHA256(Z, B_pub || X_pub || C)
- Alice encrypts the sensitive part of the phonon X with K_aes: T_cryptogram = AES_enc(K_aes, X_priv)
- Alice signs the transfer package: TP = ECDSA(Alice_priv, MSG(Alice_cert, Bob_pub, X_pub, T_cryptogram, C))
- Applet atomically transitions phonon X to SENT state before revealing the phonon outside of the security boundary of the applet

When receiving the phonon, Bob (and his applet) does:
- verifies the signature of the TP to match the included certificate Alice_cert and the validity of the certificate towards the on-card trust root TRUST_pub
- verifies that the counter C is higher than the on-card counter
- derives shared secret between Alice_pub and Bob_priv: Z = ECDH(Alice_pub, Bob_priv)
- derives phonon encryption key from Z, counter C and transaction details: K_aes = HKDF_SHA256(Z, B_pub || X_pub || C)
- decrypts T_cryptogram of the transfer package: X_priv = AES_dec(K_aes, T_cryptogram)
- verifies that the private key and public key match
- applet atomically stores thew included counter value C and the decrypted phonon private key X_priv with the state SENDABLE

Note: the counter might have a label associated with it ('active' or 'passive'), in which case it will be part of the KDF input data


# Phonon Transfer Package
- Encoded as a CBOR structure ARRAY
- fields:
  1. package version (integer) - 1 for current version
  2. sender certificate (byte string)
  3. encrypted payload (byte string)
  4. plaintext payload (CBOR object, or maybe byte string, possibly containing cbor object?)
  5. transfer parameters (counter, counter label, ...) (CBOR object)
  6. sender signature of all previous elements concatenated as CBOR elements, without array header (byte string)

# Application lifecycles
- **INSTALLED**
  - Applet has been installed to the card, resources have been allocated
- **INITIALIZED**
  - Applet certificate has been loaded
- **CONFIGURED**
  - Trust anchor loaded. Applet is now usable
- BLOCKED
  - Cardholder verification has been blocked until a PUK is used.
  - MAYBE omitted. See https://github.com/PhononDAO/phonon-card/issues/3
- **TERMINATED**
  - send() and create() are blocked, only recv(), delete() and open() is possible
  - See https://github.com/PhononDAO/phonon-card/issues/1 for rationale


# Phonon lifecycles
- SENDABLE - after recv() or create()
- SENT - after send()
- OPENED - after open()

## Phonon descriptor structure
"header" is immutable and generated by card. "metadata" is user-defined. User-defined metadata MUST be a CBOR-encoded binary object. Field names SHOULD be short human-readable strings.
```json
{
   "header": {
      "curve": "secp256k1",
      "pub": "public key point in uncompressed format as binary string"
   },
   "metadata": {
      "foo": "bar",
      "chain": "eth"
   }
}
```
# Protocol rules
- Messages are encoded as CBOR, with constraints. See https://fidoalliance.org/specs/fido-v2.1-ps-20210615/fido-client-to-authenticator-protocol-v2.1-ps-20210615.html#message-encoding
- Messages sent to the card MUST follow the CTAP encoding, while messages from the card MAY use indefinite length encoding. Clients MUST be lenient
- Documentation uses JSON for human-readability
- APDU protocol TBD (single command)
- Secure Channel messaging format TBD (SCP03 semantics with "payload + MAC" with encryption and random challenge)

# Certificate format
- Utilizes CBOR as well for easy on-card parsing
- Includes start and end dates
- Similar to JWT. Encoded as a byte string in other CBOR structures.

```json
{
   "pub": "public key point as byte string",
   "iat": "uint32",
   "exp": "uint32",
   "ver": "int, device firmware version"
}
```

Proposal: `cbor_data || ca_sig(cbor_data)`

# Commands
## info()
Returns the identity and state of card.
```json
{
   "pubkey": "binary",
   "cert": "binary",
   "name": "string",
   "nonce": "binary",
   "counter", "integer or binary?",
}
```
- pubkey: public key of the device, uncompressed point, binary string
- cert: certificate of the device, if initialized. Either pubkey or cert is returned
- name: friendly name of the card ? TODO: is it public?
- nonce: nonce generated by the card and used for secure channel, to mitigate non-ephemeral external key
- counter(s): counter for successful recv()

