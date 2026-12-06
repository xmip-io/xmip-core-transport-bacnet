# xmip-core-transport-bacnet

BACnet/IP (Building Automation and Control networks over IP, ASHRAE 135 Annex J): one network protocol data unit (NPDU), framed by its BACnet Virtual Link Control (BVLC) header in one User Datagram Protocol (UDP) datagram, is one Stream. A Receive Location binds a socket, `0.0.0.0:47808` the standard port, and takes each NPDU whole; a Send Location sends one as Original-Unicast, or Original-Broadcast where `broadcast` says so. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A Receive Location's open binds its socket and keeps it (`transport::kept::Kept`). Sends share one kept socket per address family (`transport::sender::Sender`). A datagram holds 1497 bytes at most, header included (`MAX_DATAGRAM`); a larger NPDU is refused before the wire. The origin URI carries what the frame knew, `bacnet://<peer>?function=0a`. Objects, properties and services are a contract's business.

The loopback's far end takes NPDUs until one shorter than a full one closes the Stream, as a segmented message's last segment is the one not full; the near end follows a full last NPDU with an empty one.

## Acknowledgement

A confirmed request's client is answered after the whole receive cycle. The transport reads the NPDU's network header and the application protocol data unit's first bytes, no further (`confirmed`). A confirmed request in one segment waits for its answer:

- **Accepted**: a Simple-ACK.
- **Refused**: an answer the client does not send again (ASHRAE 135 clauses 18 and 20.1). An Error (class `services`, code `service-request-denied`) for a client not identified or not permitted; a Reject (reason `inconsistent-parameters`) for content refused.
- **Failed**: an Error (class `resources`, code `other`), after which the client may send it again.

A routed request is answered back through its router. Everything else, an unconfirmed request, a broadcast or a segmented request, has nobody waiting on an answer and is at most once (`AT_MOST_ONCE`).

## Security

- **The wire.** In the clear, both ways: UDP datagrams.
- **What it presents.** Nothing. A Location naming a secret is refused as its node starts.
- **Not spoken yet.** BACnet Secure Connect, BACnet over WebSocket connections that Transport Layer Security (TLS) protects (open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `bacnet`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration).

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `broadcast` | send | optional, unicast | Original-Broadcast in place of Original-Unicast |
| `timeout` | receive | optional | a receive's wait for a datagram, unbounded by default |

## Not built yet

- Foreign-device registration and the broadcast management device's tables: addressing, for the routing capability.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
