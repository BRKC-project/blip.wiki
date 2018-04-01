# blip
### In-browser, serverless, nonpersistent messaging.

## Introduction

blip is a messaging platform which aims to mimic the properties of a *private conversation*. The emulated properties are:

* the conversation is private.
* a conversation between N participants doesn't need the participation of X>N parties. 
* the conversation needs the consent of every participating parties.
* messages can be edited and revoked before the information exchange actually happens.
* sender gets informed when the information exchange realizes.

## Design notes

* Channel addresses are public keys. Every message has to get signed by the sender address' private key.
* A stream is a collection of channels grouped by the user interface. A one-to-one private chat is two channels displayed in the same stream. Streams can be freely configured by the client.
* All keys are protected by a master secret. Private keys are only decrypted in RAM and destructed after signing.
* All messages has an expiration time.
* Message sending is a two step process. When a sender wants to send a message it first need to send a *manifest*, basically a "letter of intent" to the receiver. The recipient has to *open* the manifest to reveal its payload. The identity of the recipient is verified on the sender side at the moment of opening and payload delivery happens only after that. The sender node has to be up and running for recipient identity checking. The identity verification of the recipient can be delegated to trusted nodes if necessary.
* Users can create *ID cards* that binds different information to a public key, like name, email etc.

## Technical notes

* Written in JavaScript (Coffee?) and uses WebRTC.
* Uses HTML5 web storage for persistency, so each node can have 5MB of storage which is only used for key and ID card management, chat history and DHT cache.
* The object store is kept in RAM.
* The system punishes rejected manifests and other suspicious behavior.