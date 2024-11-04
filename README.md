## Introduction

For this assignment, will be asked to answer questions and/or write some code.  Provide complete answers to all written questions:  When asked for examples, be specific.  Submit your answers in a document separate from code.

Include source files for all programs in your submission.  Follow good styling for programming questions and provide complete documentation (comment blocks, inline comments for complicated code, etc.).

The purpose of this assignment is to:

- Research and learn the idea behind cryptography
- Research and learn about symmetric key cryptography
- Research and learn about asymmetric key cryptography
- Practice with asymmetric key cryptography using python

Work on the assignment is to be done with ***your assigned group***.  You are welcome to collaborate with class members, but the submitted assignment must be the work of only your group.

## Background and References

Cryptography (kryptos from the Greek meaning "hidden" and graphein from the Greek meaning "to write") is the practice of securing communication between interested parties.  Mathematically a message 'M' (also known as plain text) consists of some text or other data that needs to be hidden from others when transferred between two trusted end points.  One endpoint converts the message using an encryption function (enc) such that the result is a ciphertext ```enc(M) -> C```.  This ciphertext 'C' is then transferred to the other end point who then uses a decryption function (dec) on the ciphertext to retrieve the plain text ```dec(C) -> M```.  An encryption and description function may also involve a key used in the function.

Its origins can be traced back to antiquity when messages where hidden non-standard hieroglyphs in tombs dating back as far as 1900 BC.  Other famous methods of crytography from history include the Cesar (or shift) cypher were letters in the alphabet are shifted based on an amount known by each communicating party.  For example, a shift of 5 would cause all 'A's in a text message to be converted to 'F's, all 'B's to be converted to 'G's etc.  Here the encryption function (enc) is an advance of the characters in the English alphabet (with a wrap around when the end is reached).  The decryption function is the reverse.  The 'key' is the number of places to advance the characters.  These simpler cryptography methods are much easier to break than today's cryptography algorithms but were effective at the time.

Here are some useful pages to help with understanding cryptography:

