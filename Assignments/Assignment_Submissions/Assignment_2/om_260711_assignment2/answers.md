# Part A

## Question 1

Temporal locality is when a memory location is accessed repeatedly. Spacial locality is when memory
locations near each other are accessed together. An example of both below is:
```cpp
int sum = 0;
for (size_t i = 0; i < arr.size(); i++) {
    sum += arr[i];
}
```
In this code, `sum` and `i` are accessed repeatedly (temporal locality), and `arr[i]`s are accessed
in sequence (spacial locality).

## Question 2

A cold miss happens when the value stored in the cache is invalid. A conflict miss happens when the
value stored in the cache is of a different address.

## Question 3

We need a valid bit to prevent false positive cache hits. For example, without a valid bit, if upon
startup, a program queries a memory location not yet written to cache, it returns a junk value. This
is obviously bad.


# Part B

| Address | Binary       | Tag     | Index   | Line    |
|--------:|-------------:|--------:|--------:|--------:|
|    0x47 |   0b01000111 |     0x4 |     0x7 |     0x7 |
|    0xA2 |   0b10100010 |     0xA |     0x2 |     0x2 |
|    0x1F |   0b00011111 |     0x1 |     0xF |     0xF |
|    0xE5 |   0b11100101 |     0xE |     0x5 |     0x5 |


# Part C

| # | Addr | Tag . Index | Line Before Access | Result         | What Happens |
|---|------|-------------|--------------------|----------------|--------------|
| 1 | 0x14 | 0x1     0x4 |               Junk |      Cold Miss |    #####     |
| 2 | 0x24 | 0x2     0x4 |      Value in 0x14 |  Conflict Miss |   #     #    |
| 3 | 0x14 | 0x1     0x4 |      Value in 0x24 |  Conflict Miss |   #     #    |
| 4 | 0x15 | 0x1     0x5 |               Junk |      Cold Miss |       ##     |
| 5 | 0x15 | 0x1     0x5 |      Value in 0x15 |      Cache Hit |      #       |
| 6 | 0x34 | 0x3     0x4 |      Value in 0x14 |  Conflict Miss |              |
| 7 | 0x14 | 0x1     0x4 |      Value in 0x34 |  Conflict Miss |      #       |

Hits:               1
Cold Misses:        2
Conflict Misses:    4

Hit Rate:   1/7


# Part D

## Question 1

One cache line holds the valid bit (1), the tag (4), and the value (32) = 37 bits

## Question 2

The tag is now 3 bits and the index is 5 bits. The new size of one line is 36 bits, but the size of
the cache increases to 36*32 = 1152 bits

## Question 3

8 addresses share each line.


# Part E

## Question 1

There will be zero hits. Both addresses live in line 0x3, but the tag will always conflict, then
change, leading to a miss each time.

## Question 2

A 32-line cache maps 0x13 to cache line 0x13, and 0x23 to cache line 0x23, which allows 2 cold
misses (one per line) and 18 hits (9 per line).









