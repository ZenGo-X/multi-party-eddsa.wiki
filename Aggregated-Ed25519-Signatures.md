
Simple Ed25519 Signature
========================


We first start by presenting Ed25519 signature algorithm from *[RFC8032](https://tools.ietf.org/html/rfc8032)*  :  

The public parameters are (𝔾, *q*, *B*) where 𝔾 is a group defined by
elliptic curve, *q* is the order of the group and *B* is the generator
of the group. 

To generate a key pair Alice chooses a random secret
*sk* from the field and hashes it using SHA-512 to get an extended-private-key: 

`(1) h=SHA-512(sk) = h[0],h[1],...,h[63] = x'||prefix `

where:

`(2) prefix = h[32],h[33],...h[63] `

`(3) x' = h[0],h[1],...h[31]`  = b<sub>*255*</sub>b<sub>*254*</sub>...b<sub>*2*</sub>b<sub>*1*</sub>b<sub>*0*</sub>

the private key *x* will be *x'* with b<sub>*255*</sub> = 0, b<sub>*254*</sub> = 1 and b<sub>*2*</sub>=b<sub>*1*</sub>=b<sub>*0*</sub>=0. The corresponding Public key *A* will be *A* = xB where B is the generator point.  

To sign on a message M Alice uses the prefix to compute an element *r*: 

`(4) r = SHA-512(h[32],h[33],...,h[63] || M)`

with a corresponding point *R* = r mod*q* B.

using `k = SHA-512(R || A || M) `Alice computes:

`(5) s = r + kx`

and outputs *sig* = (*s*, *R*)

Finally to validate a signature *sig* over a message M using a public key *A* we check equality: 

`(6) 8sB  ?=? 8R + 8kA`



Aggregated Ed25519 Signature
============================

We Based this construction on the work in *[Compact Multi-Signatures for Smaller Blockchains](https://eprint.iacr.org/2018/483.pdf) section 5.1*. The original construction was for Schnorr signatures and ordinary curves. Since Ed25519 is a type of Schnorr signature based on curve25519 we make the appropriate adjustments to the protocol: 


Aggregated Ed25519 signature scheme,
is a set of protocols between *n* parties such that they can jointly
sign a message. The specific protocol we describe uses hash functions
*H*<sub>0</sub>, *H*<sub>1</sub>, *H*<sub>2</sub> : {0, 1}<sup>\*</sup> → ℤ<sub>*q*</sub>.
These hash functions can be constructed from a single SHA-512 using proper
domain separation. The parameters are the same as in the case of single
signer signature: (𝔾, *q*, *G*). 

**Key Generation:** Each party chooses *sk* and computes private key *x* and public key *A* in the same manner as the single signer case (eq. 1,2,3).
  
**Key Aggregation:** This will be the combined public key eventually:  
*apk* ← <img align="middle" src="https://latex.codecogs.com/gif.latex?%24%5Csum_%7Bj%3D1%7D%5E%7Bn%7D"/>*H*<sub>1</sub>(*A*<sub>*j*</sub>, {*A*<sub>1</sub>, ..., *A*<sub>*n*</sub>}) ⋅ *A*<sub>*j*</sub>

**Signing:** Signing is an interactive three round protocol: 
 
*Round 1:* This is a commitment round. Party *i* computes *r*<sub>*i*</sub> using: 

`(7) r = SHA-512(h[32],h[33],...,h[63] || M || z)`

For `z` a random number with 256 bits <sup>1</sup>. and point *R*<sub>*i*</sub> = r<sub>*i*</sub> mod*q* B.

Let
*t*<sub>*i*</sub> ← *H*<sub>2</sub>(*R*<sub>*i*</sub>). Send
*t*<sub>*i*</sub> to all other signers corresponding to
*A*<sub>1</sub>, ..., *A*<sub>*n*</sub> and wait to receive
*t*<sub>*j*</sub> = *H*<sub>2</sub>(*R*<sub>*i*</sub>) from all other
signers *j* ≠ *i*.  

*Round 2:* Send *R*<sub>*i*</sub> to all other signers corresponding to
*A*<sub>*i*</sub>, ..., *A*<sub>*n*</sub> and wait to receive
*R*<sub>*j*</sub> from all other signers *j* ≠ *i*. Check that
*t*<sub>*j*</sub> = *H*<sub>2</sub>(*R*<sub>*j*</sub>) for all
*j* = 1, ..., *n*.  

*Round 3:* each party:  

1.  Compute *apk* - Key Aggregation with public keys
    *A*<sub>*i*</sub>, ..*A*<sub>*n*</sub>.

2.  Compute
    *a*<sub>*i*</sub> = *H*<sub>1</sub>(*A*<sub>*i*</sub>, {*A*<sub>1</sub>, ..., *A*<sub>*n*</sub>}).

3.  Compute *R̂* ← <img align="middle" src="https://latex.codecogs.com/gif.latex?%24%5Csum_%7Bj%3D1%7D%5E%7Bn%7D"/>*R*<sub>*j*</sub>      and
    *k* ← *H*<sub>0</sub>(*R̂*, *apk*, *M*).

4.  Compute
    *s*<sub>*i*</sub> ← *r*<sub>*i*</sub> + *k* ⋅ *x*<sub>*i*</sub> ⋅ *a*<sub>*i*</sub>mod *q*.

5.  Send *s*<sub>*i*</sub> to all other signers and wait to receive
    *s*<sub>*j*</sub> from other signers *j* ≠ *i*.

6.  Compute  *s* ← <img align="middle" src="https://latex.codecogs.com/gif.latex?%24%5Csum_%7Bj%3D1%7D%5E%7Bn%7D"/>*s*<sub>*j*</sub> and output
    (*R̂*, *s*) as the final signature

Validation is the same as in simple Ed25519 (eq. 6). 


<sup>1</sup> Taking equation 4 per the RFC will not work in this case. We would like to thank @evq for pointing this issue and suggested a fix. 