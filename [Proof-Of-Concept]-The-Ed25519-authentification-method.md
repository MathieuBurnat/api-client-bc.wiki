I have chosen to create my own `Ed25519 authentification method`.
You may ask..
> Why ?

It's simple, the current object `Ed25519` object of `Bigchaindb-driver` doesn't allows to **certify** if the ``public key`` is owned by a specific ``private key``.

This could be a problem if you want to be sure than a transaction's created by a specific `public key`.

In depth, by nature the algorithm `Ed25519` provides the ability of extracting the `origin public key` of a `private key`. Thus it's theoretically possible to certify if a `public key`.


In our case, the API wants to certify if a ``public key`` corresponds to a private key before the creation of a `transaction`. The `transaction` will provided certied elements. If the `original public key` is corrupted by a fake `public key`, every element in the transaction could be also corrupted !

```js
import * as ed from '@noble/ed25519';
import { encode, decode } from 'bs58';

// New POC !!
async proofOfConcept() {
  // Generate random private key
  const privateKey = ed.utils.randomPrivateKey();
  
  // Get the public key referred to the private key
  const publicKey = await ed.getPublicKey(privateKey);

  // Create the keypair by encoding it
  // Encode rule : Uint8Array -> base58
  const encodedKeypair = {
    publicKey: encode(publicKey),
    privateKey: encode(privateKey),
  };

  // encodedKeypair output :
  // {
  //   publicKey: 'FwYyR4DUwC3SqQJYiKdLak2sAi5CVxM4o52cyYe3K5hn',
  //   privateKey: '3vgi6qfxEucZrmCKEqcQ86C25mwiLEoz26HMajwcRjcd'
  // }

  // Verify if the encoded keypair is valid
  console.log(await this.verifyKeypair(encodedKeypair));
  // => true

  // Try to push the transaction
  // If it works well the encoding method is correct
  const event = { content: 'Im in' };
  const product = 'my product';
  return this.createTransaction(event, product, encodedKeypair);
  // 201 win !
}

```
```js
  // Verify the keypair
  async verifyKeypair(keypair) {
    // Not valid if the keypair doesn't contain a publicKey and a privateKey
    if (!keypair.publicKey || !keypair.privateKey) {
      console.log(
        'We are sorry, this keypair is not valid. It must contains a publicKey and a privateKey',
      );
      return false;
    }

    console.log('\n\n -- [ Verify keypair ] --');
    // Verify if the encoded keypair is valid
    // Decode rule : base58 -> Uint8Array
    const decodedKeypair = {
      publicKey: decode(keypair.publicKey),
      privateKey: decode(keypair.privateKey),
    };

    // Verify the publickey
    // Extract the public key from the private key
    // if the extracted public key is not the same than the public key in the keypair, the keypair is not valid !
    const exrtactedPublickey = await ed.getPublicKey(decodedKeypair.privateKey);
    console.log('\n extractedPublickey');
    console.log(exrtactedPublickey);

    if (Buffer.compare(decodedKeypair.publicKey, exrtactedPublickey) !== 0) {
      console.log('The public key does not belong to the private key');
      return false;
    }
    return true;
  }
```


Note : Here we don't verify the elements of the transaction but the transaction itself.