# Campus Cafe Inventory

A console program to add, view, restock and duplicate cafe products.

Compile and run:

    javac Product.java Main.java Warmup.java
    java Main
    java Warmup

`output.txt` contains one full test session using every menu option, plus invalid inputs.

## 1. What did you predict for Warmup.java, and what did it actually print? Explain the lines that surprised you.

| My prediction | Actual output |
|---|---|
| `7 5.0 130` | `7 5.0 -126` |
| `Two` | `Two` |
| | `Three` |

I predicted the 7 and 5.0 correctly, because `(int) 7.9` cuts off the decimal part and the int 5 widens automatically to the double 5.0. The -126 surprised me: a byte can only hold -128 to 127, so 130 does not fit and wraps around to 130 - 256 = -126. The extra `Three` also surprised me: `case 2` has no `break`, so execution falls through into `case 3`.

## 2. What is the difference between the static variable totalProducts and the instance variable name?

`totalProducts` is static, so only one copy exists; it belongs to the class and is shared by all products, which lets it count every Product created. `name` is an instance variable, so every Product object has its own separate copy. For example, Samosa and Tea have different names, but both constructors increased the same `Product.totalProducts`.

## 3. What does the copy constructor do, and why does changing p2.name not change p1.name?

The copy constructor `Product(Product other)` creates a new object, copies the name, price and quantity from `other` into it, and increases `totalProducts`. After `p2 = new Product(p1)`, p1 and p2 are two separate objects, so `p2.name = "Coffee"` changes only p2's own field and p1 is still Tea. If I had written `p2 = p1` instead, both variables would refer to the same object and the change would show in both.

## 4. Why does Java force you to write (int) average when converting a double to an int, and what happens to the decimal part?

Converting a double to an int is a narrowing conversion that can lose data, so Java does not do it automatically and the explicit `(int)` cast shows that I accept the loss. The decimal part is cut off, not rounded, so 12.75 becomes 12, and even 12.99 would become 12. The opposite direction, int to double, is widening and needs no cast, as in `price * quantity`.
