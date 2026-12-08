# EX-NO-12-ELGAMAL-ALGORITHM
6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```
#include <stdio.h>

long long power(long long b, long long e, long long p)
{
    long long r = 1;
    while (e > 0) {
        r = (r * b) % p;
        b = (b * b) % p;
        e /= 2;
    }
    return r;
}

int main()
{
    long long p, g, x, y, m, k, c1, c2, d;

    printf("Enter prime number: ");
    scanf("%lld", &p);

    printf("Enter generator: ");
    scanf("%lld", &g);

    printf("Enter private key: ");
    scanf("%lld", &x);

    y = power(g, x, p);
    printf("Public key: %lld\n", y);

    printf("Enter message: ");
    scanf("%lld", &m);

    printf("Enter random number k: ");
    scanf("%lld", &k);

    c1 = power(g, k, p);
    c2 = (m * power(y, k, p)) % p;

    printf("Encrypted message: (%lld, %lld)\n", c1, c2);

    d = (c2 * power(c1, p - 1 - x, p)) % p;

    printf("Decrypted message: %lld\n", d);

    return 0;
}
```

## Output:


<img width="1367" height="548" alt="image" src="https://github.com/user-attachments/assets/616a661b-df8e-4c3c-9387-71cb618855fe" />


## Result:

The program is executed successfully.
