Welcome to the blip wiki!

* Written in JavaScript (Coffee?) and uses WebRTC.
* Uses HTML5 web storage, so each node can have 5MB of persistent storage used for key storage, chat and DHT topology cache.
* All keys protected with a master secret. Private keys are only decrypted in RAM and destructed after signing.
* Object store is in RAM.
* All messages has an expiration time.
* All messages has to be opened to get delivered. The identity of the recipient is verified on the sender side at the moment of opening. The sender node has to be up and running for recipient identity checking. The identity verification can be delegated to trusted nodes if necessary.
*