- Fortinet What is Cryptography - [https://www.fortinet.com/resources/cyberglossary/what-is-cryptography](https://www.fortinet.com/resources/cyberglossary/what-is-cryptography)
- Geeks for Geeks - Caesar Cipher - [https://www.geeksforgeeks.org/caesar-cipher-in-cryptography/](https://www.geeksforgeeks.org/caesar-cipher-in-cryptography/)
- IBM - A Brief History of Cryptography - [https://www.ibm.com/blog/cryptography-history/](https://www.ibm.com/blog/cryptography-history/)
- How RSA Works [https://www.encryptionconsulting.com/education-center/what-is-rsa/](https://www.encryptionconsulting.com/education-center/what-is-rsa/)

## Project Description

### Cryptography Research

The mathematics and 'art' of cryptography have changed over the course of its lifetime.  There have been several different mechanisms and functions developed for cryptography.

***SUBMISSION REQUIREMENT:*** Research cryptography, then answer the following questions.

- Ciper and Ciper Types
  1. What is meant by a cipher?
  2. What is a stream cipher? Name and describe an encryption and description function for a stream cipher.
  3. What is a "one time pad"?  How is it useful in a cryptography?  What is at least one disadvantage of a "one time pad"?
  4. What is a block cipher? Name and describe an encryption and description function for a block cipher.
  5. How does a block cipher differ from a stream cipher?
  6. What is cipher block chaining?  Why is it often used in a block cipher?  What is a disadvantage of block chaining?
- Computational Infeasibility
  1. What does it mean for something to be computationally infeasible?
  2. Give an example where allowing an attacker to know both the plain text AND ciphertext would not cause a security problem?

### Symmetric Key Cryptography

One of the two main forms of cryptography is symmetric key.  In this form the encryption and decryption functions require the corresponding plain text or ciphertext along with a key (K), however the same key is used for both the encryption and decryption function.  For example:

- Encryption of message M - ```enc(M, K) -> C```
- Decryption of ciphertext C - ```dec(C, K) -> M```

***SUBMISSION REQUIREMENT:*** Research symmetric key cryptography, then answer the following questions.

1. Find one symmetric key cryptography algorithm.
   - What is its name?
   - Describe the encryption and decryption function?
     - Is it a stream cipher or block cipher?
     - Does it use chaining?
     - What other interesting characteristics or methods does it use?
   - What is an advantage of the algorithm over others?
   - What is a disadvantage of the algorithm over others?
2. What is one advantage and disadvantage of symmetric key cryptography?
3. Describe key exchange in a general sense?
   - Name and describe one algorithm for key exchange?
   - Why is key exchange difficult?

### Asymmetric (Public/Private) Key Cryptography

The second of the two main forms of cryptography is asymmetric (i.e. public/private) key cryptography.   In this form, the encryption and decryption functions require the corresponding plain text or ciphertext along with a key, however a different key is used for encryption than is used for decryption.  For example:

- Encryption of a message M - ```enc(M, K1) -> C```
- Decryption of ciphertext C - ``` dec(C, K2) -> M```
- ***NOTE*** ```K1 != K2```

***SUBMISSION REQUIREMENT:*** Research asymmetric key cryptography, then answer the following questions.

1. Find one asymmetric key cryptography algorithm other than RSA (RSA will be covered in more detail in a later section).
   - What is its name?
   - Describe the encryption and decryption function?
     - Is it a stream cipher or block cipher?
     - Does it use chaining?
     - What other interesting characteristics or methods does it use?
   - What is an advantage of the algorithm over others?
   - What is a disadvantage of the algorithm over others?
2. What is one advantage and disadvantage of asymmetric key cryptography?
3. What is meant by "key exchange"?  What is one method for key exchange?  Include an example in your description.
4. What is a digital signature?  How is asymmetric cryptography used to create a digital signature?

### Crytography Attacks

While it can be proven that many cryptography algorithms are secure by today's computation methods, even having strong encryption and decryption functions does not mean the entire system (including key exchange and message exchange) is secure.  As such, security breaches brought about through different attacks exist.  Methods for attacks on cryptography are often called 'vectors'.

There are several different goals of an attacker against a cryptographic system.  One goal of an attack against a cryptographic algorithm is to obtain the plain text from a given ciphertext.  Other goals might be to figure out what the key(s) are, or even cause other damage without even knowing the plain text or the key.

***SUBMISSION REQUIREMENT:*** Research cryptography attack vectors, then answer the following.

1. What is a man-in-the middle attack?  Provide an example.
2. What is a replay attack?  Provide an example.

There are six main types of crytography attack vectors:

1. Brute Force Attack
2. Ciphertext Only Attack
3. Chosen Plain Text Attack
4. Chosen Ciphertext Attack
5. Known Plain Text Attack
6. Key and Algorithm Attack

For ***each*** attack:
1. Describe the attack in your own words
2. Provide an example of how the attack could be used
3. Describe how it is not always a feasible attack vector
4. Describe when it would be a useful attack vector

### Working With RSA Crytography

RSA is an asymmetric key crypto system designed by Rivest, Shamir, and Adleman.  The security of the system relies on the fact that it is computationally difficult to factor large numbers.  In this section you will work with the RSA algorithm to generate a public key, a private key, encrypt a message with the public key and decrypt the message with the private key.

A typical use of RSA usually employs a 2048-bit or 4096-bit key.  To make the numbers relatively simple, we'll be using 8-bit keys.

***NOTE***: Keys of 8 bits are very insecure, do not use keys this small in practice.

***SUBMISSION REQUIREMENT:*** Research RSA and the process to generate keys, encrypt a message, and decrypt a ciphertext.  Provide 3 resources that you found interesting.

#### Key Generation

In this section you, and one of your lab partners will play the role of "Alice" and "Bob" to generate public/private keys in RSA, encrypt a message, decrypt the ciphertext, and verify that it is correct.

Recall that to generate a public/private key pair requires several numbers.

- ```e```, the exponent.  Typically, this number is 65537 (a large prime), but for this exercise we'll use a much smaller prime number -> 17
- ```p``` and ```q```, two prime numbers such that ```(p-1)``` and ```(q-1)``` are co-prime to ```e```.

***INDIVIDUAL SUBMISSION REQUIREMENT:*** ***EACH*** member of your group should perform the following steps.  Using python or some other random number generator, create two 8-bit numbers (i.e. <= 255), that are co-prime to 17.  For a number to be co-prime the greatest common divisor (GCD) of ```p-1``` and ```e``` must be exactly equal to 1 (e.g. ```gcd(p-1, e) = 1```).

- Perform the role of Bob
  - Record your values for ```p``` and ```q```.
  - Compute ```n = p * q```.  Record your value of ```n```.
  - Compute ```z = (p-1) * (q-1)```.  Record your value of ```z```.
  - Compute ```d``` (the decryption exponent).  Such that ```(e * d) mod z = 1```.  You can do this either through brute force checking of all values from 1 to ```z``` or some other method.  Record what method you used ***AND*** your computed value for ```d```.
  - Your public key is ```(e, n)```, your private key is ```(d, n)``` (keep this key private)
- Provide your public to a member of your group and ask them to encrypt a message to send to you.
- The member who received your public key should perform the role of Alice and pick a message (a number < ```n```) to encrypt by performing ```c = m^e mod n``` and giving you ```c```.
- Wait until you receive a ciphertext (c) message from them and then compute ```m = c^d mod n```.  Record your ```c``` and decrypted ```m``` here.

#### Programming RSA and Breaking Private Keys

In this exercise you will write a python script to generate RSA public/private key pairs as well as attempt to break a private key by brute force factoring of ```n```.

1. The file [src/rsa.py](src/rsa.py) contains a template that will need to be extended to add functionality for RSA key creation, CRC checking, and key breaking.

2. Read through the provided functions and ask your instructor if there is anything you do not understand.

3. Design and code the functionality for the functions ```create_keys```, ```apply_key```, and ```break_key```.<br/><br/>
   - See the documentation for these functions in the rsa.py template.
   - Complete your design as a team, then divide up the work for the most challenging function among the members of the team.
   - Implement Euclid's Extended Algorithm for finding d (pseudocode below).

4. Edit the header of the file to include your team members' names.

5. Complete the script

6. Test your script:
   1. Bob: Run the program and create a public/private key pair.  Deliver the public key to Alice. 
   2. Alice: Create a secret message. Encrypt it with Bob's public key using the ```encrypt_message``` option of the program. Supply Bob and Trudy with the encrypted message. 
   3. Bob: Run the program with the ```decrypt_message``` option to read Alice's secret message using your private key. 
   4. Trudy: Run the program with the ```break_key``` option to read Alice's secret message using only the public key.

***NOTE:*** Your ```break_key``` function should run in under 1 second.  If it takes longer to run, seek a solution with lower runtime complexity.

#### Euclid's Extended Algorithm

Euclid's extended algorithm can be expressed in pseudocode as

```text
function inverse(a, n)
    t := 0
    r := n
    newt := 1    
    newr := a    
    while newr ≠ 0
        quotient := r div newr
        (t, newt) := (newt, t - quotient * newt) 
        (r, newr) := (newr, r - quotient * newr)
    if r > 1 then return "a is not invertible"
    if t < 0 then t := t + n
    return t
```

This code solves the equation: ```(a * t) mod n == 1``` for ```t```.

***NOTE:*** The ```div``` must be integer division.

***NOTE:*** This pseudocode uses tuple assignment to avoid needing temporary variables for swaps in the heart of the algorithm.

Consider using this algorithm as a method for finding ```d``` once you have computed ```z```.

You can check that it is working correctly by confirming that ```(e * d) mod z == 1``` with the value for ```d``` it returns.

Source: [Wikipedia:Extended Euclidean algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm)

#### RSA Checksums

In this exercise, we will pretend that we are using enough bits so that ```break_key``` is ineffective.  Nevertheless, because we use a non-cryptographic hash, Alice can forge a message to look like the one Bob signed with his public key.

***SUBMISSION REQUIREMENT:***

Bob: Run the program with the ```compute_checksum``` option to create an encrypted checksum for the message "Bob owes Trudy $100.99". Save the public & private keys, as well as the encrypted checksum for your records. Provide Alice and Trudy with the public key. Provide Trudy with the plain-text message and the encrypted checksum.

Trudy: Create a message that results in the same checksum as Bob's message, but implies that Bob owes a larger amount of money.

***HINT:*** If you rearrange the characters in the string, how does that change the checksum? Supply Alice with the forged message and the encrypted checksum that Bob gave you.

Alice: Check Trudy's message using the ```verify_checksum``` option of the program. Does it check out OK? If not, Trudy should keep trying.

As a team: Explain in your final comments how Trudy can be prevented from performing this trick in a real application. (Suppose Alice is the bank responsible for transferring the money from Bob to Trudy, and note that Trudy did not use ```break_key```)

## Deliverables

When you are ready to submit your assignment prepare your repository:

- Make sure your name, assignment name, and section number are in comments on ALL submitted files.
- Make sure you have completed all activities and answered all questions.
- Make sure you cite your sources for all research.
- Make sure your assignment code is commented thoroughly.
- Include in your submission, a set of suggestions for improvement and/or what you enjoyed about this assignment.
- Make sure all files are committed and pushed to the main branch of your repository.

***NOTE***: Do not forget to 'add', 'commit', and 'push' all new files and changes to your repository before submitting.

### Additional Submission Notes

If/when using resources from material outside what was presented in class (e.g., Google search, Stack Overflow, etc.) document the resource used in your submission.  Include exact URLs for web pages where appropriate.

NOTE: Sources that are not original research and/or unreliable sources are not to be used.  For example:

- Wikipedia is not a reliable source, nor does it present original research: [https://en.wikipedia.org/wiki/Wikipedia:Wikipedia_is_not_a_reliable_source](https://en.wikipedia.org/wiki/Wikipedia:Wikipedia_is_not_a_reliable_source)
- ChatGPT is not a reliable source: [https://thecodebytes.com/is-chatgpt-reliable-heres-why-its-not/](https://thecodebytes.com/is-chatgpt-reliable-heres-why-its-not/)

For more information, please see the [MSOE CS Code of Conduct](https://msoe.s3.amazonaws.com/files/resources/swecsc-computing-code-of-conduct.pdf).

To submit, copy the URL for your repository and submit the link to Canvas.

## Grading Criteria

- (5 Points) Submitted files follow submission guidelines
    - Only the requested files were submitted
    - Files are contain name, assignment, section
    - Sources outside of course material are cited
- (5 Points) Suggestions
    - List of suggestions for improvement and/or what you enjoyed about this assignment
- (5 Points) Code Structure 
  - Readable code/file structure 
  - Code is well documented
- (15 Points) Cryptography Research
- (15 Points) Symmetric Key Cryptography
- (15 Points) Asymmetric (Public/Private) Key Cryptography
- (15 Points) Crytography Attacks
- (25 Points) Working With RSA Crytography
  - Key Generation
  - Programming RSA and Breaking Private Keys
  - RSA Checksums