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
            <td>Cardholder verification</td>
            <td>pin()</td>
            <td>NONE/SecureChannel</td>
            <td>PIN verification and authentication token</td>
        </tr>
        <tr>
            <td>Secure session</td>
            <td>session()</td>
            <td>NONE</td>
            <td>Opens secure session</td>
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
            <td>Generate a new phonon (keypair)</td>
        </tr>
        <tr>
            <td>metadata()</td>
            <td>SecureChannel+PIN</td>
            <td>Store phonon metadata</td>
        </tr>
        <tr>
            <td>open()</td>
            <td>SecureChannel+PIN</td>
            <td>Reveal a phonon private key</td>
        </tr>
        <tr>
            <td>verify()</td>
            <td>SecureChannel+PIN</td>
            <td>Prove ownership of phonon</td>
        </tr>
        <tr>
            <td>send()</td>
            <td>SecureChannel+PIN</td>
            <td>Send phonon</td>
        </tr>
        <tr>
            <td>recv()</td>
            <td>SecureChannel+PIN</td>
            <td>Receive phonon</td>
        </tr>
        <tr>
            <td>delete()</td>
            <td>SecureChannel+PIN</td>
            <td>Permanently delete sent or opened phonon</td>
        </tr>
    </tbody>
</table>

## Application lifecycles
- INSTALLED
  - Applet has been installed to the card, resources have been allocated
- INITIALIZED
  - Applet certificate has been loaded
- CONFIGURED
  - Trust anchor loaded. Applet is now usable
- BLOCKED
  - Cardholder verification has been blocked until a PUK is used.
  - MAYBE omitted. See https://github.com/PhononDAO/phonon-card/issues/3
- TERMINATED
  - send() and create() are blocked, only recv(), delete() and open() is possible
  - See https://github.com/PhononDAO/phonon-card/issues/1 for rationale