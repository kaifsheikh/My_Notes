# Advanced PHP Core:

## 1. Type Declarations:

1. PHP aik **Loosely Typed** ya **Dynamically Typed** language rahi hai. means ke PHP mein variable banate waqt humein pehle se nahi batana parta tha ke isme text aayega ya number. PHP khud samajh jata tha.

2. Lekin **PHP 7** aur uske baad ke versions mein **Type Declarations** (jise **Type Hinting** bhi kaha jata hai) ka feature bohat strong kar diya gaya hai. Ab aap PHP ko strictly bata sakte hain ke kis function ya variable ko kis tyoe ka data milna chahiye.

3. Type Declaration means PHP ko batana ke humein kis tarah ka data chahiye.

## Purpose:

1. **Type Declarations** ka main reason yeh hota hai ke aapke functions wahi data **return** karein jiske liye wo banaye gaye hain. Agar ek function sirf numbers ko plus karne ke liye bana hai, toh koi usko words (string) na bhej de.

### Example A: - without Type declaration:

```php
<?php

function add($a, $b) {
    return $a + $b;
}

echo add(10, 20);
```

### Example B: With Type declaration:

- Yahan hum PHP ko clear batayenge ke $a aur $b sirf integer hone chahiye, aur function ka final answer bhi integer hi hona chahiye.

```php
<?php
function addNumbers(int $a, int $b): int {
    return $a + $b;
}

// Correct
echo addNumbers(10, 20);

// yeah galat hai isme error ayga
echo addNumbers(5, "10 din");
echo addNumbers("hello", "world");

// php isa Auto-conversion kar deta hai khud string mein ager actual number hoga tu oisa khud int bana deta hai
echo addNumbers("10", "10");

?>
```

---

1. lakin ager humne isko or bhe zeyada strick karne hai ka function ka argument mein sirf int he ay string ko Auto-conversion bhe na kare tu oiska liya yeah use hoga.

2. `declare(strict_types=1);` lagane se PHP auto-convert karna chhor deta hai. Ab wo strictly check karega ke agar int likha hai, toh data bhi asli int hi hona chahiye, string nahi.

```php
<?php
declare(strict_types=1);

function addNumbers(int $a, int $b): int
{
    return $a + $b;
}

// Ab is line par error ayga kue ka ab wo Auto-conversion nhe karayga!
echo addNumbers("10", "20");
?>
```

---

## Union types — multiple types allow karna:

1. Union types mein hum function ko ek se zyada types accept karne ki permission dete hai. oiska liya hum union type ka use karte hain.

```php
<?php
declare(strict_types=1);

// isme hum sirf int or float de sekhte hai.
function calculateTotal(int|float $price): int|float {
    return $price;
}

// yeah bhe correct hai.
echo calculateTotal(500);
// Yeh bilkul theek chalega, output aayega: 500

// yeah bhe correct hai.
echo calculateTotal(500.75);

// isme error ayga.
echo calculateTotal("10");
?>
```

## `strict_types` - auto-conversion off

1. PHP mein `strict_types` ek aisi command hai jo PHP ki **auto-conversion** band kar deti hai. Isay on karne ke baad, PHP kisi bhi function mein sirf wahi datatype accept karta hai jo exact define ki gayi ho. Agar type thori si bhi alag hogi, toh PHP program ko rok kar "Fatal Error" de dega.

### Example:

1. Default weak typing mode mein `"10"` string ko integer mein convert kiya ja sakta hai, isliye output `20` aa sakta hai.

```php
<?php

function doubleNumber(int $number): int {
    return $number * 2;
}

echo doubleNumber("10"); // 20
```

1. ab yeah `strict_types` ka saath use ho reha hai.

```php
<?php

declare(strict_types=1);

function doubleNumber(int $number): int {
    return $number * 2;
}

// isme typeError ayga.
echo doubleNumber("10");
```

Professional PHP project mein strict mode use karna ek achhi practice hai, lekin existing project ka typing behavior samjhe baghair blindly add mat karna.

---

## `void` aur `never`

| Return type | Meaning                                                                                                                                                                                                                                                                                                                           |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `void`      | Jab aap kisi function par : void lagate hain, toh aap PHP ko batate hain ke yeh function sirf apna kaam karega (jaise screen par kuch dikhana ya database mein kuch save karna), lekin yeh aapko wapas koi jawab (return value) nahi dega. Aur sab se zaroori baat: Is function ke chalne ke baad, aapka agla code chalta rahega. |
| `never`     | Jab aap kisi function par : never lagate hain, toh aap PHP ko batate hain ke yeh function ek "Emergency Chain" hai. Jab yeh function chalega, toh program hamesha ke liye waheen ruk jayega (exit ya die ho jayega). Is function ke baad likha hua koi bhi code KABHI nahi chalega.                                               |

### Examples:

1. void example

```php
<?php

function printMessage(): void {
    echo "Login Successfull";
}

printMessage();

echo "now the next code will be run...?>
```

1. void example

```php
<?php
function stopSystem(): never {
    echo "Emergency: Alert";
    exit(); // Yeh line lagana zaroori hai, yehi program ko rokti hai
}

stopSystem(); // Yahan function chala, aur program waheen stop hojayga oiske bad kch run nhe hoga.

// Yeh line run nhe hoge ab
echo "Step 2: Safar aage barha...";
?>
```
