# DMsg

Design notes for a decentralized mobile messenger.

## What counts as delivered?

Suppose you send a message while your friend’s phone is offline. Two independent operators agree to hold encrypted copies. The app can now show **Sent**. Only a receipt from one of your friend’s devices changes that to **Delivered**. If 45 days pass without a receipt, you see **Delivery not confirmed**. Messages stay off-chain.

## What happens if you lose your wallet?

Your chat account has its own identity. You can connect a wallet for payments, replace it, or use the app without one. Possession of the wallet alone cannot authorize a new chat device.

## First prototype test

Send a message to an offline phone, disconnect one storage operator, then reconnect the phone. Can it recover the encrypted message from the other operator? Does the sender see **Delivered** only after the phone acknowledges receipt?

DMsg is at the design stage. This test is the next step.
