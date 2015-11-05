## class BigUnsigned
### Properties:
```cpp
enum CmpRes {less = -1, equal = 0, greater = 1)
```
### Methods:
**Constructors**
```cpp
/* Zero Constructor */
BigUnsigned()

/* Copy Constructor */
BigUnsigned(const BigUnsigned &)

/* Constructor that copies from a given array of blocks */
BigUnsigned(const Blk *b, Index blen)

/* Constructors from primitive integer types */
BigUnsigned(unsigned long  x);
BigUnsigned(         long  x);
BigUnsigned(Unsigned int   x);
BigUnsigned(         int   x);
BigUnsigned(Unsigned short x);
BigUnsigned(         short x);
```
**Converters to primitive integer types**
```cpp
unsigned long  toUnsignedLong () const;
long           toLong         () const;
unsigned int   toUnsignedInt  () const;
int            toInt          () const;
unsigned short toUnsignedShort() const;
short          toShort        () const;
```

**Comparisons**
```cpp
CmpRes compareTo(const BingUnsigned &) const;
```

**Copy-less operations**
```cpp
/* Arguments are read-only operands, result is saved in *this */
void add     (const BigUnsigned &, const BigUnsigned &);
void subtract(const BigUnsigned &, const BigUnsigned &);
```

**Operators**
```cpp
/* Assignment operator */
void operator=(const BigUnsigned &);

/* Ordinary comparison operators */
bool operator==(const BigUnsigned &) const;
bool operator!=(const BigUnsigned &) const;
bool operator< (const BigUnsigned &) const;
bool operator<=(const BigUnsigned &) const;
bool operator> (const BigUnsigned &) const;
bool operator>=(const BigUnsigned &) const;
```

**Others**
```cpp
/* The number is zero if and only if its length is zero */
bool isZero() const;
```