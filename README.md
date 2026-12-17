# DMsg

**A design for a decentralized mobile messenger · Protocol draft 0.1**

I want to be able to lose my wallet and still message a friend to say what happened. That is why DMsg gives each user a chat identity of their own. Connecting a wallet is optional. Replacing it has no effect on who can read messages or add a device.

The other question behind DMsg is what a phone can promise when the person on the other end is offline. Two storage operators can promise to keep a message. Only a recipient's device can confirm it arrived.

**Project status** — This repository describes a proposed protocol. The first milestone is a two-phone experiment with two independent storage operators. There is no working client or deployed network yet.

[Walkthrough](#a-message-from-alex-to-sam) · [Architecture](#architecture) · [Identity](#identity-and-devices) · [Delivery](#delivery-rules) · [Protocol](#protocol-objects) · [Payments](#optional-payments) · [Privacy](#privacy-and-failure-modes) · [Prototype](#prototype-test-plan)

## A message from Alex to Sam

Sam's phone is in airplane mode. Alex sends “Meet at the library at six?”

1. Alex's phone saves the message locally, assigns a random message ID and encrypts it for Sam's authorized device. Alex sees **Sending**.
2. The phone submits the encrypted envelope to two independently operated mailboxes. Each returns a signed commitment covering the same envelope and expiry time.
3. Alex's phone checks both commitments and changes the status to **Sent**. Sam's phone is still offline.
4. One operator goes down. When Sam gets back online, the phone finds the envelope at the other mailbox, authenticates it, decrypts it and saves it locally.
5. Sam's phone signs a receipt and sends it back through the network. Once Alex's phone verifies it, the status becomes **Delivered**. Sam may still be looking at the lock screen.

If Alex goes offline after step 3, Sam can still receive the message. Alex's screen catches up when the phone reconnects and retrieves the receipt.

## Architecture

The core design fixes four rules. Chat identity is independent of payments, message contents stay off-chain, **Sent** requires two independent storage commitments, and **Delivered** requires a device receipt. The remaining details below are proposed choices for the first prototype.

| Component | Responsibility | What it can establish |
| --- | --- | --- |
| Sender's app | Keeps local history, encrypts messages, verifies commitments and receipts | Which evidence exists for each outgoing message |
| Recipient's app | Fetches, authenticates, decrypts and stores messages | Whether an authorized device saved a particular message |
| Storage operators A and B | Hold encrypted envelopes temporarily, answer fetch requests and relay receipts | Each operator's own promise to retain a copy |
| Contact record | Lists authorized device keys, mailbox routes and a version number | Which devices the account authorized at the recorded version |
| Optional wallet | Reviews and signs a payment separately | Approval of that payment under the wallet's rules |

Each operator holds a complete encrypted copy. That lets a phone recover the message from either operator alone. It also doubles the minimum storage cost. A signed commitment is evidence of a promise. An operator can still lose data or refuse to serve it.

### How contacts find each other

For the first prototype, two people exchange a contact card in person using a QR code. The card contains the chat identity's public key, a signed device list and routes to two mailboxes. Scanning it gives the app a key to check future updates against. A contact who receives a card through another channel can compare fingerprints with its owner.

This first version avoids a global username directory. Finding a stranger by name, rotating mailbox addresses and distributing contact updates at scale remain open design questions.

## Identity and devices

On signup, the app creates a chat identity and enrolls the first phone. The prototype keeps the private identity material on that phone. Each device has its own keys for messaging and signing receipts. Storage operators receive only the information needed to handle their mailboxes.

- **Add a phone.** The new phone presents its public keys and a fresh pairing challenge. The owner approves the request on the primary phone. The primary phone signs a new version of the device list and shares it with contacts.
- **Remove a phone.** Publish a newer signed list without that device. Contacts that have received the update stop encrypting new messages for it. Copies already downloaded to a lost device may remain accessible.
- **Replace a wallet.** Disconnect the old wallet and connect another one. Neither operation can change the device list.
- **Lose the only phone.** The prototype has no automatic recovery path. A user who loses the only identity key must create a new identity and reverify it with contacts. A recovery design needs its own threat review.

The two-phone experiment starts with one device per account. For multiple recipient devices, the proposed rule is to encrypt for each authorized device and accept the first valid receipt. The app must distinguish delivery to one device from synchronization across every device. Handling a device revoked while a message is in flight remains an open question.

## Delivery rules

The proposed delivery window starts when the sender creates the envelope. Retries keep the original deadline, 45 days later.

| What the sender sees | Required evidence | What happens next |
| --- | --- | --- |
| Sending | A local outgoing message exists | Try both operators and retain any valid commitment |
| Sent | Two distinct approved operators signed commitments for the same envelope through its deadline | Wait for a recipient receipt |
| Delivered | An authorized recipient device signed a matching receipt after saving the message | Stop sending retries and request cleanup |
| Delivery not confirmed | The deadline passed without a verified receipt | Stop retries, retain the local entry and allow a deliberate resend |

**If only one operator answers**, keep the message in Sending. Retry with increasing delays and show the user that a second copy is still pending. Two replies from the same operator count once.

**If the receipt arrives first**, go straight to Delivered. A recipient may fetch from the first mailbox before the second operator responds. A later storage commitment cannot move the status backwards.

**If the receipt gets lost**, Sam may already have the message. A repeat fetch should prompt Sam's phone to resend the same receipt without showing a second chat bubble. After expiry, the proposed UI accepts a late, valid receipt for a retained local entry and updates it to Delivered. This rule needs testing with delayed clocks and intermittent connections.

**If a user taps resend after expiry**, issue a fresh ID and show it as a new message. The original may have reached the other phone.

### Retention and deletion

Each mailbox should stop serving the envelope at expiry or after a verified cleanup request. Cleanup is best effort. It cannot erase a copy retained by a dishonest operator. The sender and recipient manage their own local histories separately. The 45-day deadline applies to network delivery, not to how long either person keeps a conversation.

## Protocol objects

These are logical fields for a prototype. Serialization, key formats and signature algorithms are still open. No production cryptographic specification is implied.

| Object | Proposed fields | Receiver checks |
| --- | --- | --- |
| Contact card | Identity key, device keys, routes, version, identity signature | Trusted fingerprint, valid signature and monotonic version |
| Envelope | Random ID, mailbox token, encrypted payload, creation time, expiry, return route | Intended recipient, authenticated payload, unexpired window and duplicate ID |
| Storage commitment | Operator ID, envelope digest, retention deadline, operator signature | Known operator, matching digest, sufficient retention and distinct operator ownership |
| Device receipt | Message ID, envelope digest, recipient device ID, device signature | Matching outgoing entry, valid signature and authorized key |

The sender stores the outgoing entry and its evidence together. The recipient saves the incoming message and a pending receipt in one local transaction. If the app crashes after saving but before replying, it can resume the receipt queue on restart. Repeated requests with the same ID and digest are safe to acknowledge. Reuse of an ID with different content triggers a conflict.

### Example event trace

| Time | Event | Alex's screen |
| --- | --- | --- |
| 17:01:00 | Alex taps Send | Sending |
| 17:01:01 | Operator A accepts the envelope | Sending |
| 17:01:03 | Operator B accepts the same envelope | Sent |
| 17:04:00 | Operator A disconnects | Sent |
| 17:12:00 | Sam saves the copy from B | Sent |
| 17:12:02 | Alex verifies Sam's receipt | Delivered |

The times illustrate event ordering. Measuring actual latency is part of the prototype.

## Optional payments

A conversation works before either person connects a wallet. To request a payment, the recipient shares a payment destination, network, asset and amount inside an authenticated message. The sender reviews those fields in the wallet and chooses whether to sign. The wallet submits the transaction. A transaction reference can then travel back through the chat.

The app tracks the message and the payment separately. A delivered payment request can remain unpaid. A payment can settle while the recipient's phone is offline. The client would check the selected network's settlement rules before displaying a confirmed payment. A chat message alone cannot establish settlement.

Public transactions can reveal relationships between addresses. A payment may link a pseudonymous chat to activity outside DMsg. Network selection, fees, settlement thresholds and address verification still need decisions.

## Privacy and failure modes

The goal is to keep message contents readable only by the intended participants. A prototype should use an established, reviewed end-to-end messaging protocol and a maintained implementation. Protocol selection, key rotation and device compromise recovery remain open.

| Failure or threat | Proposed behavior | Remaining exposure |
| --- | --- | --- |
| One operator disappears after Sent | Fetch the other copy | Both operators could share an infrastructure failure |
| Both operators discard the message | Keep waiting for evidence until expiry | Signed commitments cannot restore lost data |
| An operator fabricates a receipt | Reject it unless an authorized device signed it | A compromised device can sign misleading receipts |
| A mailbox replays an envelope | Match ID and digest, display once and retry the receipt | Replays can still consume bandwidth |
| An observer watches traffic | Keep contents encrypted and use opaque mailbox tokens | Timing, IP addresses and envelope sizes may reveal relationships |
| A wallet is stolen | Keep device enrollment under the chat identity | Funds controlled by the stolen wallet remain at risk |
| A phone is compromised | Revoke the device and update contacts | History already available on the phone may be exposed |

Two different operator IDs do not prove independent ownership. The first experiment uses two separately administered services. A public network would need a way to evaluate common ownership, limit spam and pay for storage. DMsg makes no guarantee of complete anonymity.

## Prototype test plan

Start with two phones, two independently controlled mailbox services, and a test clock that can advance through the delivery window. Use fictional contacts. Log event times, opaque test IDs and status transitions. Keep plaintext, private keys and payment credentials out of diagnostic logs.

| Test | Procedure | Pass condition |
| --- | --- | --- |
| Offline delivery | Disconnect Sam, send from Alex, collect both commitments, stop A and reconnect Sam | Sam gets one copy from B. Alex sees Delivered only after verifying the receipt |
| Missing replica | Keep B offline and replay A's commitment twice while Sam is offline | Alex stays in Sending |
| Early receipt | Delay B and let Sam fetch from A | Delivered appears immediately and persists when B replies |
| Crash recovery | Stop Sam's app after the local save and before receipt transmission | Restart sends the receipt once logically and preserves one chat bubble |
| Wrong signature | Substitute a receipt signed by an unrelated phone | Alex's status stays unchanged |
| Expiry | Suppress receipts and advance the clock past day 45 | Retries end, the status changes to Delivery not confirmed and local history remains |
| Late receipt | Deliver a valid queued receipt after expiry | The original entry updates without creating another message |
| Wallet isolation | Disconnect a wallet and attempt device enrollment using only its signature | Chat still works and enrollment fails |

The first result worth publishing is a trace of the offline delivery test showing exactly when each phone changed state. All tests above are planned. No prototype results have been collected.
