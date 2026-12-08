# EX-NO-7-Implement-DES-Encryption

## Aim:

To use the Data Encryption Standard (DES) algorithm for a practical application, such as securing sensitive data transmission in financial transactions.

## ALGORITHM:

1. DES is based on a symmetric key encryption technique that encrypts data in 64-bit blocks.
2. DES uses a Feistel network structure with 16 rounds of processing for encryption.
3. DES has a 64-bit key, but only 56 bits are used for encryption (the remaining 8 bits are for parity).
4. DES applies initial and final permutations along with 16 rounds of substitution and permutation transformations to produce ciphertext.

## Program:
```
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main() {
int n, i;
srand(time(0));
printf("Enter number of random numbers: ");
scanf("%d", &n);
for (i = 0; i < n; i++)
 printf("%d ", rand());
return 0;
}
```


## Output:
<img width="866" height="333" alt="Screenshot 2026-12-08 205811" src="https://github.com/user-attachments/assets/c38798f3-7a17-4485-b7c8-3b77f23fa43a" />





## Result:
  The program is executed successfully

