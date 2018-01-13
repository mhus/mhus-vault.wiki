Cherry-Vault is a server to store and manage secrets.

It stores all secrets as encoded content. Only clients with the correct private key are able to access the secrets. In this way it's not possible to compromise the existing database.

The server is accessible by a rest api.

## Structure

Passwords will be saved for different targets. Every target is configured with encryption algorithm and public key (if needed). Every target should refer to a client application.

To address more then one client they are grouped. A group consists of a set of targets. At creation time a group will be referenced creating a bundle of target definitions.

Additional a shadow group can be defined. The specified targets will be processed for every creation of a password dataset.

## User accounts

Every user is configured with a set of private keys for incoming data and one public key for outgoing data. All secret data will be encrypted.

## Target configuration

To create a password a password generator must be specified. The implementation is pluggable.

A ordered list of processors are defined to work with the secret before it will be stored.




