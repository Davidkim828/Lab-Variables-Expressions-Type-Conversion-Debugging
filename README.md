# Lab-Variables-Expressions-Type-Conversion-Debugging


One thing I learned about implicit vs explicit conversion

I learned that when both numbers are int, division always does integer division.
So in my code, sum / 3 just cuts off the decimal part. That’s why the average looked wrong.
To fix it, I had to cast before dividing

static_cast<double>(sum) / 3.0.

⸻

One bug I fixed and how I found it

In the debugging program, the discountPercent was an int.
When I did discountPercent / 100, it became 0 because of integer division.
That made my discount always 0, which was obviously wrong when I tested with some inputs.

I fixed it by casting to double

double discount = total * (static_cast<double>(discountPercent) / 100.0);

