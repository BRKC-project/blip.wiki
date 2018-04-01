# blip
### In-browser, serverless, nonpersistent messaging.

## Introduction

blip is a messaging platform which aims to mimic the properties of a *private conversation*. The emulated properties are:

* the conversation is private.
* the conversation needs consent from every participating parties.
* messages can be edited and revoked before the information exchange actually happens.
* sender gets informed when the information exchange realizes.

## Design notes

* Written in JavaScript (Coffee?) and uses WebRTC.
* Uses HTML5 web storage for persistency, so each node can have 5MB of storage used for key management, chat history and DHT cache.
* All keys are protected by a master secret. Private keys are only decrypted in RAM and destructed after signing.
* Object store is in RAM.
* All messages has an expiration time.
* All messages has to get *opened* to reveal its payload. The identity of the recipient is verified on the sender side at the moment of opening. The sender node has to be up and running for recipient identity checking. The identity verification can be delegated to trusted nodes if necessary.
* The user ID's are public keys. Every message has to get signed by the sender's private key.
* Users can create *ID cards* that binds different information to a public key, like name, email etc.
* The system 