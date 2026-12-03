# Lab-Exercise---12---Elgammal-Algorithm
## Aim
To implement ELGAMAL ALGORITHM
## ALGORITHM
1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.
2. Initialization:
3. Select a large prime p and a primitive root g modulo p (these are public values).
4. The receiver chooses a private key x (a random integer), and computes the corresponding public keyThe security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.
## Program
```
# ElGamal Cryptography Algorithm

# Step 1: Select prime number and generator
p = 23
g = 5

# Step 2: Select private key
x = 6

# Step 3: Calculate public key
y = pow(g, x, p)

print("Public Key:", (p, g, y))
print("Private Key:", x)

# Step 4: Read plaintext message
m = int(input("Enter message (number): "))

# Step 5: Select random integer k
k = 3

# Step 6: Encryption
c1 = pow(g, k, p)

s = pow(y, k, p)

c2 = (m * s) % p

print("Encrypted Message:", (c1, c2))

# Step 7: Decryption
s = pow(c1, x, p)

s_inverse = pow(s, -1, p)

decrypted = (c2 * s_inverse) % p

print("Decrypted Message:", decrypted)
```
## Output
<img width="1917" height="636" alt="image" src="https://github.com/user-attachments/assets/71423865-2155-4093-9d3c-4e131145b85e" />


## Result
The program run successfully.
