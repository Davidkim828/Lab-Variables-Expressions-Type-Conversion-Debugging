# Lab: Variables, Expressions, Type Conversion & Debugging (C++)

## Activity A1 — Precedence check

```cpp
// A1_precedence.cpp
#include <iostream>
int main() {
    int a, b, c;
    std::cin >> a >> b >> c;

    int r1 = a + b * c;
    int r2 = (a + b) * c;
    int r3 = a / b * c;       // left-to-right, integer truncation
    int r4 = a / (b * c);     // integer division after grouping

    std::cout << "a + b * c = " << r1 << "\n";
    std::cout << "(a + b) * c = " << r2 << "\n";
    std::cout << "a / b * c = " << r3 << "\n";
    std::cout << "a / (b * c) = " << r4 << "\n";
    return 0;
}
```

---

## Activity A2 — Compound assignment

```cpp
// A2_compound_assignment.cpp
#include <iostream>
#include <iomanip>
int main() {
    double balance;
    int deposits, withdrawals;
    std::cin >> balance >> deposits >> withdrawals;

    const double DEPOSIT_AMT = 25.50;
    const double WITHDRAW_AMT = 12.75;

    double original = balance;
    balance += deposits * DEPOSIT_AMT;     // compound via arithmetic
    balance -= withdrawals * WITHDRAW_AMT; // compound via arithmetic

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "Final balance = "
              << original << " + "
              << deposits << "*" << DEPOSIT_AMT << " - "
              << withdrawals << "*" << WITHDRAW_AMT << " = "
              << balance << "\n";
    return 0;
}
```

---

## Activity B1 — The “average trap”

```cpp
// B1_average_trap.cpp
#include <iostream>
#include <iomanip>
int main() {
    int x, y, z;
    std::cin >> x >> y >> z;
    int sum = x + y + z;

    int raw_avg = sum / 3; // implicit int division (truncates)
    double correct_avg = static_cast<double>(sum) / 3.0; // explicit cast

    std::cout << "Raw average (implicit): " << raw_avg << "\n";
    std::cout << std::fixed << std::setprecision(1);
    std::cout << "Correct average (explicit cast): " << correct_avg << "\n";
    return 0;
}
```

---

## Activity B2 — Percentage with safe casting

```cpp
// B2_percentage_cast.cpp
#include <iostream>
#include <iomanip>
int main() {
    int wins, games;
    std::cin >> wins >> games;

    if (games == 0) {
        std::cout << "No games played.\n";
    } else {
        double pct = static_cast<double>(wins) / static_cast<double>(games) * 100.0;
        std::cout << std::fixed << std::setprecision(1);
        std::cout << "Win% = " << pct << "%\n";
    }
    return 0;
}
```

---

## Activity C — Paycheck Calculator

```cpp
// C_paycheck_calculator.cpp
#include <iostream>
#include <iomanip>
#include <algorithm> // std::min, std::max

int main() {
    double hours, rate;
    std::cin >> hours >> rate;

    double regHours = std::min(hours, 40.0);
    double otHours  = std::max(hours - 40.0, 0.0);
    double gross    = regHours * rate + otHours * rate * 1.5;
    double tax      = 0.18 * gross;
    double benefits = 35.0;
    double net      = gross - tax - benefits;

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "Regular: " << regHours << ", Overtime: " << otHours << "\n";
    std::cout << "Gross: $" << gross << "\n";
    std::cout << "Tax (18%): $" << tax << "\n";
    std::cout << "Benefits: $" << benefits << "\n";
    std::cout << "Net: $" << net << "\n";
    return 0;
}
```

---

## Activity D — Debugging (fixed)

```cpp
// D_debug_fixed.cpp
#include <iostream>
#include <iomanip>

int main() {
    int items; 
    double price;
    std::cout << "Enter items and price: ";
    std::cin >> items >> price;

    // FIX 1: initialize total
    double total = 0.0;
    total = items * price;

    // FIX 2: ensure percentage uses double math
    int discountPercent = 15;
    double discount = total * (static_cast<double>(discountPercent) / 100.0);

    // FIX 3: precedence & shipping; free shipping if afterDiscount >= 100
    double shipping = 5 + 2 * items; // precedence already correct
    double afterDiscount = total - discount;
    if (afterDiscount >= 100.0) shipping = 0.0;

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "Total: $" << total << "\n";
    std::cout << "Discount: $" << discount << "\n";
    std::cout << "Shipping: $" << shipping << "\n";
    std::cout << "Grand Total: $" << (afterDiscount + shipping) << "\n";
    return 0;
}
```

---

### Build & Run (예시)
```bash
g++ -std=c++17 A1_precedence.cpp -o A1 && ./A1
g++ -std=c++17 A2_compound_assignment.cpp -o A2 && ./A2
g++ -std=c++17 B1_average_trap.cpp -o B1 && ./B1
g++ -std=c++17 B2_percentage_cast.cpp -o B2 && ./B2
g++ -std=c++17 C_paycheck_calculator.cpp -o C && ./C
g++ -std=c++17 D_debug_fixed.cpp -o D && ./D
```
